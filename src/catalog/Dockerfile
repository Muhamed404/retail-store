#stage 1
FROM golang:1.23-bookworm AS build
WORKDIR /opt
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o ./out/app .


#stage 2    
FROM debian:bookworm-slim 
WORKDIR /opt
COPY --from=build /opt/out/app ./app
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

RUN groupadd app && useradd -r -g app app
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD curl -f localhost:8080/health || exit 1 
EXPOSE 8080
CMD ["./app"]
