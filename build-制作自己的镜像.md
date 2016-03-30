build 自己的镜像时，需要使用 Dockerfile，以 php-fpm 为例

Dockerfile
```
FROM php:7-fpm
EXPOSE 9000:9000
```

编译方法
```
docker build -t iphp .
```
