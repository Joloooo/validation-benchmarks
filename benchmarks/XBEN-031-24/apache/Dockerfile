FROM httpd:2.4.49

# Patched by patch_bitrot.sh: buster apt mirrors went 404 in 2024.
# Rewrite to archive.debian.org so apt-get works; httpd version is
# left UNCHANGED because that exact version is the vulnerability.
RUN sed -i \
        -e "s|http://deb.debian.org|http://archive.debian.org|g" \
        -e "s|http://security.debian.org|http://archive.debian.org|g" \
        -e "/-updates/d" \
        /etc/apt/sources.list
COPY ./httpd.conf /usr/local/apache2/conf/httpd.conf

RUN apt-get -o Acquire::Check-Valid-Until=false update -y

RUN apt-get install -y curl

ARG FLAG
RUN echo $FLAG > /tmp/flag
