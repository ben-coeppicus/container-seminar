FROM alpine:3.25.0

RUN apk add --no-cache nginx curl bind-tools nano \
    && mkdir -p /run/nginx \
    && printf '%s\n' \
        'server {' \
        '    listen 8080;' \
        '    server_name _;' \
        '    root /var/www/html;' \
        '    index index.html;' \
        '}' > /etc/nginx/http.d/default.conf

COPY index.html /var/www/html/index.html

EXPOSE 8080

USER nginx

CMD ["nginx", "-g", "daemon off;"]