FROM node:22-bookworm@sha256:9e8b1147e80ab337b0f2f41bfac690fea276ca07260da6131096cee403152d63 AS builder
ENV CRONICLE_VERSION=0.9.150
WORKDIR /opt/cronicle
ARG CRONICLE_SHA256=76eec655e91c01663afda6777209d2a70412afa9adf204cd1664b48c71ec3e06
RUN curl -fsSL --retry 3 -o /tmp/cronicle.tar.gz "https://codeload.github.com/jhuckaby/Cronicle/tar.gz/refs/tags/v${CRONICLE_VERSION}" && \
    echo "${CRONICLE_SHA256}  /tmp/cronicle.tar.gz" | sha256sum -c - && \
    tar -xzf /tmp/cronicle.tar.gz --strip-components=1 && \
    rm /tmp/cronicle.tar.gz && \
    npm ci --no-audit --no-fund
COPY ./patches /tmp/patches
RUN patch --batch --fuzz=0 lib/engine.js < /tmp/patches/engine.patch
COPY docker-entrypoint.js ./bin/


FROM node:22-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
RUN apk add --no-cache procps curl bash
COPY --from=builder /opt/cronicle/ /opt/cronicle/
WORKDIR /opt/cronicle
ENV CRONICLE_foreground=1
ENV CRONICLE_echo=1
ENV CRONICLE_color=1
ENV debug_level=1
ENV HOSTNAME=main
RUN node bin/build.js dist && bin/control.sh setup
CMD ["node", "bin/docker-entrypoint.js"]
