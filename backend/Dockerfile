FROM php:8.4-cli

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git unzip \
    && docker-php-ext-install pdo_mysql \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app

COPY composer.json composer.lock ./
RUN composer install --no-dev --optimize-autoloader --no-interaction --no-scripts

COPY . .
RUN mkdir -p storage

ENV PORT=3000
ENV CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt

EXPOSE 3000

CMD ["php", "bin/serve.php"]
