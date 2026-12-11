# denndi1a-analysis
# DENND1A V1 vs V2: protein comparison

A beginner bioinformatics project comparing two versions (isoforms) of the human DENND1A gene.

## What I did
I downloaded the mRNA sequences of DENND1A transcript variant 1 (NM_020946) and variant 2 (NM_024820) from NCBI using Python and Biopython. I translated them into proteins and compared them.

## What I found
- V1 makes a protein of 1009 amino acids and V2 makes one of 559.
- The two proteins are identical for the first 526 amino acids.
- After that, V2 ends with its own unique 33-amino-acid tail, which is completely different from V1 at the same positions.

## Why it matters
From my reading so far, DENND1A.V2 is linked to androgen production in theca cells, which is relevant to PCOS. This project is my first step in looking at how V2 differs from V1 at the protein level. I'm still reading the literature, so I'm not drawing conclusions about function yet.

## Tools
Python, Biopython, NCBI Entrez, Kaggle Notebooks

## Files
- `dennd1a-analysis.ipynb`: the full notebook with code and results

## Next steps
- Understanding the literature
- Find out what is known about V2's unique C-terminal tail
- Explore further variants (SNPs) in DENND1A
