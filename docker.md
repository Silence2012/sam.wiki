# https://hub.docker.com/r/hyper/docker-registry-web/

mkdir conf
openssl req -new -newkey rsa:4096 -days 3650 -subj "/CN=localhost" \
        -nodes -x509 -keyout conf/auth.key -out conf/auth.cert


docker run -v $(pwd)/conf/registry-srv.yml:/etc/docker/registry/config.yml:ro \
            -v $(pwd)/conf/auth.cert:/etc/docker/registry/auth.cert:ro -p 9001:5000  --name registry-srv-2 -d registry:2 


docker run -v $(pwd)/conf/registry-web.yml:/conf/config.yml:ro \
           -v $(pwd)/conf/auth.key:/conf/auth.key -v $(pwd)/db:/data \
           -it -p 9090:8080 --link registry-srv-2 --name registry-web hyper/docker-registry-web   