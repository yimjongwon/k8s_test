

# deploy.yaml 적용하기 
k apply -f deploy.yaml 

# pod 확인
k get pod
# deploy 확인
k get deploy

# 새로운 보조 터미널 열어서 3초마다 pod 감지하는 프로세스 시작
watch -n 3 "kubectl get pod -o wide"

# deploy 제거
k delete -f deploy.yaml

## httpd:alpine 이미지 이용해서 deploy2.yaml 문서를 만들어서 pod 2개를 띄워 보세요
# httpd 는 apache 웹서버 이미지 입니다

# deploy2.yaml 파일 적용
k apply -f deploy2.yaml
# deploy2.yaml 파일 삭제
k delete -f deploy2.ymal

# 현재 경로에 있는 모든 yaml 파일을 읽어서 적용
k apply -f .
# 현재 경로에 있는 모든 yaml 파일 삭제
k delete -f .
