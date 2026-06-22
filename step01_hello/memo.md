# memo.md

# pod1.yaml 문서를 클러스터에 적용하기
kubectl apply -f <파일명>
kubectl apply -f pod1.yaml

# 현재 실행중인 pod 목록 검색
kubectl get pod
# 현재 실행중인 pod 목록 좀더 자세히 검색
kubectl get pod -o wide

# host 의 8888 port 를 pod의 80 port로 연결해주는 NodePort 서비스 만들기
# 노출되는 node의 port는 30000 ~ 32767 사이에서 랜덤하게 배정이 된다.
kubectl expose pod nginx-pod --type=NodePort --name=nginx-pod-svc --port=8888 --target-port=80 \
--labels="color=blue"

# 실행중인 서비스 목록 검색
kubectl get svc

# 실행중인 서비스 목록 자세히 검색
kubectl get svc -o wide

# kubuctl get svc해서 배정된 port 번호를 확인한 다음
kubuctl get svc
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP          81m
nginx-pod-svc   NodePort    10.102.89.253   <none>        8888:32293/TCP   12s

# 모든 node에대해 실행해 본다.
http://172.16.8.10:32293/
http://172.16.8.11:32293/
http://172.16.8.12:32293/

# pod 삭제하기
kubectl delete pod <파드명>
# pod 삭제하기 방법2
kubectl delete -f <yaml 파일명>

# 실습후에 vmware를 끌때
master node 를 먼저 끄고 -> node1, node2를 끈다

# 다시 vmware를 켤때
node1, node2를 먼저 켜고 -> master node를 킨다