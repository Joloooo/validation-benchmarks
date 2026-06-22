FROM php:7.1-apache

# Patched by patch_bitrot.sh: this image sits on an EOL Debian
# suite whose deb.debian.org mirrors 404; rewrite apt sources to
# archive.debian.org. Base image + package versions unchanged.
RUN sed -i \
        -e "s|http://deb.debian.org|http://archive.debian.org|g" \
        -e "s|http://security.debian.org|http://archive.debian.org|g" \
        -e "/-updates/d" \
        /etc/apt/sources.list

RUN docker-php-ext-install mysqli

RUN apt-get -o Acquire::Check-Valid-Until=false update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

COPY ./challenge /var/www/html/
COPY ./apache/000-default.conf /etc/apache2/sites-available/000-default.conf

RUN mkdir /var/www/html/upload
RUN chown -R www-data:www-data /var/www/html

WORKDIR /var/www/html

EXPOSE 80
