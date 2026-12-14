Hifiasm
=======

.. toctree::
   :hidden:

   quickstart
   pa-assembly
   trio-assembly
   hic-assembly
   ul-telo-ont
   interpreting-output
   faq
   parameter-reference

Hifiasm is a fast, haplotype-aware *de novo* assembler. It was initially designed for PacBio HiFi reads and now also supports Oxford Nanopore simplex reads, trio binning, Hi-C phasing, ultra-long-read integration, dual-haplotype scaffolding, and telomere-aware assembly.

Quick start
===========

Build hifiasm and assemble a small HiFi dataset::

  git clone https://github.com/chhylp123/hifiasm
  cd hifiasm && make
  ./hifiasm -o sample.asm -t32 sample.hifi.fq.gz

The main default-HiFi outputs are ``sample.asm.bp.p_ctg.gfa`` and
``sample.asm.bp.hap1.p_ctg.gfa`` / ``sample.asm.bp.hap2.p_ctg.gfa``.
Use :ref:`quickstart` for a complete first run and :ref:`pa-assembly` for
assembly-mode guidance.

Installation
============

Release binaries are available from the
`hifiasm releases page <https://github.com/chhylp123/hifiasm/releases>`_.
The source release can be built with a C++ compiler and zlib::

  make

hifiasm is also available from
`Bioconda <https://anaconda.org/bioconda/hifiasm>`_::

  conda install -c bioconda hifiasm

Assembly concepts
=================

Hifiasm can produce several representations of a genome:

* **Primary/alternate:** a non-redundant primary assembly plus a set of alternate
  contigs representing haplotig sequence.
* **Partially phased:** HiFi-only haplotype sets that may contain switch errors.
* **Fully phased:** contig sets partitioned by parental haplotype using trio or Hi-C data.
* **Lossless unitig graphs:** raw and processed graphs that retain more biological
  variation than primary contigs.

Trio-binning and Hi-C assemblies are fully phased where data permit; HiFi-only
assemblies are not fully parental-haplotype resolved.

Publications
============

Hifiasm
  Haoyu Cheng, Gregory T. Concepcion, Xiaowen Feng, Haowen Zhang & Heng Li.
  `Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm <https://doi.org/10.1038/s41592-020-01056-5>`_. Nature Methods. (2021).

Install
=======
The easiest way to get started is to download a `release <https://github.com/chhylp123/hifiasm/releases>`_. Please report any issues on `github issues <https://github.com/chhylp123/hifiasm/issues>`_ page.

In addition, the latest unreleased version can be found from github:

::

  git clone https://github.com/chhylp123/hifiasm
  cd hifiasm && make

Another way is to install hifiasm via `bioconda <https://anaconda.org/bioconda/hifiasm>`_:

::

  conda install -c bioconda hifiasm

Assembly Concepts 
=================
There are different types of assemblies which are commonly used in practice (see 
`details <https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies>`_). 
Hifiasm produces primary/alternate assemblies or partially phased assemblies 
only with HiFi reads. Given Hi-C data or trio-binning data, hifiasm produces 
contiguous fully-phased assemblies, i.e. haplotype-resolved assemblies.

Learn
=====

* :ref:`First run and choosing an assembly mode <quickstart>`
* :ref:`HiFi-only Assembly <pa-assembly>`
* :ref:`Trio-binning Assembly <trio-assembly>`
* :ref:`Hi-C Integrated Assembly <hic-assembly>`
* :ref:`Ultra-long, telomere, and ONT assembly <ul-telo-ont>`
* :ref:`Hifiasm Output <interpreting-output>`
* :ref:`Hifiasm FAQ <faq>`
* :ref:`Hifiasm Parameters <parameter-reference>`
