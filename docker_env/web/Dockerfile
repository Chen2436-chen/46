# 不需要构建，直接使用已构建的 dist
FROM nginx:alpine
COPY ./web/dist /usr/share/nginx/html
COPY ./docker_env/nginx/my.conf /etc/nginx/conf.d/my.conf