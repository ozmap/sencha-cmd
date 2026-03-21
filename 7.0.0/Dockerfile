# syntax=docker/dockerfile:1.7

ARG JAVA_IMAGE=eclipse-temurin:8-jre-jammy
ARG SENCHA_CMD_VERSION=7.0.0.40
ARG SENCHA_CMD_ARCHIVE=SenchaCmd-7.0.0.40-linux-amd64.sh.zip
ARG SENCHA_CMD_URL=http://cdn.sencha.com/cmd/7.0.0.40/no-jre/SenchaCmd-7.0.0.40-linux-amd64.sh.zip

FROM --platform=$BUILDPLATFORM ${JAVA_IMAGE} AS installer

ARG SENCHA_CMD_VERSION
ARG SENCHA_CMD_ARCHIVE
ARG SENCHA_CMD_URL

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        unzip \
        fontconfig \
        libfreetype6 \
    && rm -rf /var/lib/apt/lists/*

RUN curl --fail --silent --show-error --location "${SENCHA_CMD_URL}" -o /tmp/sencha.zip \
    && unzip -q /tmp/sencha.zip -d /tmp \
    && rm -f /tmp/sencha.zip \
    && chmod +x "/tmp/${SENCHA_CMD_ARCHIVE%.zip}" \
    && "/tmp/${SENCHA_CMD_ARCHIVE%.zip}" -q -dir "/opt/Sencha/Cmd/${SENCHA_CMD_VERSION}" \
    && rm -f "/tmp/${SENCHA_CMD_ARCHIVE%.zip}"

FROM ${JAVA_IMAGE}

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
        fontconfig \
        libfreetype6 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=installer /opt/Sencha /opt/Sencha

WORKDIR /app

ENV PATH="/opt/Sencha/Cmd:${PATH}"

ENTRYPOINT ["/opt/Sencha/Cmd/sencha"]