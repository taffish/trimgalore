# Trim Galore

Trim Galore removes adapters and low-quality ends from sequencing reads and can generate offline quality reports.

Trim Galore is developed by the [Trim Galore project](https://www.trimgalore.com/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `trimgalore` · `2.7.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/trimgalore/2.7.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/trimgalore) and [GHCR](https://github.com/taffish/trimgalore/pkgs/container/trimgalore).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Trim Galore 2.7.0** provides `trim_galore` for adapter and quality trimming of FASTQ or unaligned BAM reads. The built-in FastQC 1.1.1 engine generates offline reports. The `--clump_only` mode reorders FASTQ records without trimming.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install trimgalore 2.7.0-r1
```

## Quick Start

Use `reads.fq.gz` and a fresh writable `qc/` location.

```sh
taf-trimgalore-v2.7.0-r1 trim_galore --fastqc -o qc reads.fq.gz
```

Inspect the trimmed reads and FastQC report under `qc/`.

## Usage

### Run a sample

Start in a writable project directory. Give each run a new output directory.

```sh
taf-trimgalore trim_galore --fastqc -o qc reads.fq.gz
taf-trimgalore --fastqc_raw --fastqc -o raw-and-trimmed reads.fq.gz
taf-trimgalore --paired --cores 4 -o paired sample_R1.fq.gz sample_R2.fq.gz
```

Single reads produce `*_trimmed.fq[.gz]`; pairs produce `*_val_1.fq[.gz]` and `*_val_2.fq[.gz]`. The accompanying text and JSON record the trimming settings and counts. `--fastqc` adds `*_fastqc.html` and `*_fastqc.zip` for the trimmed output. Open the HTML directly; it does not need the ZIP, a running container, Java or a network connection. The upstream page uses a fixed-width layout: a desktop window is recommended; scroll horizontally on narrow screens. The ZIP includes the module data and both chart formats. SVG is the default in HTML; use `--fastqc_args=--png` for raster charts. Sample names can appear in reports: check before sharing them.

The unmodified HTML contains UTF-8 text but no character-encoding declaration. Direct-file checks included Chinese filenames. If you separately serve reports over HTTP, configure `Content-Type: text/html; charset=utf-8`; otherwise a browser may guess another encoding and display non-ASCII names incorrectly. This does not alter the underlying read counts or trimming output.

`taf-trimgalore --help` shows installed-wrapper help. `taf-trimgalore -- --help` and `taf-trimgalore trim_galore --help` show upstream help. If the first argument is a filename, use the explicit `trim_galore` form; otherwise TAFFISH treats it as a command. The command-mode wrapper joins arguments as shell text. Use plain project names when possible; for **trusted** names with spaces, preserve the inner quotes:

```sh
taf-trimgalore trim_galore -o '"QC results"' '"reads with spaces.fq"'
```

### Choose the right mode

| Task | Upstream options | Result or constraint |
| --- | --- | --- |
| Trim using a library-prep preset | `--library pbat` (also emseq, accel, zymo, scbs) | Applies end clipping; does not select adapters or change the minimum length. JSON records the resolved preset. |
| RRBS with synchronized mates | `--rrbs --paired R1.fq.gz R2.fq.gz` | Separate from the clipping presets. |
| Compress after trimming | `--clumpify --cores 2 reads.fq.gz` | Groups similar reads; requires the gzip output path. |
| Reorder without trimming | `--clump_only --cores 2 reads.fq.gz` | Writes `*_clumped*` and a clumping report. FASTQ IDs, sequences and qualities are preserved, not file order, unusual plus-line text, CRLF or compressed bytes. |
| Emit unaligned BAM and QC | `--cores 2 --output-format ubam --fastqc reads.fq` | Single-end `*_trimmed.bam`; paired FASTQ inputs produce one interleaved `*_val.bam`. Not an alignment or a general BAM editor. |
| Carry per-read information | `--preserve-tags CB,UB sample.ubam`; `--paired --passthrough I1.fq.gz R1.fq.gz R2.fq.gz` | Choose tags explicitly for supported uBAM paths; passthrough is a paired FASTQ workflow. |

`--cores N` preserves record order on uBAM reads and writes. It specifies workers, not a total thread limit: with parallel input, upstream budgets roughly N+4 threads for FASTQ and 2N+4 for uBAM. Use four-line FASTQ records and matching read names for paired uBAM. The corrections to parallel base counts, unpaired rescues and paired-removal categories introduced in 2.5.0 remain in this version.

`--fastqc_raw` analyses each input before trimming. It writes `*_raw_fastqc.html` and `.zip`, with `_raw` in the internal sample name so downstream MultiQC can distinguish it from the trimmed sample. It does not enable post-trim QC or disable trimming: add `--fastqc` for both sets. With `--fastqc_raw`, `--fastqc_args=--png` configures the requested reports without implicitly enabling trimmed QC. Do not put `-o/--outdir` inside `--fastqc_args` in this mode; use Trim Galore's `-o` instead. Multiple inputs need distinct planned report names. A failure discovered later in the input can leave earlier reports: inspect the exit status and use a fresh output directory when retrying.

In 2.7.0, FastQC follows the trimming thread budget: one thread at `--cores 1`, otherwise N+4 at `--cores N`. From `--cores 4`, both mates can be analysed together. For this command-mode wrapper, add `'--fastqc_args="-t 2"'` with both layers of quotes to override the QC budget. This changes scheduling, not the expected QC statistics. FASTQ output follows the input compression format; `--dont_gzip` forces plain output. Gzipped FASTQ now defaults to `--compression 2`; compressed checksums can differ from earlier releases even when decompressed reads are unchanged. Use `--compression 1` for the previous compression level. JSON reports record the executable as `trim_galore`, independent of its installation path.

Do not reuse an output directory to preserve prior results: planned name collisions *within a run* are refused, but a successful new run can replace an earlier run's files. Use distinct input basenames when several reports go into a single directory. Malformed or misdeclared input can fail before output; check stderr before retrying. The upstream [usage guide](https://www.trimgalore.com/) covers additional modes, including poly-A/G trimming, specialty preprocessing and inline demultiplexing.

### TAFFISH help

```sh
taf-trimgalore-v2.7.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/trimgalore/2.7.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Inputs can be four-line FASTQ or unaligned BAM. For FASTQ output, single reads use `*_trimmed.fq[.gz]` and paired reads use `*_val_1.fq[.gz]` and `*_val_2.fq[.gz]`. Text and JSON reports record settings and read counts.

## Technical Details

Release: [v2.7.0-r1](https://github.com/taffish/trimgalore/tree/v2.7.0-r1) · [Package manifest](https://github.com/taffish/trimgalore/blob/d5d9dfcf4244e6f881bd5b5a3e6ad67e6244cda2/taffish.toml) · Image: `ghcr.io/taffish/trimgalore:2.7.0-r1`

<details>
<summary>Package overview</summary>

Trim adapters and low-quality ends from reads, keep paired files synchronized, or generate an offline quality report. This tool packages unmodified [Trim Galore v2.7.0](https://github.com/FelixKrueger/TrimGalore/releases/tag/v2.7.0), the Rust implementation by Felix Krueger.

| Package | Installed command | Image | Upstream identity |
| --- | --- | --- | --- |
| `trimgalore` · tool · `2.7.0-r1` | `taf-trimgalore` | `ghcr.io/taffish/trimgalore:2.7.0-r1` | `trim_galore 2.7.0` · `76c0da7` |

Run `taf update` and `taf install trimgalore 2.7.0-r1`. Use `taf-trimgalore-v2.7.0-r1` to select the exact version, or `taf-trimgalore` for the installed alias.

</details>

<details>
<summary>Backends and resources</summary>

Docker, Podman and Linux Apptainer use the same CLI and write results into the bound working directory. Native image targets: Linux amd64 and arm64. For example, prefix the report command above with `TAFFISH_CONTAINER_BACKEND=docker`, `TAFFISH_CONTAINER_BACKEND=podman` or `TAFFISH_CONTAINER_BACKEND=apptainer`. No exposed ports, display, GPU or background service are involved. The installation in the image is read-only; keep input readable, output writable and enough temporary space on the host.

**No database or model installation is needed.** Adapter presets, the FastQC 1.1.1 engine's configuration lists, report assets and fonts are embedded with the software. Adapter detection operates on the reads, not on a remote catalog. A custom FASTA (`-a file:adapters.fa`) or barcode list is project input, not a managed reference release: put a readable copy in the project directory. Use and share third-party inputs under their own terms. The app does not fetch missing files or need an administrator to initialize a cache.

</details>

<details>
<summary>Packaging and limits</summary>

The build verifies [commit 76c0da7](https://github.com/FelixKrueger/TrimGalore/commit/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce), its tree and the upstream Cargo.lock before compiling without algorithm changes. The final Debian 12 slim image contains the binary, runtime libraries, bash, gzip, unzip, source identity, lockfile and notices; the compiler and Cargo cache stay in the builder. The bundled Rust engine renders charts locally using embedded Liberation Sans. It produces Java FastQC 0.13.0-compatible output; a standalone Java FastQC, cutadapt, samtools, MultiQC and a desktop viewer are not part of the image. MultiQC is a separate downstream consumer.

The offline smoke covers version/commit, help/linkage, single and paired trimming, RRBS, gzip clumping, FASTQ reordering, the library preset, raw-versus-trimmed QC and both FASTQ and uBAM reports. It tests software behavior with tiny inputs, not production throughput or scientific validity for every library or optional combination.

Compiler and Cargo build inputs stay out of the runtime image. The native candidate images measure 96,343,523 bytes (91.88 MiB) on amd64 and 118,060,214 bytes (112.59 MiB) on arm64 by Docker inspect. The tested amd64 SIF is 36,397,056 bytes (34.71 MiB). Image figures are uncompressed engine sizes, not registry download sizes.

To test a source checkout without installing an alias, use `taf run -b docker -- trim_galore --fastqc -o qc reads.fq` from the checkout. `taf build` creates a local versioned wrapper under `target/`; the installed command shown above is the normal user entry point. The HTML is an output file, not a service: it remains readable after any of these commands exits.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-only.

TAFFISH packaging: [Apache-2.0](LICENSE). Trim Galore is GPL-3.0-only; bundled FastQC, fonts, Rust dependencies and OS packages retain their respective licenses. See `/opt/trimgalore/share/licenses`, `/opt/trimgalore/share/doc/CITATION.cff` and Debian copyright notices. Cite Felix Krueger, *Trim Galore*, [concept DOI 10.5281/zenodo.5127898](https://doi.org/10.5281/zenodo.5127898), and record version 2.7.0.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
