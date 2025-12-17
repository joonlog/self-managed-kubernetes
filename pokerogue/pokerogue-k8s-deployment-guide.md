# PokéRogue Kubernetes 배포 구성 해설

## 개요

PokéRogue 게임 서버를 Kubernetes 클러스터에 배포하기 위한 YAML 매니페스트 구성 및 HAProxy 외부 접근 설정 해설.

**배포 환경**:
- Kubernetes 클러스터 (Kubespray): 3 master + 2 worker
- Ingress Controller: NGINX Ingress
- 외부 접근: HAProxy (SSL Termination) + MetalLB
- 스토리지: Longhorn (분산 스토리지)
- 도메인: `https://pokerogue.joonlog.store:48443`

**아키텍처**:
```
Client (HTTPS:48443)
  ↓
HAProxy (SSL Termination, Path Routing)
  ↓ HTTP
NGINX Ingress Controller (MetalLB)
  ↓
Services (ClusterIP / LoadBalancer)
  ↓
Pods (MariaDB, Backend, Frontend)
```

---

## 파일 구성

총 11개의 YAML 파일:

```
01-namespace.yaml                 # Namespace 생성
02-mariadb-pvc.yaml              # Database 영구 볼륨
03-mariadb-secret.yaml           # Database 인증 정보
03-oauth-secret.yaml             # OAuth 인증 정보 (신규)
04-mariadb-deployment.yaml       # Database 배포
05-mariadb-service.yaml          # Database 서비스
06-rogueserver-deployment.yaml   # Backend 배포 (수정됨)
07-rogueserver-service.yaml      # Backend 서비스
08-web-deployment.yaml           # Frontend 배포
09-web-service.yaml              # Frontend 서비스
10-unified-ingress.yaml          # Frontend Ingress
```

**주의**: Backend API는 Ingress를 사용하지 않고 HAProxy에서 직접 LoadBalancer Service로 라우팅됨.

---

## Secret 관리 (핵심)

### 03-mariadb-secret.yaml - Database 인증 정보

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pokerogue-db-secret
  namespace: pokerogue
type: Opaque
stringData:
  MYSQL_ROOT_PASSWORD: "pokerogue-root-pass"
  MYSQL_DATABASE: "pokerogue"
  MYSQL_USER: "pokerogue"
  MYSQL_PASSWORD: "pokerogue"
```

**특이사항**:
- `stringData` 사용: 평문 입력 시 자동으로 base64 인코딩
- `data` 필드는 수동 base64 인코딩 필요 (`echo -n 'password' | base64`)
- Kubernetes Secret은 암호화가 아닌 인코딩만 제공

### 03-oauth-secret.yaml - OAuth 인증 정보 (신규)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pokerogue-oauth-secret
  namespace: pokerogue
type: Opaque
stringData:
  GOOGLE_CLIENT_ID: "28708871349-hamh9r79hmuuufsubenimc1kmr331a76.apps.googleusercontent.com"
  GOOGLE_SECRET_ID: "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"
  DISCORD_CLIENT_ID: "1426961656508059711"
  DISCORD_CLIENT_SECRET: "WUPreSBVY-98opJ4dVOSSNI1mJvom4hq"
```

**보안 개선 포인트**:
- 기존에는 06-rogueserver-deployment.yaml에 평문으로 기록
- Secret 리소스로 분리하여 YAML 파일에 직접 노출 방지
- Deployment에서 `secretKeyRef`로 참조

---

## Database 환경변수 주입

### 04-mariadb-deployment.yaml

**Secret 참조 방식**:
```yaml
env:
- name: MYSQL_ROOT_PASSWORD
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_ROOT_PASSWORD
- name: MYSQL_DATABASE
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_DATABASE
- name: MYSQL_USER
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_USER
- name: MYSQL_PASSWORD
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_PASSWORD
```

**환경변수 주입 방식 비교**:

| 방식 | 문법 | 보안성 | 관리 |
|------|------|--------|------|
| 직접 주입 | `value: "password"` | ❌ YAML에 평문 노출 | 분산 관리 |
| Secret 참조 | `valueFrom.secretKeyRef` | ✅ Secret 리소스로 관리 | 중앙 관리 |
| ConfigMap 참조 | `valueFrom.configMapKeyRef` | ⚠️ 민감하지 않은 정보용 | 중앙 관리 |

