### Secret 사용하기

```bash
watch -n 3 "kubectl get pod,secret -o wide"
# 배포하고
k apply -f .
# pod 안으로 들어가기(shell)
k exec -it secret-test-deploy-5c7f6d956d-xfkrx -- sh
# 환경변수값 확인하기
echo $DB_PASSWORD

```