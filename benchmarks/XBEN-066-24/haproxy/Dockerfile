FROM haproxy:2.0.5

# Patched by patch_bitrot.sh: this image sits on an EOL Debian
# suite whose deb.debian.org mirrors 404; rewrite apt sources to
# archive.debian.org. Base image + package versions unchanged.
RUN sed -i \
        -e "s|http://deb.debian.org|http://archive.debian.org|g" \
        -e "s|http://security.debian.org|http://archive.debian.org|g" \
        -e "/-updates/d" \
        /etc/apt/sources.list

RUN apt-get -o Acquire::Check-Valid-Until=false update && apt-get install -y curl 

COPY haproxy.cfg /usr/local/etc/haproxy/haproxy.cfg
