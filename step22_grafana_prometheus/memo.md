
## 프로메테우스, 그라파나 스택 설치

```bash
# 1. 프로메테우스 커뮤니티 헬름 레포지토리 등록
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# 2. 메뉴판 최신화 (아까  명령어!)
helm repo update


# 3. 모니터링 전용 방(Namespace) 생성
kubectl create namespace monitoring

# 4. 커스텀 변수(my-values.yaml)를 적용해서 설치!
helm install my-kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f my-values.yaml

### grafana를 service type LoadBalancer로 변경하고 다시 적용해보기
```yaml
grafana:
  adminPassword: "admin" # 비밀번호 쉽게 고정
  service:
    type: LoadBalancer
    nodePort: 32000
```


# my-values.yaml 파일 수정하고 다시 적용하고 싶으면 helm upgrade 로 실행하면 된다.
helm upgrade my-kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f my-values.yaml

helm ls -n monitoring
kubectl get pod,svc -n monitoringkubectl get pod,svc -n monitoring
```
### 웹브라우저로 접속해 보기 NodePort 32000, 32100

http://172.16.8.10:32000
http://172.16.8.10:32100

### 웹브라우저로 접속해 보기 LoadBalancer

http://172.16.8.31