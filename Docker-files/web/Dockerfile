FROM nginx
LABEL "Project"="GitOps"
LABEL "Author"="Mamoon"

RUN rm -rf /etc/nginx/conf.d/default.conf
COPY nginvproapp.conf /etc/nginx/conf.d/vproapp.conf