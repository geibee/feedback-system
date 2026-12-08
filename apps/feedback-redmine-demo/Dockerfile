FROM --platform=$BUILDPLATFORM docker.io/library/node:22.18.0-bookworm-slim@sha256:752ea8a2f758c34002a0461bd9f1cee4f9a3c36d48494586f60ffce1fc708e0e AS build
WORKDIR /workspace
COPY package.json package-lock.json ./
COPY contracts/feedback/package.json contracts/feedback/package.json
COPY packages/feedback-core/package.json packages/feedback-core/package.json
COPY packages/feedback-client/package.json packages/feedback-client/package.json
COPY packages/feedback-connector-sdk/package.json packages/feedback-connector-sdk/package.json
COPY packages/feedback-envelope/package.json packages/feedback-envelope/package.json
COPY packages/feedback-gateway/package.json packages/feedback-gateway/package.json
COPY packages/feedback-controller/package.json packages/feedback-controller/package.json
COPY packages/feedback-web-component/package.json packages/feedback-web-component/package.json
COPY packages/feedback-react/package.json packages/feedback-react/package.json
COPY packages/feedback-connector-redmine/package.json packages/feedback-connector-redmine/package.json
COPY packages/feedback-connector-jira-cloud/package.json packages/feedback-connector-jira-cloud/package.json
COPY packages/feedback-dom-capture/package.json packages/feedback-dom-capture/package.json
COPY packages/feedback-react-ui/package.json packages/feedback-react-ui/package.json
COPY packages/feedback-maplibre/package.json packages/feedback-maplibre/package.json
COPY packages/feedback-redmine-core/package.json packages/feedback-redmine-core/package.json
COPY packages/feedback-redmine-react/package.json packages/feedback-redmine-react/package.json
COPY packages/feedback-redmine-plugin/package.json packages/feedback-redmine-plugin/package.json
COPY packages/feedback-redmine-gateway/package.json packages/feedback-redmine-gateway/package.json
COPY packages/feedback-redmine-ops/package.json packages/feedback-redmine-ops/package.json
COPY apps/feedback-redmine-gateway-reference/package.json apps/feedback-redmine-gateway-reference/package.json
COPY apps/feedback-redmine-demo/package.json apps/feedback-redmine-demo/package.json
COPY apps/feedback-service/package.json apps/feedback-service/package.json
COPY apps/feedback-service-runtime/package.json apps/feedback-service-runtime/package.json
COPY tests/redmine-conformance/package.json tests/redmine-conformance/package.json
COPY tests/redmine-browser-e2e/package.json tests/redmine-browser-e2e/package.json
COPY tests/feedback-provider-acceptance/package.json tests/feedback-provider-acceptance/package.json
COPY tests/fixtures/feedback-web-component-vanilla/package.json tests/fixtures/feedback-web-component-vanilla/package.json
COPY tests/fixtures/feedback-redmine-plugin-vanilla/package.json tests/fixtures/feedback-redmine-plugin-vanilla/package.json
RUN npm ci --ignore-scripts --no-audit --no-fund
COPY contracts/feedback contracts/feedback
COPY packages/feedback-core packages/feedback-core
COPY packages/feedback-client packages/feedback-client
COPY packages/feedback-controller packages/feedback-controller
COPY packages/feedback-react packages/feedback-react
COPY packages/feedback-dom-capture packages/feedback-dom-capture
COPY packages/feedback-react-ui packages/feedback-react-ui
COPY packages/feedback-maplibre packages/feedback-maplibre
COPY packages/feedback-redmine-core packages/feedback-redmine-core
COPY packages/feedback-redmine-react packages/feedback-redmine-react
COPY packages/feedback-redmine-plugin packages/feedback-redmine-plugin
COPY apps/feedback-redmine-demo apps/feedback-redmine-demo
RUN npm --workspace @geibee/feedback-contracts run build \
  && npm --workspace @geibee/feedback-core run build \
  && npm --workspace @geibee/feedback-client run build \
  && npm --workspace @geibee/feedback-controller run build \
  && npm --workspace @geibee/feedback-react run build \
  && npm --workspace @geibee/feedback-dom-capture run build \
  && npm --workspace @geibee/feedback-react-ui run build \
  && npm --workspace @geibee/feedback-maplibre run build \
  && npm --workspace @geibee/feedback-redmine-core run build \
  && npm --workspace @geibee/feedback-redmine-react run build \
  && npm --workspace @geibee/feedback-redmine-plugin run build \
  && npm --workspace @geibee/redmine-demo run build

FROM docker.io/nginxinc/nginx-unprivileged:1.31.4-alpine@sha256:901e944d1f4fc2bd077e8f5568b98c1f6f8cdacf6b97a87747c43134a339b9a7
USER root
RUN apk upgrade --no-cache libcrypto3 libssl3 libexpat libuuid pcre2 tiff libx11 \
  && apk add --upgrade --no-cache 'brotli-libs>=1.2.1-r0' \
    'curl>=8.23.0-r0' 'libcurl>=8.23.0-r0' \
    'musl>=1.2.6-r3' 'musl-utils>=1.2.6-r3' \
    'libxslt>=1.1.43-r4' \
    'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32'
ARG VERSION=dev
ARG REVISION=unknown
LABEL org.opencontainers.image.title="Feedback Redmine local demo" \
  org.opencontainers.image.version="$VERSION" \
  org.opencontainers.image.revision="$REVISION" \
  org.opencontainers.image.source="https://github.com/geibee/feedback-system"
COPY --from=build /workspace/apps/feedback-redmine-demo/dist /usr/share/nginx/html
COPY apps/feedback-redmine-demo/nginx.conf /etc/nginx/nginx.conf
USER 101
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD ["wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8080/health"]
