# Haemoglobin Family Analysis

A beginner bioinformatics project. I compare haemoglobin protein sequences from different species.

Status: just started (December 2026).
## First BLAST results

Query: human hemoglobin subunit beta (UniProt P68871, 147 amino acids)
Database: UniProtKB/Swiss-Prot, protein BLAST (NCBI)

| Species | UniProt ID | Percent identity |
|---|---|---|
| Gorilla gorilla gorilla | P02024 | 99.32% |
| Hylobates lar | P02025 | 98.63% |
| Semnopithecus entellus | P02032 | 97.26% |
| Colobus polykomos | P19885 | 95.92% |
| Mus musculus (beta-1) | P02088 | 80.27% |
| Gallus gallus (chicken) | P02112 | 69.39% |
Note: the chicken value comes from a Biopython pairwise alignment (BLOSUM62, 102 identical positions out of 147), not from the BLAST search above.
What I learned: species that are closer to humans have more similar sequences.
