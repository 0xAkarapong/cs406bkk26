FROM golang:1.27.3 AS builder

WORKDIR /app
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o main main.go

FROM alpine:3

COPY --from=builder /app/main /main
EXPOSE 4444
HEALTHCHECK --interval=10s --timeout=2s CMD wget -qO- http://localhost:4444/ || exit 1
ENTRYPOINT ["/main"]