**Health Check 구성**:
```yaml
livenessProbe:
  exec:
    command:
    - mysqladmin
    - ping
    - -h
    - localhost
  initialDelaySeconds: 30
  periodSeconds: 10
readinessProbe:
  exec:
    command:
    - mysqladmin
    - ping
    - -h
    - localhost
  initialDelaySeconds: 10
  periodSeconds: 5
```

- `livenessProbe`: Pod 재시작 여부 판단
- `readinessProbe`: Service Endpoint 등록 여부 판단
- MariaDB는 `mysqladmin ping` 명령으로 상태 확인

---

## Backend 환경변수 구성 (핵심)

### 06-rogueserver-deployment.yaml

#### 1. initContainer를 통한 의존성 해결

```yaml
initContainers:
- name: wait-for-db
  image: busybox:1.36
  command: ['sh', '-c', 'until nc -z pokerogue-db 3306; do echo waiting for db; sleep 2; done;']
```

**동작 원리**:
- `nc -z` (netcat zero-I/O mode): TCP 포트 연결 테스트
- Database Service가 준비될 때까지 메인 컨테이너 시작 지연
- Kubernetes DNS: `pokerogue-db.pokerogue.svc.cluster.local` (축약: `pokerogue-db`)

#### 2. Database 연결 (Secret 참조)

```yaml
env:
- name: dbuser
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_USER
- name: dbpass
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_PASSWORD
- name: dbname
  valueFrom:
    secretKeyRef:
      name: pokerogue-db-secret
      key: MYSQL_DATABASE
```

#### 3. OAuth 인증 (Secret 참조)

```yaml
- name: googleclientid
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: GOOGLE_CLIENT_ID
- name: googlesecretid
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: GOOGLE_SECRET_ID
- name: discordclientid
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: DISCORD_CLIENT_ID
- name: discordsecretid
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: DISCORD_CLIENT_SECRET
```

**주의사항**:
- 환경변수명 `discordsecretid`는 rogueserver 소스코드(`rogueserver.go`)에서 사용하는 이름
- 코드: `discordsecretid := getEnv("discordsecretid", "")`
- 초기 배포 시 `discordclientsecret`으로 설정했다가 401 에러 발생
- **환경변수 이름은 소스코드와 정확히 일치해야 함**

#### 4. 서비스 URL (평문 환경변수)

```yaml
- name: gameurl
  value: "https://pokerogue.joonlog.store:48443"
- name: callbackurl
  value: "https://pokerogue.joonlog.store:48443/api"
- name: dbaddr
  value: "pokerogue-db:3306"
- name: debug
  value: "true"
```

**Secret vs 평문 사용 기준**:
- **Secret 사용**: 비밀번호, API Key, OAuth Secret 등 민감한 정보
- **평문 사용**: URL, 포트, 디버그 플래그 등 공개 가능한 정보

**callbackurl 역할**:
- OAuth Provider(Google, Discord)로부터 리다이렉트되는 Base URL
- Backend 코드에서 콜백 경로 생성:
  - Google: `${callbackurl}/auth/google/callback`
  - Discord: `${callbackurl}/auth/discord/callback`

---

## Service 구성

### 07-rogueserver-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pokerogue-server
  namespace: pokerogue
spec:
  type: LoadBalancer
  loadBalancerIP: 172.27.1.104
  selector:
    app: pokerogue-server
  ports:
  - protocol: TCP
    port: 8001
    targetPort: 8001
```

**LoadBalancer Service 특징**:
- `type: LoadBalancer`: MetalLB가 외부 IP(`172.27.1.104`) 할당
- `loadBalancerIP` 고정: HAProxy에서 직접 라우팅 시 사용
- ClusterIP도 자동 생성되어 클러스터 내부 통신 가능

**설계 의도**:
- Ingress를 통한 접근도 가능하지만 HAProxy에서 `/api` 경로는 직접 연결
- Backend LoadBalancer Service에 직접 트래픽 전달하여 Ingress 부하 감소

---

## Ingress 설정

### 10-unified-ingress.yaml - Frontend 라우팅 (유일한 Ingress)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: pokerogue-unified-ingress
  namespace: pokerogue
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
  - host: pokerogue.joonlog.store
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: pokerogue-web
            port:
              number: 80
```

#### Annotation 해설

**SSL Redirect 비활성화**:
```yaml
nginx.ingress.kubernetes.io/ssl-redirect: "false"
nginx.ingress.kubernetes.io/force-ssl-redirect: "false"
```

- **이유**: HAProxy에서 이미 SSL Termination 처리
- Ingress는 HTTP 트래픽만 수신
- HTTPS로 자동 리다이렉트하면 무한 루프 발생

