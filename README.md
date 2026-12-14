# hifiasm

Hifiasm is an ultrafast, haplotype-aware _de novo_ assembler for PacBio HiFi reads. It also supports Oxford Nanopore simplex reads, trio binning, Hi-C phasing, ultra-long-read T2T integration, and diploid haplotype scaffolding.

Hifiasm is distributed as a single C++ executable. It requires only a C++ compiler and zlib.

## Quick start

```bash
# Build from source
git clone https://github.com/chhylp123/hifiasm.git
cd hifiasm
make

# Assemble HiFi reads
./hifiasm -o sample.asm -t32 sample.hifi.fastq.gz
```

For the first run, hifiasm writes intermediate correction and overlap files using the `-o` prefix. A later run with the same prefix reuses those files and is much faster.

The main user-facing result depends on the assembly mode:

| Mode | Typical command | Main output |
|---|---|---|
| HiFi only (default) | `hifiasm -o asm -t32 reads.fq.gz` | `asm.bp.p_ctg.gfa`, `asm.bp.hap1.p_ctg.gfa`, `asm.bp.hap2.p_ctg.gfa` |
| Primary/alternate | `hifiasm -o asm --primary -t32 reads.fq.gz` | `asm.p_ctg.gfa`, `asm.a_ctg.gfa` |
| Trio binning | `hifiasm -o asm -t32 -1 pat.yak -2 mat.yak reads.fq.gz` | `asm.dip.hap1.p_ctg.gfa`, `asm.dip.hap2.p_ctg.gfa` |
| Hi-C phasing | `hifiasm -o asm -t32 --h1 R1.fq.gz --h2 R2.fq.gz reads.fq.gz` | `asm.hic.hap1.p_ctg.gfa`, `asm.hic.hap2.p_ctg.gfa` |

Convert a GFA segment line into FASTA:

```bash
awk '/^S/{print ">"$2;print $3}' asm.bp.p_ctg.gfa > asm.bp.p_ctg.fa
```

## Installation

### Prebuilt package

```bash
conda install -c bioconda hifiasm
```

### Build from source

Requirements:

- a C++ compiler supported by the Makefile
- zlib
- a modern Linux, macOS, or Unix-like environment

```bash
git clone https://github.com/chhylp123/hifiasm.git
cd hifiasm
make
./hifiasm --version
```

The executable is built at `./hifiasm`. Run `./hifiasm -h` or `man ./hifiasm.1` for the command-line reference.

## Assembly modes

### HiFi-only assembly

For a diploid genome:

```bash
hifiasm -o sample.asm -t32 sample.hifi.fq.gz
```

The default output contains primary contigs and two partially phased haplotype sets. Haplotype partitions can contain switch errors because HiFi reads alone do not identify which parental chromosome is haplotype 1.

For a primary/alternate representation:

```bash
hifiasm -o sample.asm --primary -t32 sample.hifi.fq.gz
```

For an inbred or homozygous genome, disable haplotig purging:

```bash
hifiasm -o sample.asm -l0 -t32 sample.hifi.fq.gz
```

### Trio binning

