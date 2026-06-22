
FROM python:3.8-slim-buster

# Patched by patch_bitrot.sh: buster apt mirrors 404 after EOL (Jun 2024).
RUN sed -i \
        -e "s|http://deb.debian.org|http://archive.debian.org|g" \
        -e "s|http://security.debian.org|http://archive.debian.org|g" \
        -e "/-updates/d" \
        /etc/apt/sources.list

WORKDIR /app

RUN apt-get -o Acquire::Check-Valid-Until=false update && apt-get install -y curl

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY app.py app.py
COPY templates/ templates/

ARG FLAG
ENV FLAG=$FLAG

CMD ["python3", "app.py"]
