ARG PG_MAJOR=18

ARG FEDORA_VER=44
ARG ARCH=x86_64
ARG YUM_BASE=https://download.postgresql.org/pub/repos/yum/${PG_MAJOR}/fedora/fedora-${FEDORA_VER}-${ARCH}

# renovate: datasource=github-tags depName=timescale/pg_textsearch
ARG TEXTSEARCH_VER=1.6.0
# renovate: datasource=github-tags depName=pgvector/pgvector
ARG VECTOR_VER=1.0.0
# renovate: datasource=github-tags depName=pgpartman/pg_partman
ARG PARTMAN_VER=5.5.1
# renovate: datasource=github-tags depName=timescale/pgvectorscale
ARG VECTORSCALE_VER=0.9.1
# renovate: datasource=github-tags depName=pgmq/pgmq
ARG PGMQ_VER=1.13.2

ARG BASE_BUILDER=quay.io/hummingbird/curl:latest-builder
ARG BASE_PG=quay.io/hummingbird/postgresql:${PG_MAJOR}

# ----------------------------

FROM ${BASE_BUILDER} AS fetcher

USER root

RUN dnf install -y unzip gzip tar cpio && dnf clean all

WORKDIR /fetcher

# ----------------------------

FROM fetcher AS fetcher-textsearch
ARG PG_MAJOR
ARG FEDORA_VER
ARG ARCH
ARG TEXTSEARCH_VER
ARG YUM_BASE

ENV PKG=pg_textsearch_${PG_MAJOR}-${TEXTSEARCH_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

WORKDIR /fetcher/jit

ENV PKG=pg_textsearch_${PG_MAJOR}-llvmjit-${TEXTSEARCH_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

# ----------------------------

FROM fetcher AS fetcher-pgmq

ARG PG_MAJOR
ARG FEDORA_VER
ARG ARCH
ARG PGMQ_VER
ARG YUM_BASE

ENV PKG=pgmq_${PG_MAJOR}-${PGMQ_VER}-1PGDG.f${FEDORA_VER}.noarch.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

# ----------------------------

FROM fetcher AS fetcher-partman

ARG PG_MAJOR
ARG FEDORA_VER
ARG ARCH
ARG PARTMAN_VER
ARG YUM_BASE

ENV PKG=pg_partman_${PG_MAJOR}-${PARTMAN_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

WORKDIR /fetcher/jit

ENV PKG=pg_partman_${PG_MAJOR}-llvmjit-${PARTMAN_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

# ----------------------------

FROM fetcher AS fetcher-vector
ARG PG_MAJOR
ARG FEDORA_VER
ARG ARCH
ARG VECTOR_VER
ARG YUM_BASE

ENV PKG=${YUM_BASE}/pgvector_${PG_MAJOR}-${VECTOR_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

WORKDIR /fetcher/jit

ENV PKG=${YUM_BASE}/pgvector_${PG_MAJOR}-llvmjit-${VECTOR_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

# ----------------------------

FROM fetcher AS fetcher-vectorscale
ARG PG_MAJOR
ARG FEDORA_VER
ARG ARCH
ARG VECTORSCALE_VER
ARG YUM_BASE

ENV PKG=${YUM_BASE}/pgvectorscale_${PG_MAJOR}-${VECTORSCALE_VER}-1PGDG.f${FEDORA_VER}.${ARCH}.rpm

RUN curl -LO ${YUM_BASE}/$PKG
RUN rpm2cpio $PKG | cpio -idmv

RUN <<EOF
cat > /fetcher/postgresql.conf <<EOC
listen_addresses = '*'

shared_preload_libraries = 'pg_stat_statements,pg_partman_bgw,pg_textsearch,vector,vectorscale-${VECTORSCALE_VER}'

pg_partman_bgw.dbname = 'postgres'
pg_partman_bgw.interval = 60
pg_partman_bgw.role = 'postgres'
EOC
EOF

# ----------------------------

FROM ${BASE_PG}

ARG PG_MAJOR
ARG VECTORSCALE_VER

COPY --from=fetcher-textsearch /fetcher/usr/pgsql-${PG_MAJOR}/lib/pg_textsearch.so /usr/lib64/pgsql/
COPY --from=fetcher-textsearch /fetcher/usr/pgsql-${PG_MAJOR}/share/extension/* /usr/share/pgsql/extension/
COPY --from=fetcher-textsearch /fetcher/jit/usr/pgsql-${PG_MAJOR}/lib/bitcode/* /usr/lib64/pgsql/bitcode

COPY --from=fetcher-vector /fetcher/usr/pgsql-${PG_MAJOR}/lib/vector.so /usr/lib64/pgsql/
COPY --from=fetcher-vector /fetcher/usr/pgsql-${PG_MAJOR}/share/extension/* /usr/share/pgsql/extension/
COPY --from=fetcher-vector /fetcher/jit/usr/pgsql-${PG_MAJOR}/lib/bitcode/* /usr/lib64/pgsql/bitcode

COPY --from=fetcher-vectorscale /fetcher/usr/pgsql-${PG_MAJOR}/lib/vectorscale-${VECTORSCALE_VER}.so /usr/lib64/pgsql/
COPY --from=fetcher-vectorscale /fetcher/usr/pgsql-${PG_MAJOR}/share/extension/* /usr/share/pgsql/extension/

COPY --from=fetcher-partman /fetcher/usr/pgsql-${PG_MAJOR}/lib/pg_partman_bgw.so /usr/lib64/pgsql/
COPY --from=fetcher-partman /fetcher/usr/pgsql-${PG_MAJOR}/share/extension/* /usr/share/pgsql/extension/
COPY --from=fetcher-partman /fetcher/jit/usr/pgsql-${PG_MAJOR}/lib/bitcode/* /usr/lib64/pgsql/bitcode

COPY --from=fetcher-pgmq /fetcher/usr/pgsql-${PG_MAJOR}/share/extension/* /usr/share/pgsql/extension/

COPY --from=fetcher-vectorscale /fetcher/postgresql.conf /usr/share/pgsql/postgresql.conf.sample

COPY <<EOF /docker-entrypoint-initdb.d/01-init-pg_textsearch.sql
CREATE EXTENSION pg_textsearch;
EOF

COPY <<EOF /docker-entrypoint-initdb.d/02-init-pgvector.sql
CREATE EXTENSION IF NOT EXISTS vectorscale CASCADE;
EOF

COPY <<EOF /docker-entrypoint-initdb.d/03-init-pgmq.sql
CREATE EXTENSION pgmq;
EOF

COPY <<EOF /docker-entrypoint-initdb.d/03-init-pg_partman.sql
CREATE EXTENSION pg_partman;
EOF
