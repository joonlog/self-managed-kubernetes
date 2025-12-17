# PokéRogue Deployment 진행 상황

## 현재 상태 (2025-10-10)

### ✅ 완료된 작업

1. **MariaDB 배포 완료**
   - Namespace: `pokerogue`
   - PVC: Longhorn 10Gi (`pokerogue-db-pvc`)
   - Secret: `pokerogue-db-secret` (DB 비밀번호: pokerogue)
   - Deployment: `pokerogue-db` - **정상 작동 중 (1/1 Running)**
   - Service: `pokerogue-db:3306`
   - Health check 수정: mariadb-admin 경로 수정됨

2. **Backend Server 이미지 준비 완료**
   - Docker Hub: `ksi05298/rogueserver:latest` (푸시 완료)
   - 태그: latest, v1.0
   - Deployment 파일: `06-rogueserver-deployment.yaml` 수정 완료
   - 환경변수: docker-compose 파일 기반으로 설정 완료

3. **생성된 매니페스트 파일**
   ```
   /root/pokerogue/
   ├── 01-namespace.yaml              ✅ 적용됨
   ├── 02-mariadb-pvc.yaml            ✅ 적용됨
   ├── 03-mariadb-secret.yaml         ✅ 적용됨
   ├── 04-mariadb-deployment.yaml     ✅ 적용됨 (health check 수정)
   ├── 05-mariadb-service.yaml        ✅ 적용됨
   ├── 06-rogueserver-deployment.yaml ✅ 수정 완료 (이미지: ksi05298/rogueserver:latest)
   ├── 07-rogueserver-service.yaml    ✅ 생성됨
   ├── 08-web-deployment.yaml         ⚠️  수정 필요 (프론트엔드)
   ├── 09-web-service.yaml            ✅ 생성됨
   └── README.md                      ✅ 배포 가이드
   ```

---

## 🔄 다음 작업 (세션 재시작 후)

### 1. Backend Server 배포
```bash
cd /root/pokerogue

# 기존 deployment 삭제 (ErrImageNeverPull 상태로 남아있음)
kubectl delete deployment -n pokerogue pokerogue-server

# 새 이미지로 배포
kubectl apply -f 06-rogueserver-deployment.yaml

# 상태 확인
kubectl get pods -n pokerogue
kubectl logs -n pokerogue -l app=pokerogue-server
```

### 2. Backend Server 환경변수 설정 (06-rogueserver-deployment.yaml)
현재 설정된 환경변수:
```yaml
- name: debug
  value: "true"
- name: dbaddr
  value: "pokerogue-db:3306"
- name: dbuser / dbpass / dbname
  valueFrom: secretKeyRef (pokerogue-db-secret)
- name: gameurl
  value: "http://pokerogue-web:8000"
- name: callbackurl
  value: "http://pokerogue-server:8001"
```

### 3. Frontend Web 배포 (미완료)
**문제점**: `ceramicwhite/pokerogue:latest` 이미지는 브라우저에서 실행되므로
`VITE_SERVER_URL=http://pokerogue-server:8001`이 작동하지 않음

**해결 방법**:
- Ingress를 통해 같은 도메인으로 라우팅 필요
  - `/` → Web Frontend
  - `/api` → Backend Server

**임시 테스트 방법**:
```yaml
# 08-web-deployment.yaml 수정
env:
- name: VITE_BYPASS_LOGIN
  value: "1"  # 로그인 없이 테스트
```

### 4. Ingress 설정 (필수)
```yaml
# 10-pokerogue-ingress.yaml (생성 필요)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: pokerogue-ingress
  namespace: pokerogue
spec:
  ingressClassName: nginx
  rules:
  - host: pokerogue.joonlog.store
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: pokerogue-server
            port:
              number: 8001
      - path: /
        pathType: Prefix
        backend:
          service:
            name: pokerogue-web
            port:
              number: 8000
```

### 5. HAProxy 설정 추가
```bash
# /etc/haproxy/haproxy.cfg에 추가
frontend unified_frontend_8080
    use_backend metallb_backend_pokerogue if { hdr(host) -m sub pokerogue }

backend metallb_backend_pokerogue
    server pokerogue 172.27.1.102:80  # NGINX Ingress IP
```

---

## 📋 참고 정보

### DB 접속 정보
- Host: `pokerogue-db:3306` (클러스터 내부)
- Database: `pokerogue`
- User: `pokerogue`
- Password: `pokerogue`

### Docker Hub 이미지
- Backend: `ksi05298/rogueserver:latest`
- Frontend: `ceramicwhite/pokerogue:latest` (공식)

### 소스 리포지토리
- Backend: https://github.com/pagefaultgames/rogueserver
- Frontend: https://github.com/pagefaultgames/pokerogue

### 현재 클러스터 상태
```bash
kubectl get all -n pokerogue

# 예상 출력:
# - pokerogue-db-xxx: Running (1/1)
# - pokerogue-server-xxx: ErrImageNeverPull (재배포 필요)
```

---

## ⚠️ 주의사항

1. **buildkit 정리**: `/usr/bin/bin/` 디렉토리와 `/root/pokerogue/rogueserver/` 삭제 필요
2. **MariaDB Health Check**: `/usr/bin/mariadb-admin` 경로로 수정됨 (중요!)
3. **Frontend 이슈**: API 서버 연동을 위해 반드시 Ingress 필요
4. **이미지 Pull Policy**: Backend는 `Always`로 설정됨

---

## 🎯 최종 목표

1. ✅ MariaDB 작동
2. ✅ Backend Server 작동 확인
3. ✅ Frontend Web 배포
4. ✅ Ingress 설정
5. ✅ HAProxy 라우팅 추가
6. ✅ 전체 스택 테스트 (브라우저 접속 가능)

---

## ✅ 배포 완료! (2025-10-10 14:00)

### 최종 배포 상태
```bash
kubectl get all,ingress -n pokerogue

# 모든 Pod Running 상태:
# - pokerogue-db: 1/1 Running
# - pokerogue-server: 1/1 Running
# - pokerogue-web: 1/1 Running
# - pokerogue-ingress: 172.27.1.100
```

### 접속 URL
- **게임 플레이**: http://pokerogue.joonlog.store:48080/
- **Backend API**: http://pokerogue.joonlog.store:48080/api

### 주요 수정 사항
1. **Ingress 라우팅** (10-pokerogue-ingress.yaml)
   - `/` → pokerogue-web:8000 (Frontend)
   - `/api` → pokerogue-server:8001 (Backend API rewrite)

2. **Frontend Health Check** (08-web-deployment.yaml)
   - initialDelaySeconds: 60초
   - timeoutSeconds: 5초
   - Vite dev server 응답 시간 고려

3. **HAProxy 설정** (/etc/haproxy/haproxy.cfg)
   - Host-based routing: `pokerogue.joonlog.store`
   - Backend: 172.27.1.100:80 (NGINX Ingress)
