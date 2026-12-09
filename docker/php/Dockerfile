FROM php:8.3-fpm-alpine

ARG UID=1000
ARG GID=1000

# Langkah 1: paket sistem
RUN apk add --no-cache git unzip curl

# Langkah 2: library untuk ekstensi PHP
RUN apk add --no-cache libzip-dev libpng-dev libjpeg-turbo-dev libwebp-dev \
    freetype-dev icu-dev oniguruma-dev postgresql-dev

# Langkah 3: ffmpeg (untuk memproses video)
RUN apk add --no-cache ffmpeg

# Langkah 4: ekstensi PHP
RUN docker-php-ext-configure gd --with-jpeg --with-webp --with-freetype \
    && docker-php-ext-install -j2 pdo_pgsql pgsql bcmath pcntl zip gd intl mbstring opcache

# Langkah 5: ekstensi redis
RUN apk add --no-cache --virtual .build-deps $PHPIZE_DEPS \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && apk del .build-deps

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN addgroup -g ${GID} www && adduser -u ${UID} -G www -D -s /bin/sh www
USER www

WORKDIR /var/www/html
EXPOSE 9000
CMD ["php-fpm"]