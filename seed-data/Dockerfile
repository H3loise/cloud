FROM python:3.9-slim

WORKDIR /app

RUN apt-get update \
 && apt-get install -y --no-install-recommends apache2-utils \
 && rm -rf /var/lib/apt/lists/*

COPY make-data.py generate-votes.sh ./

RUN python make-data.py && chmod +x generate-votes.sh

CMD ["./generate-votes.sh"]
