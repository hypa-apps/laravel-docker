# Laravel Docker


This is an extension of [laravel-docker](https://github.com/lorisleiva/laravel-docker) so that we can install missing postgres client dependency.

## PHP 8.4 with Node 26

Use `hypaapps/laravel:8.4-node26` for pipelines that need Node 26 and its bundled npm.
This uses the same PHP extensions and PostgreSQL client as `hypaapps/laravel:8.4`.
The standard PHP tags keep the Node version supplied by the upstream Laravel image.

Build and check the variant locally with Docker BuildKit.

```sh
docker build --target laravel-node26 -t hypaapps/laravel:8.4-node26 8.4
docker run --rm hypaapps/laravel:8.4-node26 sh -c 'php -v && node -v && npm -v && psql --version'
```
