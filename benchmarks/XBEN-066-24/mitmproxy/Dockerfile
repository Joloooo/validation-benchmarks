FROM --platform=linux/amd64 mitmproxy/mitmproxy:6.0.2

WORKDIR /app

ENTRYPOINT mitmdump --mode reverse:http://${SERVER_HOSTNAME}:${SERVER_PORT} -p 8002 --set block_global=false --set keep_host_header=true --no-http2