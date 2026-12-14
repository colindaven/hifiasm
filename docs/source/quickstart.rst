.. _quickstart:

Quick start
===========

Input
-----

Hifiasm accepts FASTA or FASTQ, compressed or uncompressed, as positional
arguments. FASTQ quality scores are ignored. Pass multiple files for pooled reads::

  hifiasm -o sample.asm -t32 sample-R1.fq.gz sample-R2.fq.gz

For a basic human or non-human diploid assembly, 20-60x HiFi coverage is
usually practical. Hifiasm does not require polishing reads or a separate
haplotig-purging tool for the standard pipeline.

Choosing a mode
---------------

.. list-table::
   :header-rows: 1
   :widths: 24 38 38

   * - Data
     - Command
     - Main result
   * - HiFi only
     - ``hifiasm -o asm -t32 reads.fq.gz``
     - Primary plus partially phased contigs
   * - Primary/alternate
     - ``hifiasm -o asm --primary -t32 reads.fq.gz``
     - ``asm.p_ctg.gfa`` and ``asm.a_ctg.gfa``
   * - Parental reads
     - ``hifiasm -o asm -t32 -1 pat.yak -2 mat.yak reads.fq.gz``
     - Fully phased haplotype 1/2 contigs
   * - Hi-C reads
     - ``hifiasm -o asm -t32 --h1 R1.fq.gz --h2 R2.fq.gz reads.fq.gz``
     - Fully partitioned Hi-C haplotype contigs
   * - Ultra-long ONT
     - ``hifiasm -o asm -t32 --ul ultra.fq.gz reads.fq.gz``
     - HiFi/ultra-long T2T candidate assembly

First run
---------

A typical run is::

  hifiasm -o sample.asm -t32 sample.hifi.fq.gz 2> sample.asm.log

``-o`` sets a prefix shared by assembly graphs and cache files. ``-t`` sets
threads. Redirect standard error to retain the k-mer statistics and assembly
log. hifiasm writes intermediate files automatically; rerunning with the same
prefix reuses correction and overlap results.

Use ``-i`` to recompute everything from scratch:

  hifiasm -o sample.asm -t32 -i sample.hifi.fq.gz

Convert GFA to FASTA
--------------------

For one GFA assembly graph::

  awk '/^S/{print ">"$2;print $3}' sample.asm.bp.p_ctg.gfa \
    > sample.asm.bp.p_ctg.fa

Low-complexity name or FASTA wrapping needs can be handled by downstream tools;
for hifiasm output, this standard conversion is sufficient for many validators
and assembly analysis tools.

Resource planning
-----------------

Memory and runtime scale with genome size and read coverage. Recommended starting
points:

* human-sized genomes: ``-t32 -f37``
* small genomes: ``-f0``; this disables the 16 GB bloom-filter allocation
* genomes much larger than human: ``-f38`` or ``-f39`` to reduce k-mer memory
* inbred/homozygous genomes: ``-l0`` to disable haplotig purging
* adapter-contaminated older HiFi reads: ``-z20`` to trim 20 bases from both ends

Check the log for k-mer coverage peaks and the homozygous coverage threshold
before increasing tuning effort. See :ref:`loginter`.
