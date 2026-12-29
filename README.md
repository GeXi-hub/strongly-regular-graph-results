# Strongly Regular Graphs: a fixed 144-vertex switching class

**Xi Ge · Zihong Tian**

A reproducible research catalogue of 77 pairwise nonisomorphic Hadamard-diagonalizable strongly regular graphs and the complete regular-graph classification of one specified Seidel switching class.

- **[Browse the interactive graph catalogue](https://gexi-hub.github.io/strongly-regular-graph-results/)**
- **[Classification theorem and proof](CLASSIFICATION.md)** (29 December 2026)
- [77 graph6 representatives](graphs77.g6), [catalogue index](catalogue.csv), [verification package](SRG144_core_verification.zip)
- [First representative, House of Graphs #58429](https://houseofgraphs.org/graphs/58429)
- [Earlier BSHM construction and evidence](https://github.com/GeXi-hub/butson-hadamard-existence-survey/blob/main/BSHM144_EXISTENCE.md)

| Parameter set | Isomorphism classes within the specified switching class |
|---|---:|
| SRG(144,66,30,30) | 435,636 |
| SRG(144,78,42,42) | 936 |
| Total | 436,572 |

The 77 representatives are an explicitly selected Hadamard-diagonalizable subset of the degree-66 class, not 77 additional classes. Their adjacency spectra and integer invariants are verified exactly. The ordinary existence of the two SRG parameter sets was already known. The exact classification is scoped to the specified switching class, and worldwide priority of individual graphs is not claimed.

## Reproduce

Download and unpack the verification archive. With Python 3, NumPy and g++ (C++17), execute `bash run.sh`. The fixed inputs, exact proof and dated replay log are included. Code is made available under MIT; original research prose and data under CC BY 4.0. For the latest author-approved archive use the fixed repository revision; no DOI is claimed for the new classification until a new archival record is made.
