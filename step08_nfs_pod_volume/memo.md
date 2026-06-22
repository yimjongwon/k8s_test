```bash
watch -n 3 "kubectl get pod,service,pv,pvc -o wide"

k apply -f pv.yaml
k apply -f pvc.yaml
k apply -f pod.yaml

# pod1 에 접속해서 hello.txt 파일을 만든다 
kubectl exec -it pod1 -- sh -c "echo 'Hello from pod1' > /mount01/hello.txt"
# 내용확인
kubectl exec -it pod1 -- cat /mount01/hello.txt

# nfs 서버에서도 확인
ssh user1@172.16.8.203 "ls -al /nfs/shared/pv-test-1"

# pod 만 삭제후에
k delete -f pod.yaml

# 다시 배포해서
k apply -f pod.yaml

# 동일한 pv를 사용하는지 확인
kubectl exec -it pod1 -- cat /mount01/hello.txt

# 이번에는 pod 와 pvc를 삭제해 보자
k delete -f pod.yaml
k delete -f pvc.yaml

# pv는 Released 된 상태로 남아 있는 것을 확인한다
k get pv

# 다시 pod와 pvc를 배포 해보자
k apply -f pod.yml
k apply -f pvc.yml

# pod 와 pvc가 모두 pending 상태인것을 알수가 있다.

# pv를 에디터 모드로 열어서 예전 pvc와의 연결고리(설정정보, 지문)를 삭제 해주어야 한다
k edit pv pv01

```