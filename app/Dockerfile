FROM golang:1.27.3 AS builder

WORKDIR /app
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o main main.go

FROM scratch

COPY --from=builder /app/main /main
EXPOSE 4444
ENTRYPOINT ["/main"]
