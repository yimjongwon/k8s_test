```bash
watch -n 3 "kubectl  get pod,pv,svc,pvc,secret,cm -o wide"

k exec -it pg-main-76578dc8d4-njw8k -- /bin/bash

psql -U scott -d scott_db -h localhost

select * from member;

# pod의 정보를 자세히 확인
k get pod -o wide
# k8s 내부이기때문에 netcat 이용해서 5432 port를 잘 리스닝하고있는지 확인
nc -zv <pg-main-ip> 5432
nc -zv 192.168.166.160 5432
```