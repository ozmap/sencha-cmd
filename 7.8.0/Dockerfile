# syntax=docker/dockerfile:1.7

ARG JAVA_IMAGE=eclipse-temurin:8-jre-jammy
ARG SENCHA_CMD_VERSION=7.8.0.59
ARG SENCHA_CMD_ARCHIVE=SenchaCmd-7.8.0.59-linux-amd64.sh.zip
ARG SENCHA_CMD_URL=https://cdn.sencha.com/cmd/7.8.0.59/no-jre/SenchaCmd-7.8.0.59-linux-amd64.sh.zip
ARG SENCHA_CMD_SHA256=e2d011b30214df1c49ee85375eb2e1a1668c7e89ebcfd322a7957b17f0800915

FROM --platform=$BUILDPLATFORM ${JAVA_IMAGE} AS installer

ARG SENCHA_CMD_VERSION
ARG SENCHA_CMD_ARCHIVE
ARG SENCHA_CMD_URL
ARG SENCHA_CMD_SHA256

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        unzip \
        fontconfig \
        libfreetype6 \
    && rm -rf /var/lib/apt/lists/*

RUN curl --fail --silent --show-error --location "${SENCHA_CMD_URL}" -o /tmp/sencha.zip \
    && echo "${SENCHA_CMD_SHA256}  /tmp/sencha.zip" | sha256sum -c - \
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