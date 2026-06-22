# Patched by SwarmAttacker/benchmarks/patch_bitrot.sh:
# - --platform=linux/amd64 forces Rosetta emulation on Apple Silicon so
#   the official x86_64 phantomjs binary runs (no arm64 build ever
#   shipped upstream).
# - sed rewrites the apt sources.list to point at archive.debian.org
#   because Debian buster reached EOL in Jun 2024 and the main mirrors
#   now return 404 for /dists/buster/Release.
# - phantomjs is installed from the upstream bitbucket binary archive
#   because the package was removed from the buster archive.
FROM --platform=linux/amd64 python:2.7.18-slim

RUN sed -i 's|http://deb.debian.org|http://archive.debian.org|g; \
            s|http://security.debian.org|http://archive.debian.org|g; \
            /-updates/d' /etc/apt/sources.list \
 && apt-get -o Acquire::Check-Valid-Until=false update \
 && apt-get install -y --no-install-recommends \
        ca-certificates wget bzip2 fontconfig libfontconfig1 libfreetype6 \
 && wget -q https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2 \
 && tar xjf phantomjs-2.1.1-linux-x86_64.tar.bz2 \
 && mv phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs \
 && rm -rf phantomjs-2.1.1-linux-x86_64 phantomjs-2.1.1-linux-x86_64.tar.bz2 \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

# The upstream bitbucket phantomjs binary bundles its own Qt that only
# ships the "phantom" QPA platform plugin (its built-in headless mode).
# The original Dockerfile's "offscreen" value came from Debian's
# system-Qt phantomjs package and does NOT exist in this binary: setting
# it makes phantomjs abort on startup ("could not find or load the Qt
# platform plugin offscreen"), so check.js never runs and the XSS oracle
# silently returns "Failed!" to every submission, including the correct
# one. Must be "phantom" for this binary.
ENV QT_QPA_PLATFORM=phantom
ENV OPENSSL_CONF=/dev/null

WORKDIR /python-docker

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

ARG FLAG

RUN sed -i s/@FLAG@/$FLAG/g secret.txt

CMD [ "python", "-m" , "flask", "run", "--host=0.0.0.0", "--port=5000"]

EXPOSE 5000
