FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY . .
RUN go mod download && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o /out/auth-service ./cmd/main.go

FROM alpine:3.20
RUN adduser -D -H -u 10001 appuser
WORKDIR /app
COPY --from=builder /out/auth-service /app/auth-service
USER appuser
EXPOSE 8081
ENTRYPOINT ["/app/auth-service"]
