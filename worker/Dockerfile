FROM node:22-slim

ARG GIT_COMMIT

WORKDIR /usr/src

# Create man folders which are required by postgres
RUN seq 1 8 | xargs -I{} mkdir -p /usr/share/man/man{}

# Install dependencies
RUN apt-get update \
      && apt-get install -y git python3 build-essential postgresql-client

# Install and build culturestake app
RUN git clone https://github.com/ana0/meta-server.git app \
      && cd app \
      && git checkout --quiet ${GIT_COMMIT}

WORKDIR /usr/src/app

# Prepare variables
# COPY .env .

# npm ci installs exactly what package-lock.json pins (what was tested),
# the same way the api image does.
RUN npm ci \
      && npm run build

# Remove unneeded dependencies
RUN apt-get purge -y --auto-remove build-essential

WORKDIR /usr/src/app

ENV WORKER true

COPY worker/run.sh .

RUN chmod +x run.sh

ENTRYPOINT ["/usr/src/app/run.sh"]
