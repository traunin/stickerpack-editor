# Build executable
FROM golang:1.27.5-alpine3.25 AS builder

RUN apk add --no-cache git ffmpeg

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 go build -o api ./cmd/main.go

# Run
FROM alpine:3.25.1

RUN apk add --no-cache ffmpeg

WORKDIR /app

COPY --from=builder /app/api .

ENV PORT=8080

EXPOSE 8080

CMD ["./api"]
