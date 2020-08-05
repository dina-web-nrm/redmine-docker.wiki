
```
proxy:
  image: jwilder/nginx-proxy
  environment:
      - NGINX_MAX_BODY_SZ=100m
  ports:
    - "80:80"
    - "443:443"
  volumes:
    - /var/run/docker.sock:/tmp/docker.sock:ro
    - ./certs:/etc/nginx/certs:ro
    - ./nginx-proxy.conf:/etc/nginx/conf.d/nginx-proxy.conf:ro

```