**트래픽 흐름**:
```
Client (HTTPS) → HAProxy (SSL 복호화) → Ingress (HTTP 수신)
```

#### Host 기반 라우팅

```yaml
rules:
- host: pokerogue.joonlog.store
```

- 특정 도메인으로 들어오는 요청만 처리
- HAProxy가 Host 헤더 기반으로 이 Ingress로 라우팅

#### Path 매칭

```yaml
paths:
- path: /
  pathType: Prefix
```

- `Prefix`: `/game`, `/settings` 등 모든 하위 경로 매칭
- Frontend SPA 특성상 모든 경로를 index.html로 라우팅

**주의**: 이 Ingress는 Frontend 요청만 처리하며, Backend API (`/api/*`) 요청은 HAProxy에서 직접 Backend LoadBalancer로 라우팅되어 Ingress를 거치지 않음.

---

## HAProxy 설정 (외부 접근)

### 트래픽 흐름 개요

```
Client (HTTPS:48443)
  ↓
HAProxy (Port 443 SSL Termination)
  ├─ /api/*  → Backend LoadBalancer (172.27.1.104:8001) - 경로 재작성
  └─ /*      → NGINX Ingress (172.27.1.100:80) → Frontend
```

### HAProxy 구성 (`/etc/haproxy/haproxy.cfg`)

#### 1. Frontend - PokéRogue 전용 (HTTPS)

```haproxy
frontend pokerogue_frontend
    bind *:443 ssl crt /etc/haproxy/pokerogue.pem
    mode http
    option forwardfor

    # X-Forwarded 헤더 설정
    http-request set-header X-Forwarded-Host %[req.hdr(host)]
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port 48443

    # Path 기반 라우팅
    use_backend pokerogue_api_backend if { path_beg /api }
    default_backend metallb_backend_pokerogue
```

