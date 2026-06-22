```bash

k apply -f .
k exec -it nginx-custom-pod이름 -- /bin/bash
k exec -it nginx-custom-74877845c4-7ctfn -- /bin/bash
cat /etc/nginx/nginx.conf

k delete -f .

```