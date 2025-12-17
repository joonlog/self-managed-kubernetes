# PokéRogue 프론트엔드 Docker 배포 가이드

> Vite 기반 React 애플리케이션을 Multi-stage Docker 빌드와 Nginx로 프로덕션 배포하는 과정

## 목차

1. [개요](#개요)
2. [Frontend - 원본 Dockerfile의 한계](#frontend---원본-dockerfile의-한계)
3. [Frontend - 프로덕션 Dockerfile 구성](#frontend---프로덕션-dockerfile-구성)
4. [Frontend - Nginx 설정](#frontend---nginx-설정)
5. [Frontend - 환경변수 관리](#frontend---환경변수-관리)
6. [Frontend - Docker 이미지 빌드 및 최적화](#frontend---docker-이미지-빌드-및-최적화)
7. [Backend - Dockerfile 구성](#backend---dockerfile-구성)
8. [Backend - OAuth 쿠키 설정 수정 (필수)](#backend---oauth-쿠키-설정-수정-필수)
9. [보안 고려사항](#보안-고려사항)

## 개요

PokéRogue 프론트엔드는 Vite 번들러를 사용하는 React SPA(Single Page Application)임. 공식 저장소의 Dockerfile은 개발 서버 실행용으로 작성되어 있어, 프로덕션 환경에 배포하기 위해서는 별도의 구성이 필요함.

### 배포 구성

- **Frontend**: Vite + React → Nginx (정적 파일 서빙)
- **Backend**: Go rogueserver → scratch 이미지 (정적 바이너리)
- **빌드 도구**: pnpm (Frontend), Go (Backend)

---

## Frontend - 원본 Dockerfile의 한계

공식 저장소의 Dockerfile 확인:

```dockerfile
# https://github.com/pagefaultgames/pokerogue/blob/beta/Dockerfile
FROM node:22.14-alpine

RUN addgroup -S appgroup && adduser -S appuser -G appgroup
RUN apk add --no-cache git

WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.14.0 --activate

COPY . .
COPY package.json pnpm-lock.yaml ./

RUN --mount=type=cache,target=/home/appuser/.pnpm-store \
    pnpm install --frozen-lockfile && \
    rm -rf /home/appuser/.pnpm-store/*

RUN chown -R appuser:appgroup /app
USER appuser

ENV VITE_BYPASS_LOGIN=1 \
    VITE_BYPASS_TUTORIAL=0 \
    NODE_ENV=development \
    PORT=8000

EXPOSE $PORT

CMD ["pnpm", "run", "start:podman"]
```

### 문제점

1. **개발 서버 실행** (`pnpm run start:podman`)
   - Vite dev server는 HMR(Hot Module Replacement) 기능 포함
   - 프로덕션 최적화 없음
   - 메모리 사용량 높음

2. **이미지 크기**
   - Node.js 런타임 + 모든 dev dependencies 포함
   - 700MB 이상

3. **프로덕션 부적합**
   - 정적 파일 빌드가 아닌 동적 서버 실행
   - 캐싱, 압축 등 최적화 없음

## Frontend - 프로덕션 Dockerfile 구성

### Multi-stage Build 구조

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=22.14
ARG OS=alpine

# Build stage
FROM node:${NODE_VERSION}-${OS} AS build

RUN apk add --no-cache git rsync
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.14.0 --activate

# Copy all files including .git for submodule initialization
COPY . .

# Initialize git submodules
RUN git submodule update --init --recursive

# Install dependencies with cache
RUN --mount=type=cache,target=/root/.pnpm-store \
    pnpm install --frozen-lockfile

# Production build
RUN pnpm run build

# Production stage
FROM nginx:alpine

# Copy custom nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built files from build stage
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 주요 특징

#### 1. Multi-stage Build

**Build Stage:**
- Node.js 환경에서 정적 파일 빌드
- Git submodule 초기화 (assets, locales)
- pnpm으로 dependencies 설치
- `pnpm run build` 실행 → `/app/dist` 생성

**Production Stage:**
- Nginx Alpine 이미지 사용 (5MB)
- 빌드된 정적 파일만 복사
- Node.js 런타임 불포함

**결과:**
- 최종 이미지 크기: **808MB**
- 원본 대비 동일하지만, 실제로는 정적 파일 서빙으로 리소스 효율적

#### 2. Git Submodule 처리

PokéRogue는 assets과 locales를 Git submodule로 관리:

```bash
# .gitmodules
[submodule "assets"]
	path = assets
	url = https://github.com/pagefaultgames/pokerogue-assets.git
[submodule "locales"]
	path = locales
	url = https://github.com/pagefaultgames/pokerogue-locales.git
```

Dockerfile에서 `.git` 디렉토리를 포함하여 `git submodule update` 실행. 최종 이미지에는 빌드된 `dist/` 디렉토리만 포함되므로 `.git`은 제외됨.

#### 3. Build Cache 활용

```dockerfile
RUN --mount=type=cache,target=/root/.pnpm-store \
    pnpm install --frozen-lockfile
```

Docker BuildKit의 cache mount를 사용하여 pnpm store를 캐싱. 재빌드 시 dependencies 다운로드 시간 단축.

## Frontend - Nginx 설정

### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # SPA routing - all routes go to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip compression for better performance
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript 
               application/x-javascript application/xml+rss 
               application/json application/javascript;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 주요 설정 해설

#### 1. SPA 라우팅

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

React Router 등 클라이언트 사이드 라우팅을 사용하는 SPA의 필수 설정:

- `https://example.com/` → `index.html` 제공 (정상)
- `https://example.com/game` → 파일 없음 → `index.html` 제공 → React Router 처리

이 설정이 없으면 `/game` 경로 직접 접근 시 404 에러 발생.

#### 2. Gzip 압축

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css ... application/javascript;
```

- JavaScript, CSS 파일을 gzip으로 압축하여 전송
- 네트워크 대역폭 절약 (평균 70% 감소)
- `gzip_vary on`: `Vary: Accept-Encoding` 헤더 추가 (캐시 호환성)

#### 3. 보안 헤더

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

- **X-Frame-Options:** 클릭재킹(Clickjacking) 공격 방어
- **X-Content-Type-Options:** MIME 타입 스니핑 방지
- **X-XSS-Protection:** XSS 필터 활성화

#### 4. 정적 파일 캐싱

```nginx
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

- 정적 파일(이미지, 폰트, JS, CSS)을 1년간 브라우저 캐시
- `immutable`: 파일이 절대 변경되지 않음을 명시 (재검증 요청 방지)
- Vite는 빌드 시 파일명에 해시 포함 (`index-7HlgUpzN.js`) → 내용 변경 시 자동으로 새 파일명

## Frontend - 환경변수 관리

### Vite 환경변수 특성

Vite는 **빌드 타임**에 환경변수를 코드에 하드코딩:

```typescript
// 빌드 전
const apiUrl = import.meta.env.VITE_SERVER_URL;

// 빌드 후 (dist/assets/index-xxx.js)
const apiUrl = "https://pokerogue.joonlog.store:48443/api";
```

따라서 런타임에 환경변수 변경 불가능. `.env` 파일을 빌드 시점에 포함해야 함.

### .env 파일 관리

#### .dockerignore 설정

```
# .dockerignore
node_modules
*.log
*.md
.gitignore
Dockerfile
#.env          # 주석 처리하여 빌드에 포함
```

`.env` 파일을 주석 처리하여 Docker 이미지에 포함. Vite 빌드 시 자동으로 환경변수 읽음.

#### .env 파일 우선순위

Vite는 다음 순서로 `.env` 파일 로드 (낮음 → 높음):

1. `.env` - 모든 환경에서 로드
2. `.env.local` - 모든 환경, git 제외
3. `.env.[mode]` - 특정 모드 (예: `.env.production`)
4. `.env.[mode].local` - 특정 모드, git 제외

`pnpm run build` 실행 시 자동으로 `.env.production` 사용.

#### 환경변수 예시

```bash
# .env.production
VITE_BYPASS_LOGIN=0
VITE_BYPASS_TUTORIAL=0
VITE_SERVER_URL=https://pokerogue.joonlog.store:48443/api
VITE_DISCORD_CLIENT_ID=1426961656508059711
VITE_GOOGLE_CLIENT_ID=28708871349-hamh9r79hmuuufsubenimc1kmr331a76.apps.googleusercontent.com
VITE_I18N_DEBUG=0
```

### Dockerfile ENV vs .env 파일

초기에는 Dockerfile에서 ARG/ENV로 환경변수 설정을 시도:

```dockerfile
# 시도했으나 제거함
ARG VITE_SERVER_URL=https://pokerogue.joonlog.store:48443/api
ENV VITE_SERVER_URL=${VITE_SERVER_URL}
```

**문제점:**
1. Dockerfile과 `.env` 파일에 중복 관리
2. OAuth Client ID 등 민감한 정보를 Dockerfile에 하드코딩
3. Dockerfile ENV가 `.env` 파일보다 우선순위 높음 → `.env` 수정이 무시됨

**결론:** `.env.production` 파일만 사용하여 단일 진실 공급원(Single Source of Truth) 유지.

## Frontend - Docker 이미지 빌드 및 최적화

### 빌드 명령어

```bash
docker build -f /root/pokerogue/Dockerfile \
  -t ksi05298/pokerogue-web:latest \
  /root/pokerogue
```

### 이미지 크기 최적화

#### 시도 1: Non-root User (실패)

보안 강화를 위해 non-root user로 nginx 실행 시도:

```dockerfile
# 시도했으나 제거함
COPY --from=build --chown=nginx:nginx /app/dist /usr/share/nginx/html
RUN chown -R nginx:nginx /var/cache/nginx ...
USER nginx
EXPOSE 8080
```

**문제:**
- `chown -R` 명령이 Docker 레이어 중복 생성
- 755MB (dist 파일) + 755MB (chown 레이어) = **1.5GB**
- nginx는 master process를 root로 실행해야 `/run/nginx.pid` 등 생성 가능

#### 최종 해결: Root 실행 (Best Practice)

```dockerfile
COPY --from=build /app/dist /usr/share/nginx/html
```

Nginx는 기본적으로:
- Master process: root
- Worker process: nginx 유저

이미 충분히 안전하며, 이것이 **nginx 공식 권장 방식**임. 결과적으로 **808MB** 유지.

### 레이어 캐싱 고려사항

이론적으로는 다음과 같이 레이어 캐싱 최적화 가능:

```dockerfile
# 최적화 시도 (현재 미적용)
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm run build
```

**현재 미적용 이유:**
- Git submodule 초기화를 위해 `.git` 디렉토리 필요
- `COPY . .` 이후에 `git submodule update` 실행
- 따라서 dependencies 설치와 소스 복사 분리 불가능

## 보안 고려사항

### 1. Nginx 실행 유저

```bash
# 컨테이너 내부 프로세스
root      1  nginx: master process
nginx    29  nginx: worker process
nginx    30  nginx: worker process
```

- Master는 root, Worker는 nginx 유저
- 공격자가 nginx worker를 해킹해도 nginx 유저 권한만 획득
- Kubernetes Pod Security Standards에서도 기본 허용

### 2. 환경변수 보안

OAuth Client ID 등 민감 정보를 `.env` 파일에 포함:

```bash
VITE_GOOGLE_CLIENT_ID=28708871349-hamh9r79hmuuufsubenimc1kmr331a76.apps.googleusercontent.com
```

**주의점:**
- 빌드된 JavaScript 파일에 하드코딩되어 **브라우저에서 확인 가능**
- OAuth Client ID는 공개되어도 무방 (Redirect URI로 보호됨)
- Client Secret은 절대 프론트엔드에 포함하지 않음 (백엔드에서만 사용)

### 3. 보안 헤더

Nginx 설정에서 기본 보안 헤더 추가:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

추가 강화 필요 시 `Content-Security-Policy` 헤더 고려.

---

## Backend - Dockerfile 구성

Backend rogueserver는 공식 저장소의 Dockerfile을 그대로 사용:

```dockerfile
# https://github.com/pagefaultgames/rogueserver/blob/master/Dockerfile
ARG GO_VERSION=1.22

FROM docker.io/library/golang:${GO_VERSION} AS builder

WORKDIR /src

COPY ./go.mod /src/
COPY ./go.sum /src/

RUN go mod download && go mod verify

COPY . /src/

RUN CGO_ENABLED=0 \
    go build -tags=devsetup -o rogueserver

RUN chmod +x /src/rogueserver

FROM scratch

WORKDIR /app

COPY --from=builder /src/rogueserver .
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

EXPOSE 8001

ENTRYPOINT ["./rogueserver"]
```

**특징:**
- Multi-stage build로 최소 이미지 크기 (**16MB**)
- `FROM scratch`: 빈 이미지에서 시작 (정적 바이너리만 포함)
- `CGO_ENABLED=0`: Go static binary 빌드 (외부 의존성 없음)

공식 Dockerfile이 이미 최적화되어 있어 별도 수정 불필요.

---

## Backend - OAuth 쿠키 설정 수정 (필수)

공식 rogueserver 코드의 OAuth 쿠키 설정에 문제가 있어 수정이 필요함.

### 수정 위치

`api/endpoints.go` 파일의 `handleProviderCallback` 함수 내부 (약 658줄):

```go
// 수정 전
http.SetCookie(w, &http.Cookie{
    Name:     "pokerogue_sessionId",
    Value:    sessionToken,
    Path:     "/",
    Secure:   true,
    SameSite: http.SameSiteStrictMode,  // ❌ Strict
    Domain:   "pokerogue.net",          // ❌ 하드코딩
    Expires:  time.Now().Add(time.Hour * 24 * 30 * 3),
})

// 수정 후
http.SetCookie(w, &http.Cookie{
    Name:     "pokerogue_sessionId",
    Value:    sessionToken,
    Path:     "/",
    Secure:   true,
    SameSite: http.SameSiteLaxMode,     // ✅ Lax
    Domain:   "",                        // ✅ 빈 문자열
    Expires:  time.Now().Add(time.Hour * 24 * 30 * 3),
})
```

### 변경 이유

1. **SameSite: Strict → Lax**
   - OAuth callback은 cross-site 요청 (google.com → 자신의 도메인)
   - `SameSite=Strict`는 cross-site에서 쿠키 전송 차단
   - `SameSite=Lax`는 안전한 GET 요청(OAuth callback)에서 쿠키 전송 허용
   - OAuth 표준에서 권장하는 설정

2. **Domain: "pokerogue.net" → ""**
   - 빈 문자열로 설정 시 현재 도메인 자동 적용
   - 어떤 도메인에서든 작동 가능

### 빌드 및 배포

```bash
cd /root/rogueserver
docker build -t ksi05298/rogueserver:latest .
docker push ksi05298/rogueserver:latest
```

**참고**: 공식 rogueserver의 알려진 이슈이며, 트러블슈팅 상세 과정은 [별도 문서](./troubleshooting-google-oauth.md) 참고.

---

## 결과

- ✅ 이미지 크기: 808MB (최적화됨)
- ✅ SPA 라우팅 정상 작동
- ✅ Gzip 압축으로 네트워크 대역폭 70% 절감
- ✅ 정적 파일 1년 캐싱으로 재방문 시 로딩 시간 대폭 감소
- ✅ 보안 헤더 적용

## 참고

- [Vite 환경변수 가이드](https://vitejs.dev/guide/env-and-mode.html)
- [Nginx Docker 공식 이미지](https://hub.docker.com/_/nginx)
- [Docker Multi-stage Build](https://docs.docker.com/build/building/multi-stage/)
- [OAuth SameSite Cookie 설정](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite)
