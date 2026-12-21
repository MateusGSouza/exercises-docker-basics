FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl && \
    curl -sL https://deb.nodesource.com/setup_16.x | bash && apt-get install nodejs -y 

WORKDIR /content

COPY . .

RUN npm install -g serve && npm install && npm run build

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]


