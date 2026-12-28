# --- Global build args (common for all stages) ------------------------
ARG VECTORSCALE_REF=0.9.0
ARG APP_VERSION=0.1.0
ARG VCS_REF=unknown
ARG BUILD_DATE=unknown

# --- Stage 1: builder --------------------------------------------------------
FROM pgvector/pgvector:0.8.7-pg18-trixie AS builder

# Activate global ARG in this stage
ARG VECTORSCALE_REF
ARG APP_VERSION
ARG VCS_REF
ARG BUILD_DATE

# Install build dependencies
# Note: rustc/cargo come from rustup below — Debian Trixie's apt rustc (1.85) is
# too old for current pgvectorscale transitive deps (icu_* require >=1.86).
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    build-essential \
    postgresql-server-dev-18 \
    curl \
    jq \
    pkg-config \
    libssl-dev \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install current stable Rust toolchain via rustup
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --default-toolchain stable --profile minimal --component rustfmt
ENV PATH="/root/.cargo/bin:${PATH}"

# Update CA certificates and clone pgvectorscale
RUN update-ca-certificates && \
    git clone https://github.com/timescale/pgvectorscale.git /tmp/pgvectorscale \
    && cd /tmp/pgvectorscale \
    && git checkout "${VECTORSCALE_REF}"

WORKDIR /tmp/pgvectorscale/pgvectorscale

# Install cargo-pgrx with the same version as pgrx
RUN cargo install --locked cargo-pgrx --version \
    "$(cargo metadata --format-version 1 | jq -r '.packages[] | select(.name == "pgrx") | .version')"

# Initialize pgrx for PostgreSQL 18
RUN cargo pgrx init --pg18 pg_config

# Build and install pgvectorscale
RUN cargo pgrx install --release

# Clean builder
RUN rm -rf /tmp/pgvectorscale


# --- Stage 2: gosu -----------------------------------------------------------
# The gosu release binary in the base image is built with Go 1.24.6, which has
# known CVEs. Build the same version (commit of tag 1.19) with a patched Go.
FROM golang:1.27.5-trixie AS gosu
RUN CGO_ENABLED=0 go install -trimpath -ldflags '-d -w' \
    github.com/tianon/gosu@6456aaa0f3c854d199d0f037f068eb97515b7513


# --- Stage 3: final runtime --------------------------------------------------
FROM pgvector/pgvector:0.8.7-pg18-trixie

# Activate global ARG in the final image
ARG VECTORSCALE_REF
ARG APP_VERSION
ARG VCS_REF
ARG BUILD_DATE

# Standard OCI labels
LABEL org.opencontainers.image.title="Postgres + pgvector + pgvectorscale"
LABEL org.opencontainers.image.description="PostgreSQL 18 with pgvector and pgvectorscale extensions"
LABEL org.opencontainers.image.version="${APP_VERSION}"
LABEL org.opencontainers.image.revision="${VCS_REF}"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.source="https://github.com/imprv-ai/imprv_pgvectorscale"
LABEL org.opencontainers.image.licenses="MIT"

LABEL ai.imprv.pgvector.base="pgvector/pgvector:0.8.7-pg18-trixie"
LABEL ai.imprv.pgvectorscale.ref="${VECTORSCALE_REF}"

# Security updates released after the base image was built. Debian sources only:
# the PGDG repo would also move libpq5 to the next PostgreSQL major version.
# This must stay below ARG BUILD_DATE, whose new value makes each release rerun it.
# Existing databases use en_US.utf8, so fail if the locales upgrade drops it.
RUN set -eux; \
    apt-get update \
        -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/debian.sources \
        -o Dir::Etc::sourceparts=-; \
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends; \
    rm -rf /var/lib/apt/lists/*; \
    locale -a | grep -x 'en_US.utf8'

COPY --from=gosu /go/bin/gosu /usr/local/bin/gosu

# Copy extension artifacts from builder (only for vectorscale)
COPY --from=builder /usr/lib/postgresql/18/lib/vectorscale*.so /usr/lib/postgresql/18/lib/
COPY --from=builder /usr/share/postgresql/18/extension/vectorscale* /usr/share/postgresql/18/extension/

# Set preload libraries
ENV POSTGRESQL_CONF_PRELOAD_LIBRARIES=vectorscale

# Initialize script (run on first initdb)
COPY init_vectorscale.sql /docker-entrypoint-initdb.d/init_vectorscale.sql

# HEALTHCHECK dziedziczony z base image (pgvector/pgvector -> postgres:18)
