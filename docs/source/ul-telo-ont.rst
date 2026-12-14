.. _ul-telo-ont:

Ultra-long, telomere, and ONT assembly
======================================

Ultra-long ONT integration
--------------------------

Supply one or more ultra-long read FASTQ files with ``--ul``. Ultra-long reads
are used to improve contiguity and telomere resolution without changing the
basic HiFi assembly invocation::

  hifiasm -o sample.asm -t32 --ul ultra-long.fq.gz sample.hifi.fq.gz

For diploid T2T-style assembly, combine ultra-long reads with Hi-C::

  hifiasm -o sample.asm -t32 --dual-scaf --telo-m CCCTAA \
    --h1 hic-R1.fq.gz --h2 hic-R2.fq.gz \
    --ul ultra-long.fq.gz sample.hifi.fq.gz

Or combine ultra-long reads with parental k-mer dumps::

  hifiasm -o sample.asm -t32 --dual-scaf --telo-m CCCTAA \
    --ul ultra-long.fq.gz -1 paternal.yak -2 maternal.yak \
    sample.hifi.fq.gz

Dual-haplotype scaffolding
--------------------------

``--dual-scaf`` uses homologous regions in the alternate haplotype to scaffold
gaps in one haplotype. It is mainly useful for diploid haplotype-resolved
assemblies and should be combined with enough Hi-C, trio, HiFi, or ultra-long
data to support the homology links.

Telomere preservation
---------------------

Specify the telomeric repeat motif with ``--telo-m``. The value is the
sequence at the 5' end of a telomeric read::

  hifiasm -o sample.asm -t32 --telo-m CCCTAA sample.hifi.fq.gz

For humans, ``CCCTAA`` is commonly used. ``--telo-p``, ``--telo-d``, and
``--telo-s`` control the telomere penalty, drop threshold, and minimum score;
leave them at defaults unless tuning a custom motif or organism.

ONT simplex assembly
--------------------

ONT simplex R10 reads can be assembled with the beta ``--ont`` preset:

  hifiasm -o sample.asm --ont -t32 sample.ont.fq.gz

ONT input should be FASTQ. The ONT preset includes chimeric-read detection and
read-length/quality filters controlled by ``--chem-c``, ``--chem-f``,
``--rl-cut``, and ``--sc-cut``.
