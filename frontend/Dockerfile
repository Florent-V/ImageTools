FROM node:24.23.0-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f AS build
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@11.17.0 --activate
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm run generate

# Caddy 2.11.9 (latest) ships Go modules with fixable HIGH CVEs: rebuild the same
# version (CADDY_VERSION, set by the builder image) with patched ones. Go back to
# the stock binary once an official release includes x/net >= 0.64.0 and
# compress >= 1.20.2. Keep both caddy FROM lines on the same version.
FROM caddy:2.11.9-builder-alpine@sha256:9b3b78b3c3217d80a9c3b1ed0bef225f88a08b13b6ab49d2acb9c25236ce2d8b AS caddy
RUN xcaddy build \
    --replace golang.org/x/net=golang.org/x/net@v0.64.0 \
    --replace github.com/klauspost/compress=github.com/klauspost/compress@v1.20.2 \
    --output /caddy

# Static files only: no Node at runtime. The dev stack stops at the `build` stage.
FROM caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
# The pinned base image lags behind Alpine security fixes.
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client libcrypto3 libssl3
COPY --from=caddy /caddy /usr/bin/caddy
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/.output/public /srv
# Unprivileged: port 8080, Caddy's state in /tmp
ENV XDG_DATA_HOME=/tmp XDG_CONFIG_HOME=/tmp
USER 10001:10001
EXPOSE 8080
# Body cap = largest upload limit + 10 MB of multipart overhead, so raising
# MAX_UPLOAD_MB / MAX_VIDEO_UPLOAD_MB never needs a second setting.
CMD ["sh", "-c", "a=${MAX_UPLOAD_MB:-50}; v=${MAX_VIDEO_UPLOAD_MB:-200}; export MAX_BODY_MB=$(( (a > v ? a : v) + 10 )); exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile"]
