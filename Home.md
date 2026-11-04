[![[Snakemake](https://snakemake.github.io/)](https://img.shields.io/badge/snakemake-≥7.24.0-brightgreen.svg)](https://snakemake.github.io)
![[release](https://img.shields.io/github/v/release/sebastian-gregoricchio/STARna)](https://img.shields.io/github/v/release/sebastian-gregoricchio/STARna)
[![[license](https://sebastian-gregoricchio.github.io/STARna/LICENSE.md/LICENSE)](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://sebastian-gregoricchio.github.io/STARna/LICENSE.md/LICENSE)
[![[forks](https://github.com/sebastian-gregoricchio/STARna/fork)](https://img.shields.io/github/forks/sebastian-gregoricchio/STARna?style=social)](https://github.com/sebastian-gregoricchio/STARna/fork)
<!-- ![update](https://badges.pufler.dev/updated/sebastian-gregoricchio/STARna)
![visits](https://badges.pufler.dev/visits/sebastian-gregoricchio/STARna)
![downloads](https://img.shields.io/github/downloads/sebastian-gregoricchio/STARna/total.svg)--->

Welcome to the Wiki documentation of the `STARna` pipeline! [[<img src="https://raw.githubusercontent.com/sebastian-gregoricchio/STARna/main/resources/STARna_logo.svg" align="right" height = 300/>](https://sebastian-gregoricchio.github.io/STARna)](https://sebastian-gregoricchio.github.io/STARna)

`STARna` is a Snakemake pipeline for the mapping and the read counting of RNA-seq data by means of [[STAR](https://github.com/alexdobin/STAR)](https://github.com/alexdobin/STAR). It takes raw fastq files (both paired- and single-end), trims them, maps them on a reference genome and returns ready-to-use count matrices, together with the quality controls of the whole process. The gene index of the reference genome is built by the pipeline itself whenever it is not available yet.

1. [[Introduction](https://github.com/sebastian-gregoricchio/STARna/wiki/01.-Introduction)](https://github.com/sebastian-gregoricchio/STARna/wiki/01.-Introduction)
2. [[Installation and dependencies](https://github.com/sebastian-gregoricchio/STARna/wiki/02.-Installation-and-dependencies)](https://github.com/sebastian-gregoricchio/STARna/wiki/02.-Installation-and-dependencies)
3. [[Running the pipeline](https://github.com/sebastian-gregoricchio/STARna/wiki/03.-Running-the-pipeline)](https://github.com/sebastian-gregoricchio/STARna/wiki/03.-Running-the-pipeline)

<br>


*Fun fact: the name is simply the aligner (STAR) with the molecule it is used for (RNA) glued at its end.*