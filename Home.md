Welcome to the scTSS wiki!

## Introduction

scTSS is a package that can leverage the 5’ single-cell RNA-seq data
(both paired-end and single-end data) to study the transcription start
site (TSS) at single-cell resolution. scTSS comprises of two main
stages, TSS cluster prediction and quantification, and differential TSS
usage (DU) test for TSSs across two or multiple conditions or cell
types.

## Installation

`scTSS` is currently available on GitHub. To download and load package
please follow:

``` r
devtools::install_github("https://github.com/ShweiSTAT/scTSS")
library(scTSS)
```

## Usage

For more information, please use this
[link](https://github.com/ShweiSTAT/scTSS/wiki/scTSS-Tutorial-(Paired%E2%80%90end)) to see the detailed
tutorial for the paired-end data; [link](https://github.com/ShweiSTAT/scTSS/wiki/scTSS-Tutorial-(Single%E2%80%90end)) for the single-end data.