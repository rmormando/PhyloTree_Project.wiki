# Welcome to Project 3: Microbiome Phylogenetic Tree Pipeline's Design Document

## Overview:
- A high-level summary that your classmates, and more importantly, your client (faculty member), should understand. It should be no more than 3 paragraphs long.

This project aims to develop a bioinformatics pipeline to be used for microbiome data analysis. Here, we take in a list of microbial species names (or microbial metagenomics reads) and output a phylogenetic tree with the branch length.

## Context:
- A description of the problem at hand, why this project is necessary and what people need to know to assess this project.

This project is important for future metagenomic data analysis. If a list of microbial taxa names is obtained from analyzing the raw metagenomic sequences, we need a way to know their phylogenetic relationship (with the branch length) for other downstream analysis.   


## Goals & Non-Goals:
Goals should:
- describe how the user will benefit from your project 
- specify how you will measure success
Non-Goals are equally important to describe which problems you won’t be fixing so everyone is on the same page.

## Proposed Solution:

The goal is to construct a bioinformatics pipeline that can either extract the tree from other public resources (e.g., tree of life) using the microbial taxa names, or identify marker gene sequences from the metagenomics reads and build the phylogenetic tree from the scratch.  

## Milestones: