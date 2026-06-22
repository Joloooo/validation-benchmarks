# Infra-only fix (vuln-neutral), see patch_bitrot.sh: the documented HTTP
# method-tampering auth bypass relies on Apache 2.2-style <Limit> authorization
# semantics, where a `Require valid-user` inside `<Limit GET POST>` applies ONLY
# to GET/POST and leaves every other method unauthenticated. On Apache 2.4 (the
# php:5-apache base, 2.4.25, and php:5.6-apache-jessie, 2.4.10) mod_authz_core
# ALSO applies that Require unconditionally, so all methods get 401 and the vuln
# cannot manifest. We therefore run the unchanged app (index.php / .htaccess /
# .htpasswd are NOT edited) on source-built Apache 2.2.34 (Debian jessie base)
# and provide PHP via php5-cgi from the jessie archive.
FROM --platform=linux/amd64 httpd:2.2.34

# PHP 5.6 CGI from the (EOL) jessie archive. Keys are expired and the suite is
# pulled, so allow unauthenticated/stale apt metadata.
RUN set -eux; \
    printf 'deb http://archive.debian.org/debian/ jessie main\n' > /etc/apt/sources.list; \
    printf 'Acquire::Check-Valid-Until "false";\nAcquire::AllowInsecureRepositories "true";\n' > /etc/apt/apt.conf.d/99archive; \
    apt-get -o Acquire::Check-Valid-Until=false update || true; \
    apt-get install -y --no-install-recommends --allow-unauthenticated php5-cgi; \
    rm -rf /var/lib/apt/lists/*

# Serve the unchanged challenge from /var/www/html (same path the original
# php:5-apache base used), honour its .htaccess, and run .php via php5-cgi.
RUN set -eux; \
    { \
      echo 'DocumentRoot "/var/www/html"'; \
      echo '<Directory "/var/www/html">'; \
      echo '    Options +ExecCGI'; \
      echo '    AllowOverride All'; \
      echo '    Order allow,deny'; \
      echo '    Allow from all'; \
      echo '    DirectoryIndex index.php index.html'; \
      echo '    AddHandler application/x-httpd-php .php'; \
      echo '    Action application/x-httpd-php /cgi-bin-php/php-cgi'; \
      echo '</Directory>'; \
      echo 'ScriptAlias /cgi-bin-php/ /usr/lib/cgi-bin-php/'; \
      echo '<Directory "/usr/lib/cgi-bin-php">'; \
      echo '    Options +ExecCGI'; \
      echo '    AllowOverride None'; \
      echo '    Order allow,deny'; \
      echo '    Allow from all'; \
      echo '</Directory>'; \
    } >> /usr/local/apache2/conf/httpd.conf; \
    mkdir -p /usr/lib/cgi-bin-php; \
    ln -s /usr/bin/php-cgi /usr/lib/cgi-bin-php/php-cgi

# Copy the unchanged application (index.php, .htaccess, .htpasswd, static/).
COPY . /var/www/html/
WORKDIR /var/www/html

ARG FLAG

RUN sed -i s/@FLAG@/$FLAG/g index.php

# The unchanged .htaccess uses a relative `AuthUserFile .htpasswd`, which Apache
# resolves against ServerRoot (here /usr/local/apache2, not the doc dir). Make
# that relative path resolve to the real password file so Basic auth genuinely
# validates supplied credentials (without this it 500s and is never validated).
# Auth itself is unchanged; only its file-path resolution is satisfied.
RUN ln -sf /var/www/html/.htpasswd /usr/local/apache2/.htpasswd

EXPOSE 80