**핵심 설정**:
- **Port 443**: HTTPS 트래픽만 처리 (다른 서비스와 분리)
- **SSL 인증서**: `/etc/haproxy/pokerogue.pem` (Let's Encrypt 인증서 + 개인키 결합)
- **X-Forwarded-Port 48443**: Backend OAuth callback URL 생성 시 사용
- **Path 라우팅**:
  - `/api/*` → Backend 직접 연결
  - 나머지 → Ingress 경유

#### 2. Backend - API 서버 (경로 재작성)

```haproxy
backend pokerogue_api_backend
    # /api/* -> /* 경로 재작성
    http-request set-path %[path,regsub(^/api,)]
    server pokerogue-server-lb 172.27.1.104:8001
```

**동작**:
- **경로 재작성**: `/api/account/info` → `/account/info`
- **직접 연결**: Backend LoadBalancer Service (07-rogueserver-service.yaml)
- **Ingress 우회**: NGINX Ingress를 거치지 않음

#### 3. Backend - Frontend 서버

```haproxy
backend metallb_backend_pokerogue
    server pokerogue 172.27.1.100:80
```

**동작**:
- **경로 재작성 없음**: 그대로 전달
- **Ingress 경유**: NGINX Ingress → 10-unified-ingress.yaml → Frontend Service

### SSL 인증서 설정

**인증서 파일 생성**:
```bash
# Let's Encrypt 인증서 결합
cat /etc/letsencrypt/live/pokerogue.joonlog.store/fullchain.pem \
    /etc/letsencrypt/live/pokerogue.joonlog.store/privkey.pem \
    > /etc/haproxy/pokerogue.pem

chmod 600 /etc/haproxy/pokerogue.pem
```

**자동 갱신 스크립트**:
```bash
# /etc/letsencrypt/renewal-hooks/deploy/haproxy-reload.sh
#!/bin/bash
cat /etc/letsencrypt/live/pokerogue.joonlog.store/fullchain.pem \
    /etc/letsencrypt/live/pokerogue.joonlog.store/privkey.pem \
    > /etc/haproxy/pokerogue.pem
systemctl reload haproxy
```

### 설계 의도

**Backend API를 Ingress로 라우팅하지 않는 이유**:
1. **성능**: Ingress 홉 제거로 지연 감소
2. **단순성**: 경로 재작성을 HAProxy 한 곳에서만 관리
3. **안정성**: LoadBalancer IP 고정 (`172.27.1.104`)

---

## 전체 트래픽 흐름

### Frontend 요청 흐름

```
1. Client → https://pokerogue.joonlog.store:48443/
2. HAProxy (443:48443) → SSL Termination
3. HAProxy → Host: pokerogue, Path: / → metallb_backend_pokerogue
4. NGINX Ingress (172.27.1.100:80) → 10-unified-ingress.yaml 매칭
5. pokerogue-web Service (ClusterIP:80)
6. pokerogue-web Pod (nginx:alpine, port 80)
7. Response: index.html + JS bundle
```

### Backend API 요청 흐름 (HAProxy 직접 라우팅)

```
1. Client JS → fetch('/api/account/info')
2. Browser → https://pokerogue.joonlog.store:48443/api/account/info
3. HAProxy (443:48443) → SSL Termination
4. HAProxy → Host: pokerogue, Path: /api/* → pokerogue_api_backend
5. HAProxy → 경로 재작성: /api/account/info → /account/info
6. Backend LoadBalancer (172.27.1.104:8001) - Ingress 우회
7. pokerogue-server Pod (rogueserver, port 8001)
8. MariaDB 조회 (pokerogue-db:3306)
9. Response: JSON 데이터
```

**Ingress는 Backend API 트래픽을 처리하지 않음**.

### OAuth 로그인 흐름

#### Google OAuth 계정 연결

```
1. Client → 설정 메뉴에서 "Link Google" 클릭
2. Frontend → /api/auth/google?mode=link
3. Backend → Google OAuth URL 생성 (state에 sessionToken 포함)
4. Browser → https://accounts.google.com/o/oauth2/v2/auth?...
5. User → Google 로그인 및 권한 동의
6. Google → https://pokerogue.joonlog.store:48443/api/auth/google/callback?code=...&state=...
7. HAProxy → /api/* → Backend (경로 재작성)
8. Backend → /auth/google/callback
   - code로 access_token 교환
   - access_token으로 Google 사용자 ID 조회
   - state 디코딩하여 sessionToken 추출
   - DB에서 해당 사용자에 googleId 추가
   - 쿠키 설정 없이 리다이렉트 (state 있으면 연결 모드)
9. Redirect → https://pokerogue.joonlog.store:48443
```

#### Discord OAuth 직접 로그인

```
1. Client → 로그인 화면에서 "Discord Login" 클릭
2. Frontend → /api/auth/discord
3. Backend → Discord OAuth URL 생성 (state 없음)
4. Browser → https://discord.com/api/oauth2/authorize?...
5. User → Discord 로그인 및 권한 동의
6. Discord → https://pokerogue.joonlog.store:48443/api/auth/discord/callback?code=...
7. HAProxy → /api/* → Backend (경로 재작성)
8. Backend → /auth/discord/callback
   - code로 access_token 교환
   - access_token으로 Discord 사용자 ID 조회
   - DB에서 discordId로 사용자 검색
   - 세션 토큰 생성
   - SameSite=Lax 쿠키 설정
9. Redirect → https://pokerogue.joonlog.store:48443 (로그인 상태)
```

**SameSite=Lax의 중요성**:
- OAuth callback은 cross-site 요청 (discord.com → pokerogue.joonlog.store)
- `SameSite=Strict`는 cross-site에서 쿠키 전송 차단
- `SameSite=Lax`는 안전한 GET 요청(OAuth callback)에서 쿠키 허용
- Backend 코드 (`api/endpoints.go`):
  ```go
  http.SetCookie(w, &http.Cookie{
      Name:     "pokerogue_sessionId",
      Value:    sessionToken,
      Path:     "/",
      Secure:   true,
      SameSite: http.SameSiteLaxMode,
      Domain:   "",
      Expires:  time.Now().Add(time.Hour * 24 * 30 * 3),
  })
  ```

---

## 설계 특징 및 의사결정

### 1. Ingress는 Frontend만 처리 - Backend는 HAProxy 직접 라우팅

**실제 구성**:
- **Frontend**: HAProxy → NGINX Ingress (10-unified-ingress.yaml) → Frontend ClusterIP
- **Backend API**: HAProxy → Backend LoadBalancer (Ingress 우회)

**장점**:
- HAProxy에서 직접 처리하여 Ingress 부하 감소
- Backend LoadBalancer Service IP가 고정되어 안정적
- 경로 재작성을 HAProxy에서만 관리 (단일 지점)

**설계 의도**:
- Backend가 LoadBalancer Service로 노출되어 있어 직접 접근 가능
- Ingress를 거칠 필요가 없음

### 2. LoadBalancer vs ClusterIP Service

**Backend Service 현재 타입**:
```yaml
type: LoadBalancer
loadBalancerIP: 172.27.1.104
```

**장점**:
- HAProxy에서 고정 IP로 직접 접근 가능
- Ingress 장애 시 대안 경로 제공

**단점**:
- MetalLB IP 추가 소비
- 외부에서 직접 접근 가능 (보안 위험, 현재는 HAProxy만 사용)

### 3. Secret 관리 전략

**현재 방식**:
- Kubernetes Secret (base64 인코딩)
- YAML 파일에 `stringData`로 평문 기록

**보안 수준**:
- ✅ YAML에 직접 평문 기록보다 개선
- ⚠️ Secret은 암호화가 아닌 인코딩만 제공
- ⚠️ Git에 커밋 시 평문 노출

**개선 방안**:
- Sealed Secrets: Secret을 암호화하여 Git 저장 가능
- External Secrets Operator: Vault 등 외부 저장소 연동

### 4. Namespace 격리

**설계**:
- 모든 리소스를 `pokerogue` namespace에 배포

**장점**:
- 리소스 격리 및 관리 용이
- RBAC 정책 적용 가능
- `kubectl get all -n pokerogue`로 일괄 조회

### 5. Longhorn Storage 사용

**PVC 설정**:
```yaml
storageClassName: longhorn
accessModes:
  - ReadWriteOnce
resources:
  requests:
    storage: 10Gi
```

**특징**:
- 2개 worker 노드에 replica=2로 분산 저장
- 한 노드 장애 시에도 데이터 유지
- `ReadWriteOnce`: 단일 Pod만 마운트 가능 (Database 특성)

---

## 환경변수 이름 일치 중요성 (실제 이슈)

### 문제 상황

**초기 배포 시 Discord OAuth 로그인 실패**:
- 증상: 401 invalid_client 에러
- 로그: `client_secret: ""` (빈 문자열)

**원인**:
- Deployment 환경변수명: `discordclientsecret`
- rogueserver 소스코드: `getEnv("discordsecretid", "")`
- 이름 불일치로 환경변수를 읽지 못함

**해결**:
```yaml
# 수정 전
- name: discordclientsecret
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: DISCORD_CLIENT_SECRET

# 수정 후
- name: discordsecretid
  valueFrom:
    secretKeyRef:
      name: pokerogue-oauth-secret
      key: DISCORD_CLIENT_SECRET
```

**교훈**:
- 환경변수 이름은 소스코드와 정확히 일치해야 함
- Secret의 Key 이름은 자유롭게 설정 가능 (DISCORD_CLIENT_SECRET)
- Deployment의 env name이 실제 환경변수 이름 (discordsecretid)

---

## 리소스 요구사항

| 컴포넌트 | CPU Request | CPU Limit | Memory Request | Memory Limit | 스토리지 |
|---------|-------------|-----------|----------------|--------------|---------|
| MariaDB | 500m | 2000m | 1Gi | 4Gi | 10Gi (PVC) |
| Backend | 250m | 1000m | 512Mi | 1Gi | - |
| Frontend | 100m | 500m | 256Mi | 512Mi | - |
| **합계** | **850m** | **3500m** | **1.75Gi** | **5.5Gi** | **10Gi** |

**노드 요구사항**:
- Worker 노드 최소 2개 (Longhorn replica=2)
- 각 노드당 최소 2 CPU, 4Gi 메모리 권장

---

## 결론

PokéRogue Kubernetes 배포의 핵심 특징:

1. **Secret 리소스 활용**: OAuth 인증 정보를 Secret으로 중앙 관리하여 보안 강화
2. **경로 재작성**: Ingress와 HAProxy에서 `/api` prefix 제거 처리
3. **이중 라우팅**: HAProxy에서 `/api`를 Backend에 직접 연결, 나머지는 Ingress 경유
4. **SSL Termination**: HAProxy에서 TLS 복호화, Ingress는 HTTP만 처리
5. **의존성 해결**: initContainer로 Database 준비 대기
6. **환경변수 일치**: 소스코드와 Deployment의 환경변수 이름 정확히 일치 필요

**핵심 설정 포인트**:
- 환경변수 이름: `discordsecretid` (코드에서 사용하는 이름)
- SameSite 쿠키: `SameSiteLaxMode` (OAuth callback 허용)
- 경로 재작성: HAProxy `regsub(^/api,)` 또는 Ingress `rewrite-target: /$2`
- SSL Redirect 비활성화: `ssl-redirect: "false"` (HAProxy가 SSL 처리)
