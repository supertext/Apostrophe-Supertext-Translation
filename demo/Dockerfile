# Supertext Translation for Apostrophe: public demo (Railway). Build context = repository root:
#   docker build -f demo/Dockerfile -t supertext-apostrophe-demo .
FROM node:26-trixie-slim@sha256:0266f6c9d930c7e62881a56f737231ea23fc02b0e96703da0784a09032f71389

ENV NODE_ENV=production APOS_RELEASE_ID=supertext-demo PORT=8080
WORKDIR /app/demo
COPY demo/ /app/demo/
# The module itself goes to demo/module, which the demo installs (install-links: a copy).
COPY package.json index.js /app/demo/module/
COPY lib /app/demo/module/lib
COPY vendor /app/demo/module/vendor
COPY i18n /app/demo/module/i18n
COPY ui /app/demo/module/ui
RUN npm ci --no-audit --no-fund \
 && APOS_DB_URI=sqlite:///tmp/build.db node app @apostrophecms/asset:build \
 && rm -f /tmp/build.db* \
 && chmod +x /app/demo/docker/entrypoint.sh

EXPOSE 8080
# nosemgrep: missing-user -- demo image only: the entrypoint prepares the Railway volume, which is owned by root
CMD ["/app/demo/docker/entrypoint.sh"]
