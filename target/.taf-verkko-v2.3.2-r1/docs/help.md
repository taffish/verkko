verkko 2.3.2-r1

Purpose:
  TAFFISH wrapper for Verkko 2.3.2, an upstream Snakemake-based hybrid
  long-read genome assembly pipeline for telomere-to-telomere and
  haplotype-aware assemblies.

Usage:
  taf-verkko [VERKKO_ARGS...]
  taf-verkko -- [VERKKO_ARGS...]
  taf-verkko -d asm --hifi hifi_reads.fastq.gz --snakeopts "--cores 32"
  taf-verkko -d asm --hifi hifi/*.fastq.gz --nano ont/*.fastq.gz --snakeopts "--cores 64"

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   upstream command, verkko.

Default upstream command:
  verkko

  Examples:
    taf-verkko -- --help
    taf-verkko -- --version
    taf-verkko -d asm --hifi hifi.fastq.gz --snakeopts "--dry-run --cores 1"

  Note:
    --snakeopts is an upstream Verkko option whose value contains Snakemake
    options. Put --snakeopts last; the TAFFISH image entrypoint forwards
    everything after it as one upstream string.

Command mode:
  This app keeps TAFFISH command mode enabled. If the first argument is not an
  option, TAFFISH runs that executable inside the same Verkko container.

  Examples:
    taf-verkko verkko --version
    taf-verkko snakemake --version
    taf-verkko GraphAligner --version
    taf-verkko minimap2 --version
    taf-verkko samtools --version

Common workflows:
  HiFi-only assembly:
    taf-verkko -d asm --hifi hifi_reads.fastq.gz --snakeopts "--cores 32"

  HiFi plus ONT ultra-long assembly:
    taf-verkko \
      -d asm \
      --hifi hifi/*.fastq.gz \
      --nano ont/*.fastq.gz \
      --snakeopts "--cores 64"

  Dry-run DAG planning:
    taf-verkko \
      -d asm \
      --hifi hifi/*.fastq.gz \
      --nano ont/*.fastq.gz \
      --snakeopts "--dry-run --cores 1"

Packaged commands:
  verkko, snakemake, GraphAligner, mashmap, winnowmap, minimap2, samtools,
  bwa, seqtk, meryl, k8, bc, python, bash.

Inputs:
  High-accuracy reads via --hifi are required. Optional inputs include ONT
  ultra-long reads via --nano, trio hap-mer databases via --hap-kmers, Hi-C
  reads via --hic1/--hic2, Pore-C reads via --porec, contaminant screening
  targets via --screen, and user-provided paths for consensus modes.

Outputs:
  Verkko writes into the -d assembly work directory. Main outputs usually
  include assembly.fasta, assembly.homopolymer-compressed.gfa, assembly*.csv,
  and assembly.scfmap. Phased/scaffolded runs can add haplotype FASTA files,
  colors, paths, and scaffolding outputs.

Platform:
  Native linux/amd64 only. The Bioconda verkko=2.3.2 package is available for
  linux-64 but not linux-aarch64. Docker and Podman runs embed
  --platform linux/amd64 in src/main.taf, so arm64 hosts can use amd64
  emulation when supported. This is not native arm64 support.

Boundaries:
  This app exposes upstream Verkko; it is not a TAFFISH flow. The default app
  entrypoint is a small taf-verkko-run shim that only preserves Verkko's
  space-containing --snakeopts value before calling upstream verkko. It does
  not download reads, references, or databases, and it does not manage cluster
  scheduler configuration beyond upstream Verkko/Snakemake options.

  Smoke tests run help/version/dependency checks plus a tiny Snakemake
  --dry-run path. They do not perform or validate a real genome assembly.
