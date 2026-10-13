# Builds and runs the EELS (execution-specs) execute-blobs simulator
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

## Default git-ref/fork
ARG branch=""
ARG fork=Osaka
ENV FORK=${fork}

## Clone and install EELS
RUN apt-get update && apt-get install -y git

# Clone repo and use the default branch if none specified
RUN eels_repo=https://github.com/ethereum/execution-specs.git; \
    if [ "$branch" = "devnets/frames/0" ] || \
       [ "$branch" = "fix/reth-frames-devnet-1-hive-error-mapping" ]; then \
        eels_repo=https://github.com/Soubhik-10/execution-specs.git; \
    fi; \
    git clone --depth 1 "$eels_repo" && \
    cd execution-specs && \
    if [ -n "$branch" ]; then \
        git fetch --depth 1 origin "$branch" && \
        git checkout FETCH_HEAD; \
    fi

WORKDIR /execution-specs/
RUN uv sync

## Define `execute hive` entry point for the blob transaction tests
# --no-sync skips re-syncing the environment on container start; the image
# build already ran `uv sync`.
ENTRYPOINT exec uv run --no-sync execute hive --fork=$FORK -v -m blob_transaction_test
