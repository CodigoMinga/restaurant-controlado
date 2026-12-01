FROM composer:2.2 AS composer
FROM php:7.4-fpm-alpine AS php

RUN apk add --no-cache unzip \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS \
    && docker-php-ext-install pdo_mysql \
    && apk del .build-deps

COPY --from=composer /usr/bin/composer /usr/local/bin/composer
WORKDIR /var/www/html

FROM php AS production
RUN cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
COPY . .
RUN composer install --no-dev --prefer-dist --optimize-autoloader --no-interaction \
    && chown -R www-data:www-data storage bootstrap/cache

FROM nginx:stable-alpine AS nginx
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY public/ /var/www/html/public/
