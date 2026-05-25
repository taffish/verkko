FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG VERKKO_VERSION=2.3.2

USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      bash \
      bc \
 && rm -rf /var/lib/apt/lists/*

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "verkko=${VERKKO_VERSION}" \
 && micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}

USER root
COPY docker/taf-verkko-run /usr/local/bin/taf-verkko-run
RUN chmod +x /usr/local/bin/taf-verkko-run

RUN set -eux; \
    micromamba list -n base | grep -E "verkko[[:space:]]+${VERKKO_VERSION}[[:space:]]+" >/dev/null; \
    verkko --version 2>&1 | grep -F "${VERKKO_VERSION}" >/dev/null; \
    taf-verkko-run --version 2>&1 | grep -F "${VERKKO_VERSION}" >/dev/null; \
    verkko --help 2>&1 | grep -F -- "--hifi" >/dev/null; \
    verkko --help 2>&1 | grep -F -- "--snakeopts" >/dev/null; \
    python -c 'import snakemake, networkx, pysam, yaml'; \
    snakemake --version | grep -Fx "7.32.4" >/dev/null; \
    GraphAligner --version >/dev/null; \
    mashmap --version >/dev/null; \
    winnowmap --version 2>&1 | grep -F "2.03" >/dev/null; \
    minimap2 --version | grep -F "2.31" >/dev/null; \
    samtools --version 2>&1 | grep -F "samtools 1.23.1" >/dev/null; \
    { bwa 2>&1 || true; } | grep -F "Program: bwa" >/dev/null; \
    { seqtk 2>&1 || true; } | grep -F "Usage:   seqtk" >/dev/null; \
    { meryl --version 2>&1 || true; } | grep -E "Meryl|meryl" >/dev/null; \
    { k8 --version 2>&1 || true; } | grep -E "k8|version" >/dev/null; \
    bc --version | grep -F "bc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-verkko-dryrun; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    printf '@hifi1\nACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGT\n+\nIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII\n@hifi2\nTGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCATGCA\n+\nIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII\n' > hifi.fq; \
    taf-verkko-run -d asm --hifi hifi.fq --snakeopts --dry-run --cores 1 > dryrun.log 2>&1 || { cat dryrun.log; exit 1; }; \
    test -s asm/verkko.yml; \
    grep -F "hifi.fq" asm/verkko.yml >/dev/null; \
    grep -E "Building DAG|Job stats|rule" dryrun.log >/dev/null; \
    cd /; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=verkko
