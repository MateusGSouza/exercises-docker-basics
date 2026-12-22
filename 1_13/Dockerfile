FROM golang:1.16

WORKDIR /app

COPY . .

RUN go build && go test ./...

EXPOSE 8080

CMD ["./server"]
