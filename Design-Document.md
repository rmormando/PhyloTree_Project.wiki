# Welcome to Project 3: Microbiome Phylogenetic Tree Pipeline's Design Document

This project was compiled by Rita Mormando, Olivia Larsen, Rohan Rajagopal, and Delaney Sauer as part of Dr. Wheeler's COMP 383/483 Computational Biology class.

All are part of the Bioinformatics Program at Loyola University Chicago.


***


## Overview:

This project aims to develop a bioinformatics pipeline to be used for microbiome data analysis. Here, we take in a list of microbial species names (or microbial metagenomics reads) and output a phylogenetic tree with the branch length.

Data analysis using phylogenetic trees has become an incredible tool for looking at taxonomic relationships between various species. For metagenomic data analysis, most of the outputs are a list of microbial taxa names from analyzing raw metagenomic sequences. However, for such analysis and downstream utilization, it's imperative that the phylogenetic relationship - with the branch length - is available. Though this is possible to do, it's a tedious process.

The proposed project here aims to remedy this gap through the development of a functional pipeline to streamline this process. This project was graciously provided to us by the Dong and Gao labs of Loyola University Chicago's Stritch School of Medicine, who have been making efforts to propose a project that will generate a microbiome phylogenetic tree pipeline.

This pipeline is broken down into two steps: assembly and visualization. First, it will take in either a list of microbial taxonomic species names or microbial metagenomics reads. Finally, it will output a phylogenetic tree with the branch length.


## Context:
- A description of the problem at hand, why this project is necessary and what people need to know to assess this project.

This project is important for future metagenomic data analysis. If a list of microbial taxa names is obtained from analyzing the raw metagenomic sequences, we need a way to know their phylogenetic relationship (with the branch length) for other downstream analyses.   


## Goals & Non-Goals:
Goals should:
- describe how the user will benefit from your project 
- specify how you will measure success
Non-Goals are equally important to describe which problems you won’t be fixing so everyone is on the same page.

Build a quality pipeline that prepares a phylogenetic tree from the taxonomic name or metagenomic raw reads for downstream analysis and other applications
Document the process with step-by-step instructions


## Proposed Solution:

The goal is to construct a bioinformatics pipeline that can either extract the tree from other public resources (e.g., tree of life) using the microbial taxa names, or identify marker gene sequences from the metagenomic reads and build the phylogenetic tree from the scratch.  


## Milestones:

