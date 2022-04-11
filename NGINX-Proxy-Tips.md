### Configuring NGINX and NGINX Plus as a Web Server

* https://docs.nginx.com/nginx/admin-guide/web-server/web-server/?_bt=569765980287&_bk=&_bm=&_bn=g&_bg=130682555269&gclid=Cj0KCQjwl7qSBhD-ARIsACvV1X0LE5ym95FA0OwC9JMSnKtX4OAIRalhhRAiG8O9wh7bzh2ujiSIQ28aAshxEALw_wcB

* Understanding Nginx Server and Location Block Selection Algorithms
https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms

* NGINX Reverse Proxy
https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

```
To pass a request to an HTTP proxied server, the proxy_pass directive is specified inside a location. For example:

location /some/path/ {
    proxy_pass http://www.example.com/link/;
}
```

* Understanding Nginx proxy_pass and url path translations:
https://tarunlalwani.com/post/nginx-proxypass-server-paths/