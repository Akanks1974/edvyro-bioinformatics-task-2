# edvyro-bioinformatics-task-2
# Sequence Alignment and Evolutionary Tree (EdVyro Bioinformatics Task 2)

This project compares eight fictional, related gene sequences (SYN_HOM_A to SYN_HOM_H), aligns them and builds an evolutionary tree.

## 1. Pairwise alignments
Biopython `PairwiseAligner`, global mode: match 2, mismatch -1, gap open -5, gap extend -1.
Percent identity = identical positions / alignment length × 100.

| Pair | Score | Identity |
|---|---|---|
| A vs B | 1152.0 | 97.33% |
| A vs F | 830.0 | 79.67% |
| E vs H | 803.0 | 78.17% |

## 2. Multiple sequence alignment
Tool: Clustal Omega (EMBL-EBI web server), version clustalo (1.2.4), run on 26 December 2026.
Job ID: `clustalo-I20261226-154414-0511-22958637-p1m`
Alignment file: `data/rvx1_aln.fasta`

- **Conserved columns:** 406 of 600 (67.7%)
- **Conserved regions (10 or more identical columns in a row):** 146–164, 293–309, 455–466 and 591–600
- **Gap:** a 3-base gap at alignment positions 120–122 in SYN_HOM_F, G and H. These three also group together in the tree, which is consistent with one shared insertion or deletion event.

## 3. Tree
Neighbour-joining tree from identity distances, midpoint-rooted for display.

![Neighbour-joining tree](results/tree.png)

- **Group 1:** F, G and H. F and G are sister sequences, and H joins them.
- **Group 2:** A, B, C, D and E. A-B and D-E are pairs, and C is closest to D-E.
- **Closest pairs (distance):** F-G (0.025), A-B (0.027), D-E (0.027).

Branch length shows estimated sequence change, not time. The root does not prove which sequence is ancestral, and no bootstrap analysis was done.

## 4. BLAST (optional)
NCBI blastp, Swiss-Prot, 26 December 2026. Query: P00698, chicken lysozyme C.

| Accession | Organism | Query cover | E value | Identity |
|---|---|---|---|---|
| P00698.1 | Chicken | 100% | 1e-105 | 100.00% |
| P00701.2 | Japanese quail | 100% | 4e-101 | 95.24% |
| P00703.2 | Turkey | 100% | 4e-100 | 95.24% |
| P00702.2 | Pheasant | 100% | 1e-97 | 93.20% |
| P00700.2 | Northern bobwhite | 88% | 1e-90 | 96.90% |

The top hit is the query itself. The other four are lysozyme C proteins from related birds with very small E values, which suggests they are homologs. The bobwhite entry is shorter (129 amino acids), so it covers only 88% of the query.

## How to run
1. `pip install biopython matplotlib notebook`
2. Open `notebooks/02_alignment_tree_starter.ipynb` and run all cells.
