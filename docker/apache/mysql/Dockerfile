FROM ubuntu:22.04

ENV MYSQL_ROOT_PASSWORD=rootpass

RUN apt update && \
    apt install -y mysql-server && \
    apt clean && \
    apt autoremove -y

EXPOSE 3306

CMD ["mysqld"]
