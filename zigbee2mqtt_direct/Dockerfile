ARG BUILD_FROM
FROM ${BUILD_FROM}

ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION
ARG Z2M_REPOSITORY
ARG Z2M_REF

LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}" \
    maintainer="dmatscheko" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant add-on" \
    org.opencontainers.image.authors="dmatscheko" \
    org.opencontainers.image.licenses="GPL-3.0" \
    org.opencontainers.image.url="${BUILD_REPOSITORY}" \
    org.opencontainers.image.source="${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="${BUILD_REPOSITORY}/blob/main/zigbee2mqtt_direct/README.md" \
    org.opencontainers.image.created="${BUILD_DATE}" \
    org.opencontainers.image.revision="${BUILD_REF}" \
    org.opencontainers.image.version="${BUILD_VERSION}"

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN apk add --no-cache \
    bash \
    eudev-libs \
    git \
    jq \
    linux-headers \
    make \
    g++ \
    nodejs \
    npm \
    python3 \
    tini

WORKDIR /opt

RUN git clone --depth 1 --branch "${Z2M_REF}" "${Z2M_REPOSITORY}" zigbee2mqtt \
    && cd /opt/zigbee2mqtt \
    && corepack enable \
    && pnpm install --frozen-lockfile \
    && pnpm run build \
    && pnpm store prune

COPY rootfs /

RUN chmod +x /etc/services.d/zigbee2mqtt/run

WORKDIR /opt/zigbee2mqtt
