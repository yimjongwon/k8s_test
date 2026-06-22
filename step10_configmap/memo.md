### configmap 활용하기
>configmap 에 어떤 정보를 저장한다음 해당 정보를 container 의 환경변수로 활용하기도 한다.

```bash
kubectl get pod,svc,pv,pvc -o wide 

k apply -f .
k get cm

# pod 내부로 진입
k exec -it my-deploy-f6fc7fddd-kg5q7  -- /bin/bash

root@my-deploy-f6fc7fddd-kg5q7:/# echo $APP_MODE
development
root@my-deploy-f6fc7fddd-kg5q7:/# echo $GREETING_MSG 
hello, configmap!
```