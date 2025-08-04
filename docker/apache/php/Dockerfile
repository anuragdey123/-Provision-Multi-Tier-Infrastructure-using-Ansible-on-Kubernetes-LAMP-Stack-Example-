FROM ubuntu:22.04

RUN apt update && \
    apt install -y php libapache2-mod-php && \
    apt clean && \
    apt autoremove -y

CMD ["php", "-S", "0.0.0.0:80", "-t", "/var/www/html"]
