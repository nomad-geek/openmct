# syntax=docker/dockerfile:1

# Build stage: production webpack build of OpenMCT, including the Nucleares plugin.
FROM --platform=$BUILDPLATFORM node:22.22-alpine3.24@sha256:f0a08e0402831ac4097e9825704bc2dfe6d2c1333de99686a89ca649159b02c8 AS build
WORKDIR /src
COPY package.json package-lock.json .npmrc ./
COPY e2e/package.json e2e/
# --ignore-scripts skips the `prepare` script (a full build plus tsc); the build runs explicitly below.
RUN --mount=type=cache,target=/root/.npm npm ci --ignore-scripts --no-audit --no-fund
COPY . .
ENV NODE_OPTIONS=--max-old-space-size=3072
RUN npm run build:prod

# Runtime stage: unprivileged nginx (uid 101, port 8080). No RUN here, so this stage needs no emulation.
FROM nginxinc/nginx-unprivileged:1.31.7-alpine3.24@sha256:c3bcf3d1a53a027bfa515b9fe4fbbe7bf6b791476a5af853de439ad494b145bd
ENV MCT_NUKE_UPSTREAM=mct_nuke:8081 \
    NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1 \
    NGINX_ENVSUBST_FILTER=^(MCT_NUKE_UPSTREAM|NGINX_LOCAL_RESOLVERS)$
COPY --link deploy/nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY --link --from=build /src/dist /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD ["wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8080/healthz"]
