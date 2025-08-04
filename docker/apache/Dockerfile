FROM ubuntu:22.04

RUN apt update && \
    apt install -y apache2 && \
    apt clean && \
    apt autoremove -y

EXPOSE 80

CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
