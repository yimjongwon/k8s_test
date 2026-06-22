```bash

watch -n 3 "kubectl get pod,deploy -o wide"

# 파드의 이름을 검색해서
k get pod

# 파드의 이름이 "deploy이름-랜덤문자열" 임을 확인

# 파드의 이름을 복사해서 아래를 실행
k exec -it <pod 이름1> -- sh -c "echo 'hello from pod1' >> /mount01/message.txt"
k exec -it nginx-deploy-69bd85f9b-5bbcq -- sh -c "echo 'hello from pod1' >> /mount01/message.txt"

kubectl exec -it <pod 이름1> -- cat /mount01/message.txt
kubectl exec -it nginx-deploy-69bd85f9b-5bbcq -- cat /mount01/message.txt

kubectl exec -it <pod 이름2> -- cat /mount01/message.txt
kubectl exec -it nginx-deploy-69bd85f9b-jjgq2 -- cat /mount01/message.txt

k exec -it <pod 이름2> -- sh -c "echo 'hello from pod1' >> /mount01/message.txt"
k exec -it nginx-deploy-69bd85f9b-jjgq2 -- sh -c "echo 'hello from pod2' >> /mount01/message.txt"

kubectl exec -it <pod 이름1> -- cat /mount01/message.txt
kubectl exec -it nginx-deploy-69bd85f9b-5bbcq -- cat /mount01/message.txt

```