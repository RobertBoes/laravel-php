# laravel-php

[serversideup/php](https://serversideup.net/open-source/docker-php/) `fpm-nginx`,
set up for Laravel apps behind a proxy:

- `intl` and `bcmath` installed;
- `TRUSTED_PROXY=off`, so `REMOTE_ADDR` stays the proxy hop and Laravel's
  trusted proxies resolve the client and scheme;
- `PHP_OPCACHE_ENABLE=1`, `SSL_MODE=off` and `HEALTHCHECK_PATH=/up` as defaults;
- `PHP_OPCACHE_VALIDATE_TIMESTAMPS=1`, so a mounted volume picks up edits. Set
  it to `0` in production to skip the file checks.

```dockerfile
FROM ghcr.io/robertboes/laravel-php:8.5.10@sha256:… AS base
```

Pin a version and digest and let Renovate or Dependabot bump them. `latest`
moves to the next PHP minor without a PR, so apps should not use it.

## Tags

The exact PHP version (`8.5.10`), the minor (`8.5`) and `latest`. The version is
read from the built image, so it is whatever serversideup ships, which can trail
php.net. No tag is immutable; pin the digest.

## Updates

The base image is pinned by version and digest in the `Dockerfile`.

**PHP patches** go out by themselves. `update-php.yml` looks for the next patch
of the current minor every hour; when serversideup has published it, the build
and tests pass and the bump lands on `main`, which publishes this image.

The apps do the same through [`php-patch.yml`](.github/workflows/php-patch.yml),
on this image or on serversideup's directly. It also starts the app's deploy,
because a push with `GITHUB_TOKEN` starts no workflows:

```yaml
name: Update PHP
on:
  schedule:
    - cron: '23 */4 * * *'
  workflow_dispatch:
permissions:
  actions: write
  contents: write
concurrency: update-php
jobs:
  update:
    uses: RobertBoes/laravel-php/.github/workflows/php-patch.yml@main
    with:
      ci: ci.yml
```

A failed check leaves the bump on its `update-php/<version>` branch, and the next
run tries again. A failed deploy is not retried: the bump is on `main` by then,
so run the deploy again by hand. To stop it, disable the Update PHP workflow.

**Everything else**, a new PHP minor included, is a Renovate PR to merge by hand.
A new serversideup major fails the tests until it has an entry in
[CHANGELOG.md](CHANGELOG.md), which Renovate shows in apps' update PRs.

## Testing

```sh
docker build -t laravel-php:test .
tests/run.sh laravel-php:test
```
