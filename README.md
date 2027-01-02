# Verkko

Verkko assembles high-accuracy long reads into genome sequences and can resolve individual haplotypes.

Verkko is developed by the [Verkko project](https://github.com/marbl/verkko). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `verkko` · `2.3.2-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/verkko/2.3.2-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/verkko) and [GHCR](https://github.com/taffish/verkko/pkgs/container/verkko).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Verkko 2.3.2 runs `verkko` through the default `taf-verkko-run` launcher. This launcher joins everything after `--snakeopts` into a single argument, so that option belongs last.

- `snakemake` manages the assembly workflow. Cluster configuration is site-specific.
- Bundled mapping and k-mer tools include `GraphAligner`, `mashmap`, `winnowmap`, `minimap2` and `meryl`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install verkko 2.3.2-r1
```

## Quick Start

Place the input reads under `hifi/`. Use a fresh `asm/` path even for this dry run.

```sh
taf-verkko-v2.3.2-r1  -d asm  --hifi hifi/*.fastq.gz  --nano ont/*.fastq.gz  --snakeopts "--dry-run --cores 1"
```

Inspect the planned jobs. A dry run does not produce a finished assembly.

## Usage

Show TAFFISH wrapper help:

```sh
taf-verkko --help
```

Show upstream Verkko help or version:

```sh
taf-verkko -- --help
taf-verkko -- --version
```

Run a basic HiFi-only assembly:

```sh
taf-verkko \
  -d asm \
  --hifi hifi_reads.fastq.gz \
  --snakeopts "--cores 32"
```

Run a HiFi + ONT ultra-long assembly:

```sh
taf-verkko \
  -d asm \
  --hifi hifi/*.fastq.gz \
  --nano ont/*.fastq.gz \
  --snakeopts "--cores 64"
```

Use Snakemake dry-run planning before a large assembly:

```sh
taf-verkko \
  -d asm \
  --hifi hifi/*.fastq.gz \
  --nano ont/*.fastq.gz \
  --snakeopts "--dry-run --cores 1"
```

`--snakeopts` is an upstream Verkko option whose value is itself a Snakemake option string. In this TAFFISH wrapper, put `--snakeopts` last; the image entrypoint forwards everything after it as one quoted upstream string, so the examples above work without nested shell quoting.

Because TAFFISH command mode is enabled, helper tools in the same container can be called explicitly:

```sh
taf-verkko verkko --version
taf-verkko snakemake --version
taf-verkko GraphAligner --version
taf-verkko minimap2 --version
taf-verkko samtools --version
```

For Verkko's own options, normal option-leading arguments can be passed directly to the default `verkko` command. If a future upstream release adds a non-option subcommand, use `taf-verkko verkko SUBCOMMAND ...` rather than `taf-verkko SUBCOMMAND ...`.

### TAFFISH help

```sh
taf-verkko-v2.3.2-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/verkko/2.3.2-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Typical inputs:

- High-accuracy long reads through `--hifi`.
- Optional ONT ultra-long reads through `--nano`.
- Optional trio hap-mer databases through `--hap-kmers`.
- Optional Hi-C paired reads through `--hic1` and `--hic2`.
- Optional Pore-C reads through `--porec`.
- Optional contaminant screening targets through `--screen`.
- Optional existing assembly/path inputs for user-provided path consensus.

Typical outputs are written under the `-d` work directory. The final assembly is usually:

- `<asm>/assembly.fasta`
- `<asm>/assembly.homopolymer-compressed.gfa`
- `<asm>/assembly*.csv`
- `<asm>/assembly.scfmap`

When phasing information is provided, Verkko may also write haplotype FASTA files, color/path tables, and scaffold-related outputs. Intermediate workflow files remain in the assembly directory because Verkko is a restartable Snakemake workflow.

## Technical Details

Release: [v2.3.2-r1](https://github.com/taffish/verkko/tree/v2.3.2-r1) · [Package manifest](https://github.com/taffish/verkko/blob/e4fd59ff7b4fb0f1d65668bd662e7c3f1b73e2dc/taffish.toml) · Image: `ghcr.io/taffish/verkko:2.3.2-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Verkko](https://github.com/marbl/verkko) 2.3.2. Verkko is an upstream Snakemake-based hybrid genome assembly pipeline for telomere-to-telomere assembly from high-accuracy long reads such as PacBio HiFi, ONT duplex, HERRO-corrected reads, or hifiasm-corrected ONT reads, with optional ONT ultra-long, trio, Hi-C, or Pore-C information.

Package identity:

- App: `verkko`
- Command: `taf-verkko`
- Kind: `tool`
- TAFFISH release: `2.3.2-r1`
- Container image: `ghcr.io/taffish/verkko:2.3.2-r1`
- Upstream: `marbl/verkko` tag `v2.3.2`
- Runtime version: `verkko 2.3.2`
- Native platform: `linux/amd64`

</details>

<details>
<summary>Packaged Commands</summary>

The image installs `verkko=2.3.2` from Bioconda with its runtime dependency set, including:

- `verkko`
- `snakemake`
- `GraphAligner`
- `mashmap`
- `winnowmap`
- `minimap2`
- `samtools`
- `bwa`
- `seqtk`
- `meryl`
- `k8`
- `bc`
- Python modules used by the workflow, including `snakemake`, `networkx`, `pysam`, and `yaml`

Verkko also carries workflow scripts and bundled components inside the Bioconda package. The smoke tests check the public command surface and a minimal Snakemake dry-run configuration path; they do not attempt a full genome assembly.

</details>

<details>
<summary>Platform</summary>

This app is native `linux/amd64` only. Bioconda provides `verkko=2.3.2` for `linux-64`, but not `linux-aarch64`. The TAFFISH wrapper declares Docker/Podman `--platform linux/amd64`, so arm64 hosts such as Apple Silicon can run it through amd64 container emulation when the local backend supports that. This is not native arm64 support.

Apptainer availability on arm64 hosts depends on whether the local system can run amd64 images.

</details>

<details>
<summary>Boundaries</summary>

This app packages the upstream Verkko runtime and exposes the upstream CLI. The default app entrypoint is a small `taf-verkko-run` shim that only preserves Verkko's space-containing `--snakeopts` value before calling upstream `verkko`. It does not provide TAFFISH flow-level orchestration, scheduler integration beyond upstream Verkko/Snakemake options, automatic data download, read QC, read correction outside Verkko, or reference/database management.

Full Verkko assemblies are large, long-running, and resource-hungry. The included smoke tests intentionally use `--snakeopts "--dry-run --cores 1"` with tiny reads to validate installation, dependency visibility, option parsing, output-directory creation, and Snakemake DAG setup. They do not validate assembly quality or performance on real genomes.

For cluster execution, use upstream Verkko options such as `--grid`, `--snakeopts`, and the stage-specific `--<stage>-run` resource settings. These depend on the scheduler and site configuration.

</details>

<details>
<summary>Metadata</summary>

- Upstream repository: <https://github.com/marbl/verkko>
- Upstream release: <https://github.com/marbl/verkko/releases/tag/v2.3.2>
- Upstream license notice: public domain notice / United States Government Work
- Citation: Rautiainen et al. 2023, DOI `10.1038/s41587-023-01662-6`; Antipov et al. 2025, DOI `10.1101/gr.280383.124`

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public domain notice / United States Government Work; bundled third-party dependencies have their own licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
