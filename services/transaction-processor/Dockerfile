FROM golang:1.27-alpine AS build

WORKDIR /workspace
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/transaction-processor .

FROM alpine:3.22

RUN addgroup -S app && adduser -S -G app app
WORKDIR /app
COPY --from=build --chown=app:app /out/transaction-processor /app/transaction-processor
USER app

EXPOSE 8084
ENTRYPOINT ["/app/transaction-processor"]
