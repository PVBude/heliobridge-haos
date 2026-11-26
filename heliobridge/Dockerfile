# syntax=docker/dockerfile:1
FROM ghcr.io/longsleep/heliobridge:0.9.1 AS upstream

FROM ghcr.io/home-assistant/aarch64-base:latest

LABEL \
    io.hass.version="0.9.1.2" \
    io.hass.type="app" \
    io.hass.arch="aarch64"

RUN apk add --no-cache su-exec \
    && adduser -D -H -u 65532 heliobridge

COPY --from=upstream /heliobridge /usr/local/bin/heliobridge
COPY run.sh /run.sh
RUN chmod 0755 /run.sh

CMD ["/run.sh"]
