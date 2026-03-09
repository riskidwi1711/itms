FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY . .
RUN go mod download && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o /out/tenant-service ./cmd/main.go

FROM alpine:3.20
RUN adduser -D -H -u 10001 appuser
WORKDIR /app
COPY --from=builder /out/tenant-service /app/tenant-service
USER appuser
EXPOSE 8082
ENTRYPOINT ["/app/tenant-service"]
