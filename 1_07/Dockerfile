FROM ubuntu:24.04

# RUN apt-get upgrade -y && apt-get install curl -y

RUN apt-get update -y && \
  apt-get install curl -y

WORKDIR /usr/src/app

COPY ./script.sh .

CMD ["./script.sh"]
