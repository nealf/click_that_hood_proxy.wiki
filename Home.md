Install:
```
docker run --name click_that_hood_proxy --rm -v "$PWD":/usr/src/app -w /usr/src/app node npm install
```
Run:
```
docker run --name clickthatburg-proxy -d -v "$PWD":/usr/src/app -w /usr/src/app --label traefik.frontend.entryPoints=http --expose 3000 node node app.js
```