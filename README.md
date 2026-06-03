# scRNA-seq DRG pipeline (iPSC)

Pipeline single-cell RNA-seq pour neurones sensoriels DRG :

- QC (scDblFinder + decontX)
- Intégration LIGER (iNMF)
- Optimisation clustering (silhouette + pureté DRG)
- Annotation (SingleR / ScType)
- Trajectoire (Slingshot)
- Analyse FA vs Ctrl (FXN, stress mitochondrial)

## Structure

- `docs/` → rapport complet Quarto
- `data/` → données (non versionnées)
- `R/` → fonctions
- `scripts/` → scripts modulaires

## Run

```bash
quarto render docs/scrna_seq_DRG.qmd
