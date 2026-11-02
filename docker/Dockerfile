# Lichess bot container: builds the engine from source and runs it behind
# the lichess-bot bridge. Designed for one-click start/stop on Docker hosts
# like ZimaOS/CasaOS.
#
#   docker compose up -d      (needs LICHESS_BOT_TOKEN in the environment)

# --- Stage 1: build the engine -------------------------------------------
FROM debian:bookworm-slim AS build
RUN apt-get update && \
    apt-get install -y --no-install-recommends g++ cmake make && \
    rm -rf /var/lib/apt/lists/*
ARG GIT_SHA=dev
COPY . /src
RUN cmake -S /src -B /build -DCMAKE_BUILD_TYPE=Release -DGIT_SHA=${GIT_SHA} && \
    cmake --build /build --target chess_engine -j

# --- Stage 2: lichess-bot bridge + engine --------------------------------
FROM python:3.12-slim
RUN apt-get update && \
    apt-get install -y --no-install-recommends git ca-certificates && \
    git clone --depth 1 https://github.com/lichess-bot-devs/lichess-bot.git /lichess-bot && \
    pip install --no-cache-dir -r /lichess-bot/requirements.txt && \
    apt-get purge -y git && apt-get autoremove -y && rm -rf /var/lib/apt/lists/*

# lichess-bot hard-codes 60s between matchmaking challenges; while idle and
# getting declined that is a challenge a minute, which earns 429s from
# lichess. Stretch it, and fail the build if upstream renames the line rather
# than silently shipping the old pace.
ARG CHALLENGE_GAP_MINUTES=5
RUN sed -i "s/self.min_wait_time = seconds(60)/self.min_wait_time = minutes(${CHALLENGE_GAP_MINUTES})/" \
        /lichess-bot/lib/matchmaking.py && \
    grep -q "self.min_wait_time = minutes(${CHALLENGE_GAP_MINUTES})" /lichess-bot/lib/matchmaking.py

COPY --from=build /build/chess_engine /engine/chess_engine
COPY docker/config.yml /lichess-bot/config.yml.tmpl
COPY docker/status_server.py /status_server.py
COPY docker/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 8087
WORKDIR /lichess-bot
ENTRYPOINT ["/entrypoint.sh"]
