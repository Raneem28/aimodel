FROM nginx:1.29.0

# Copy HTML files to nginx web root
COPY ./src/ /usr/share/nginx/html/

# Copy nginx template config (handles API_URL env variable injection)
COPY ./nginx.template.conf /etc/nginx/templates/default.conf.template

EXPOSE 80
