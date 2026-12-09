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

ENV TZ=Europe/Kiev
WORKDIR /var/www/backend
