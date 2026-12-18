FROM nginx:1.30.9@sha256:2ece2c0e9b7e6585b9877609bb3d843d8fd336abc61a05b5b11661e313fdc442
ENV NGINX_ENVSUBST_OUTPUT_DIR=/etc/nginx
ENV NGINX_ENVSUBST_FILTER="^(UPSTREAM|FORWARD_TARGET)$"
COPY nginx.conf.template /etc/nginx/templates/nginx.conf.template
