FROM lorisleiva/laravel-docker:8.4 AS laravel

RUN apk add --no-cache postgresql-client
RUN docker-php-ext-install ftp

FROM node:26-alpine AS node26
FROM laravel AS laravel-node26

# Keep the Node binary and its bundled npm together, ahead of Alpine's packages on PATH.
COPY --from=node26 /usr/local/bin/node /usr/local/bin/node
COPY --from=node26 /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && node -e "require('node:assert').equal(process.versions.node.split('.')[0], '26')" \
    && npm --version && npx --version

# A build without --target keeps the existing PHP 8.4 image.
FROM laravel AS default
