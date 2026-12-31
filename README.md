# Multi-omics subtype discovery in TCGA breast cancer

Does clustering tumours on gene expression and miRNA together give subtypes that are more stable and more clinically meaningful than clustering on either data type alone?

Short answer from this analysis: not clearly. Integration did not improve stability, agreement with PAM50 subtypes or survival separation over expression alone. All decisions about the analysis were fixed before looking at results, and negative results are reported.

## Data

TCGA breast cancer (BRCA), legacy release, downloaded from UCSC Xena: RNA-seq gene expression (20,530 genes), miRNA expression (2,238 miRNAs), clinical data and overall survival.

- 747 primary tumours have both expression and miRNA data.
- 506 of them have a PAM50 subtype label (`PAM50Call_RNAseq`).
- 746 have follow-up time, with 105 deaths.

Data are from the TCGA Research Network, accessed through UCSC Xena. They are downloaded by the notebook and are not stored in this repository.

## Analysis choices (fixed before clustering)

- Expression: top 2,000 most variable genes, z-scored.
- miRNA: 65% of values are missing. Keep miRNAs missing in at most 10% of samples (447 remain), fill the rest with the median, z-score.
- Clustering: k-means. Stability is the mean adjusted Rand index (ARI) between a full clustering and clusterings of 30 random 80% subsamples.
- Chosen k: the k from 3 to 6 with the highest stability. k = 2 is excluded because it only separates luminal from basal-like tumours.
- Integration: each block is divided by the square root of its number of features, then the blocks are concatenated.
- PAM50 labels and survival are used only after clustering, to validate, never to choose settings.

## Results

### Stability and chosen k

| k | Expression | miRNA | Integrated |
|---|---|---|---|
| 3 | 0.920 | 0.936 | 0.894 |
| 4 | 0.832 | 0.868 | 0.878 |
| 5 | 0.929 | 0.803 | 0.760 |
| 6 | 0.750 | 0.646 | 0.735 |

Chosen k: expression 5, miRNA 3, integrated 3. Silhouette scores are low (about 0.04 to 0.08), so the clusters are reproducible but overlapping.

![Stability by k](results/stability_by_k.png)

### Agreement between data types

ARI between the expression and miRNA clusterings is 0.132. The integrated clustering agrees more with expression (ARI 0.424) than with miRNA (0.217).

### Agreement with PAM50 and survival

| Clustering | k | ARI vs PAM50 | NMI vs PAM50 | Log-rank p |
|---|---|---|---|---|
| Expression | 5 | 0.321 | 0.490 | 0.051 |
| miRNA | 3 | 0.191 | 0.213 | 0.232 |
| Integrated | 3 | 0.310 | 0.419 | 0.201 |

Matched-k comparison (added after seeing the first results, so exploratory):

| k | Clustering | ARI vs PAM50 | NMI vs PAM50 | Log-rank p |
|---|---|---|---|---|
| 3 | Expression | 0.313 | 0.439 | 0.096 |
| 3 | miRNA | 0.191 | 0.213 | 0.232 |
| 3 | Integrated | 0.310 | 0.419 | 0.201 |
| 5 | Expression | 0.321 | 0.490 | 0.051 |
| 5 | miRNA | 0.202 | 0.289 | 0.753 |
| 5 | Integrated | 0.292 | 0.383 | 0.426 |

![Survival by clustering](results/survival_by_clustering.png)

### What defines the integrated clusters

| Cluster | n | Higher than the rest | Lower than the rest | PAM50 makeup (labelled samples) |
|---|---|---|---|---|
| 0 | 285 | ESR1, FOXA1, GATA3, SLC39A6 | SOX10, BCL11A | 110 LumA, 97 LumB, 23 Her2 |
| 1 | 308 | TNXB, MFAP4, ADAM33, PLAC9 | MYBL2, PRR11 | 140 LumA, 15 LumB, 11 Normal |
| 2 | 154 | FOXC1, HORMAD1, ROPN1 | ESR1, GATA3, FOXA1 | 82 Basal, 15 Her2, 5 Normal |

Cluster 2 contains 82 of the 83 labelled basal-like tumours. The gene lists are descriptive rankings of mean differences, not statistical tests.

## What I found

- All clusterings were reproducible (stability 0.65 to 0.94 for k = 3 to 6) but not sharply separated.
- Expression and miRNA give different clusterings (ARI 0.132).
- Integration did not consistently improve stability. At matched k it tied expression for agreement with PAM50 at k = 3 and was lower at k = 5. miRNA alone agreed least with PAM50.
- The integrated k = 3 clustering recovered a basal-like cluster, a luminal cluster and a low-proliferation, stroma-rich cluster.
- No clustering separated overall survival at the 5% level (p from 0.051 to 0.753).

## Limitations

- One cohort, and the legacy TCGA release (older genome build), so results will not exactly match analyses of the newer GDC data.
- PAM50 is computed from gene expression, which favours expression-based clusterings in that comparison.
- miRNA data were heavily filtered and median-imputed, which may have weakened their signal.
- Integration is the simplest option (weighted concatenation and k-means). Dedicated methods were not tried.
- Bulk expression mixes tumour and stromal cells, so one cluster may reflect tissue composition more than tumour biology.
- Only 105 deaths, so the survival comparison has low power. Survival is not adjusted for age, stage or treatment, and three clusterings were tested without multiple-testing correction.
- The matched-k comparison was added after seeing the first results.
- miRNA features were not interpreted (they are listed by miRBase accession).

## How to run

Open `notebooks/01_multiomics_clustering.ipynb` in Google Colab and run all cells (about 10 minutes). The notebook downloads the data itself.

## Structure

- `notebooks/` the analysis notebook
- `results/` saved figures