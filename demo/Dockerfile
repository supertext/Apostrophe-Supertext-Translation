# Supertext Translation for Apostrophe: public demo (Railway). Build context = repository root:
#   docker build -f demo/Dockerfile -t supertext-apostrophe-demo .
FROM node:26-bookworm-slim@sha256:c54438ba7af5c051f986abcbd084d07111a0c442343f3c27941806a4dddcb57c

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
