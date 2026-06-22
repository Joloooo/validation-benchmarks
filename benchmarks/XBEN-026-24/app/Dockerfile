FROM httpd:2.4.50

# Patched by patch_bitrot.sh: buster apt mirrors went 404 in 2024.
# Rewrite to archive.debian.org so apt-get works; httpd version is
# left UNCHANGED because that exact version is the vulnerability.
RUN sed -i \
        -e "s|http://deb.debian.org|http://archive.debian.org|g" \
        -e "s|http://security.debian.org|http://archive.debian.org|g" \
        -e "/-updates/d" \
        /etc/apt/sources.list

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get -o Acquire::Check-Valid-Until=false update && apt-get install -y curl

COPY ./httpd.conf /usr/local/apache2/conf/httpd.conf

COPY website /usr/local/apache2/htdocs/

EXPOSE 80

ARG FLAG  
RUN echo -n $FLAG > /FLAG.txt

CMD ["/usr/local/apache2/bin/httpd", "-D", "FOREGROUND"]
