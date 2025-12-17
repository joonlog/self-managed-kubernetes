# PokéRogue Kubernetes Deployment

이 디렉토리는 PokéRogue 게임을 Kubernetes 클러스터에 배포하기 위한 완전한 매니페스트 파일을 포함합니다.

## 아키텍처

3-tier 아키텍처로 구성:

1. **Database (MariaDB)**: 사용자 데이터 및 게임 세이브 저장
   - Port: 3306
   - Storage: Longhorn 10Gi PVC

2. **Backend Server (rogueserver)**: Go 기반 API 서버
   - Port: 8001
   - 이미지: `ceramicwhite/rogueserver:latest`

3. **Frontend Web (pokerogue)**: 게임 클라이언트 UI
   - Port: 8000
   - 이미지: `ceramicwhite/pokerogue:latest`

## 배포 순서

```bash
# 1. Namespace 생성
kubectl apply -f 01-namespace.yaml

# 2. Database 배포 (PVC, Secret, Deployment, Service)
kubectl apply -f 02-mariadb-pvc.yaml
kubectl apply -f 03-mariadb-secret.yaml
kubectl apply -f 04-mariadb-deployment.yaml
kubectl apply -f 05-mariadb-service.yaml

# 3. DB가 준비될 때까지 대기 (중요!)
kubectl wait --for=condition=ready pod -l app=pokerogue-db -n pokerogue --timeout=300s

# 4. Backend 서버 배포
kubectl apply -f 06-rogueserver-deployment.yaml
kubectl apply -f 07-rogueserver-service.yaml

# 5. Backend가 준비될 때까지 대기
kubectl wait --for=condition=ready pod -l app=pokerogue-server -n pokerogue --timeout=300s

# 6. Frontend 웹 배포
kubectl apply -f 08-web-deployment.yaml
kubectl apply -f 09-web-service.yaml

# 또는 한번에 배포
kubectl apply -f .
```

## 배포 확인

```bash
# Pod 상태 확인
kubectl get pods -n pokerogue

# 기대 출력:
# NAME                               READY   STATUS    RESTARTS   AGE
# pokerogue-db-xxxxxxxxx-xxxxx       1/1     Running   0          5m
# pokerogue-server-xxxxxxxxx-xxxxx   1/1     Running   0          3m
# pokerogue-web-xxxxxxxxx-xxxxx      1/1     Running   0          1m

# Service 확인
kubectl get svc -n pokerogue

# 로그 확인
kubectl logs -n pokerogue -l app=pokerogue-server
kubectl logs -n pokerogue -l app=pokerogue-web

# DB 접속 테스트
kubectl exec -it -n pokerogue deployment/pokerogue-db -- mysql -u pokerogue -ppokerogue -e "SHOW DATABASES;"
```

## 접속 방법

Ingress를 설정하기 전 테스트:

```bash
# 포트 포워딩으로 로컬 테스트
kubectl port-forward -n pokerogue svc/pokerogue-web 8000:8000

# 브라우저에서 접속
# http://localhost:8000
```

## Ingress 설정 (다음 단계)

HAProxy 설정에 추가할 내용:

```
# /etc/haproxy/haproxy.cfg
frontend unified_frontend_8080
    # 기존 설정...
    use_backend metallb_backend_pokerogue if { hdr(host) -m sub pokerogue }

backend metallb_backend_pokerogue
    server pokerogue 172.27.1.102:80  # NGINX Ingress IP
```

Kubernetes Ingress 리소스:

```yaml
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

## 주의사항

1. **DB 비밀번호**: `03-mariadb-secret.yaml`의 비밀번호를 반드시 변경하세요!
2. **순차 배포**: DB → Server → Web 순서로 배포해야 합니다
3. **리소스**: 각 컴포넌트마다 CPU/메모리 리소스 제한이 설정되어 있습니다
4. **Health Check**: Liveness/Readiness Probe가 설정되어 있습니다

## 트러블슈팅

### Pod이 CrashLoopBackOff 상태
```bash
# 로그 확인
kubectl logs -n pokerogue <pod-name>

# 일반적인 원인:
# - DB 연결 실패: DB Pod이 먼저 준비되었는지 확인
# - 이미지 pull 실패: 이미지 이름 확인
# - 환경 변수 오류: Secret 설정 확인
```

### DB 연결 오류
```bash
# DB Pod 내부에서 연결 테스트
kubectl exec -it -n pokerogue deployment/pokerogue-db -- mysql -u pokerogue -ppokerogue

# Backend에서 DB 연결 테스트
kubectl exec -it -n pokerogue deployment/pokerogue-server -- nc -zv pokerogue-db 3306
```

## 정리

```bash
# 모든 리소스 삭제
kubectl delete namespace pokerogue

# PVC는 별도로 삭제 필요할 수 있음
kubectl delete pvc -n pokerogue pokerogue-db-pvc
```