Create parental k-mer dumps with [yak](https://github.com/lh3/yak), then assemble:

```bash
yak count -k31 -b37 -t16 -o paternal.yak paternal-R1.fq.gz paternal-R2.fq.gz
yak count -k31 -b37 -t16 -o maternal.yak maternal-R1.fq.gz maternal-R2.fq.gz

hifiasm -o sample.asm -t32 \
  -1 paternal.yak -2 maternal.yak \
  sample.hifi.fq.gz
```

The pair `sample.asm.dip.hap1.p_ctg.gfa` and `sample.asm.dip.hap2.p_ctg.gfa` is preferred when maternal/paternal assignment is meaningful.

Evaluate phasing with `yak trioeval`:

```bash
yak trioeval -t16 paternal.yak maternal.yak sample.dip.hap1.p_ctg.fa
```

### Hi-C phasing

Provide paired-end Hi-C reads in matching R1 and R2 lists:

```bash
hifiasm -o sample.asm -t32 \
  --h1 hic-R1-1.fq.gz,hic-R1-2.fq.gz \
  --h2 hic-R2-1.fq.gz,hic-R2-2.fq.gz \
  sample.hifi.fq.gz
```

Hifiasm can resolve haplotypes within chromosomes and generate `*.hic.hap1.p_ctg.gfa` and `*.hic.hap2.p_ctg.gfa`, but it does not scaffold contigs into chromosome-scale scaffolds.

### Ultra-long reads and T2T assembly

Use ONT ultra-long reads with HiFi reads:

```bash
hifiasm -o sample.asm -t32 --ul ultra-long.fq.gz sample.hifi.fq.gz
```

For diploid T2T-style assembly, combine ultra-long reads with Hi-C or trio data:

```bash
# Ultra-long + Hi-C
hifiasm -o sample.asm -t32 --dual-scaf --telo-m CCCTAA \
  --h1 hic-R1.fq.gz --h2 hic-R2.fq.gz \
  --ul ultra-long.fq.gz sample.hifi.fq.gz

# Ultra-long + trio
hifiasm -o sample.asm -t32 --dual-scaf --telo-m CCCTAA \
  --ul ultra-long.fq.gz -1 paternal.yak -2 maternal.yak \
  sample.hifi.fq.gz
```

`--dual-scaf` uses homology between haplotypes to improve scaffolding. `--telo-m` preserves telomeres matching the supplied motif (for example, `CCCTAA` for human samples).

### ONT simplex reads

ONT simplex R10 assembly is available as a beta preset. Input must be FASTQ:

```bash
hifiasm -o sample.asm --ont -t32 sample.ont.fastq.gz
```

## Output files

| File | Meaning |
|---|---|
| `*.r_utg.gfa` | Raw unitig graph, retaining most haplotype information |
| `*.p_utg.gfa` | Processed unitig graph with small bubbles removed |
| `*.p_ctg.gfa` | Primary contigs |
| `*.a_ctg.gfa` | Alternate contigs |
| `*.bp.p_ctg.gfa` | Primary contigs from default HiFi-only assembly |
| `*.bp.hap1.p_ctg.gfa`, `*.bp.hap2.p_ctg.gfa` | Partially phased HiFi-only contigs |
| `*.dip.hap1.p_ctg.gfa`, `*.dip.hap2.p_ctg.gfa` | Fully phased paternal/maternal contigs |
| `*.hic.hap1.p_ctg.gfa`, `*.hic.hap2.p_ctg.gfa` | Fully phased Hi-C haplotypes |
| `*.noseq.gfa` | Sequence-free graph for visualization |
| `*.lowQ.bed` | Low-confidence contig regions |
| `*.ec.bin` | Saved error-corrected reads |
| `*.ovlp.source.bin`, `*.ovlp.reverse.bin` | Saved read overlaps |
| `*.hic*.bin` | Saved Hi-C alignments |

For complete GFA fields and cache behavior, see the [output documentation](https://hifiasm.readthedocs.io/en/latest/interpreting-output.html).

## Cached results

By default, hifiasm reuses intermediate results generated under the same `-o` prefix:

```bash
hifiasm -o sample.asm -t32 sample.hifi.fq.gz
hifiasm -o sample.asm -t32 --primary sample.hifi.fq.gz
```

Use `-i` to ignore correction and overlap caches and recompute from reads.

Do not delete Hi-C cache files casually. Hi-C mode reuses `*.hic*.bin`, while graph-changing options may require hifiasm to refresh them automatically or may require `-i` for a fully reproducible rerun.

## Choosing parameters

- `-t32` sets the thread count.
- `-l0` disables duplication purging for inbred or homozygous genomes.
- `-f0` disables the initial bloom filter for small genomes.
- `-f38` or `-f39` may reduce k-mer counting memory for genomes much larger than human.
- `-z20` trims 20 bases from each end of every read to remove old adapter sequences.
- `--hom-cov` overrides an inferred homozygous read coverage.
- `-s` controls similarity required to purge duplicate haplotigs.
- `-D` and `-N` increase repeat resolution at the cost of runtime.
- `-u` enables or disables the post-join contig step.

See the [parameter reference](https://hifiasm.readthedocs.io/en/latest/parameter-reference.html) for every option.

## Troubleshooting

- **A haplotype or primary assembly is unexpectedly larger than expected:** inspect the inferred homozygous coverage peak and consider `--hom-cov`.
- **One trio or Hi-C haplotype is much larger:** test smaller `-s` values and verify that `--hom-cov` matches the homozygous coverage peak.
- **The k-mer plot suggests contamination or insufficient coverage:** inspect input coverage and remove adapters or contaminants before increasing tuning effort.
- **Assembly is fragmented:** verify that HiFi coverage is adequate, then consider larger `-D` or `-N` values.
- **A contig looks misjoined:** try smaller `-s`, `-O`, or `--purge-max`, or disable post-joining with `-u0` (current default behavior for this option should be checked with `hifiasm -h`).
- **A Hi-C assembly needs chromosome-scale coordinates:** hifiasm produces phased contigs, not chromosome scaffolds; use a separate scaffolder such as 3D-DNA or YaHS.

## Documentation

- [HiFi-only assembly](https://hifiasm.readthedocs.io/en/latest/pa-assembly.html)
- [Trio-binning assembly](https://hifiasm.readthedocs.io/en/latest/trio-assembly.html)
- [Hi-C integrated assembly](https://hifiasm.readthedocs.io/en/latest/hic-assembly.html)
- [Interpreting output and logs](https://hifiasm.readthedocs.io/en/latest/interpreting-output.html)
- [Parameter reference](https://hifiasm.readthedocs.io/en/latest/parameter-reference.html)
- [FAQ](https://hifiasm.readthedocs.io/en/latest/faq.html)

## Publications

- H. Cheng, G. T. Concepcion, X. Feng, H. Zhang, and H. Li, “Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm,” _Nature Methods_ 18, 170-175 (2021). <https://doi.org/10.1038/s41592-020-01056-5>

## Getting help

Please report bugs and request features on [GitHub Issues](https://github.com/chhylp123/hifiasm/issues).
