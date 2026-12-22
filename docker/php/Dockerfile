# syntax=docker/dockerfile:1
FROM php:8.3-fpm

COPY --from=mlocati/php-extension-installer:2.7 /usr/bin/install-php-extensions /usr/local/bin/

RUN install-php-extensions pdo_mysql mbstring zip exif pcntl soap gd bcmath intl sockets redis \
    && apt-get update && apt-get install -y --no-install-recommends unzip git default-mysql-client ffmpeg \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# Run as the host user so storage/ stays writable without chmod
RUN groupadd -g 1000 www && useradd -u 1000 -ms /bin/bash -g www www \
    && sed -i 's/^user = .*/user = www/; s/^group = .*/group = www/' /usr/local/etc/php-fpm.d/www.conf

COPY local.ini /usr/local/etc/php/conf.d/local.ini

# backend/ is gitignored and bind-mounted at runtime, so Laravel is deployed on container
# start (not at build time): fresh `laravel/laravel` if the dir is empty, else `composer install`.
COPY --chmod=755 <<'EOF' /usr/local/bin/deploy-backend
#!/bin/sh
set -e
DIR=/var/www/backend

# Started as root: the bind-mounted dir may have just been created by Docker as root-owned.
# Hand it to www (uid 1000, the host user) and re-run the rest as www.
if [ "$(id -u)" = 0 ]; then
    mkdir -p "$DIR"
    chown www:www "$DIR"
    exec setpriv --reuid=www --regid=www --init-groups env HOME=/home/www "$0" "$@"
fi

if [ ! -f "$DIR/artisan" ]; then
    echo "deploy-backend: no Laravel in $DIR, creating a fresh project..."
    TMP=$(mktemp -d)
    composer create-project laravel/laravel "$TMP/app" \
        --no-interaction --prefer-dist --no-scripts ${LARAVEL_VERSION:+"$LARAVEL_VERSION"}
    cp -a "$TMP/app/." "$DIR/"
    rm -rf "$TMP"
    cd "$DIR"
    composer run-script post-autoload-dump --no-interaction
    echo "deploy-backend: fresh Laravel deployed."
else
    echo "deploy-backend: Laravel found, installing dependencies..."
    cd "$DIR"
    composer install --no-interaction --prefer-dist
fi
EOF

ENV TZ=Europe/Kiev
WORKDIR /var/www/backend
