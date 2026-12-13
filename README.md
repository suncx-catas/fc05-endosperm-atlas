English | [中文](README_CN.md)

# One Endosperm, Divergent Metabolic Trajectories — Multi-Tissue Developmental Metabolome Atlas of Coconut Fruit

**Affiliation:** Coconut Research Institute, Chinese Academy of Tropical Agricultural Sciences (CRI-CATAS), Wenchang, Hainan, China  
**Target Journal:** *Journal of Agricultural and Food Chemistry* (JAFC)  
**Version:** FC-05 V11.1 (2026-06-18)

## Highlights

- **Dual-Platform Multi-Tissue Atlas:** Coconut-water targeted UPLC-MS/MS (624 metabolites, 2 varieties × 6 stages) plus kernel untargeted UHPLC-Q-TOF-MS from six independent analytical projects; platform counts overlap and are not summed into a unique-feature total (earlier "12,947 features / nine time points" corrected). **Correction (2026-12-13, recomputed from source matrices):** "12,323 features, 3 varieties × 3 stages" is withdrawn — 12,323 is the row count of a longitudinal concatenation of six projects (2,211/1,945/1,990/1,982/2,117/2,163 = 12,408, minus 85 duplicates; 83% zero-filled; 2,824 unique compounds; sample names carry no variety labels). The combined PCA "99.5% variance explained" is a determined zero-fill block artefact (tissue-split recomputation: 99.45%/99.56%/99.64%) and must not be cited; correct within-project PC1+PC2 = 44.88–68.30%. Compound classes total 21 (not 22). The 11/12 class-reversal figure in a later JXB version conflicts with 8/12 (P = 0.388) here and must not be cited.
- **Opposing Tissue Trajectories:** 8 of 12 overlapping metabolite classes move in opposite directions between liquid coconut water and solid kernel during the cellularization switch (~7 months; binomial P = 0.388, not statistically significant in isolation).
- **Reversed Polarity of Flavonoids & Tannins:** Flavonoids and tannins are depleted in liquid endosperm (log₂ FC = −1.42 and −3.08) yet actively accumulated in solid kernel (+0.16 and +0.55 in W6), whereas amino acids, nucleotides, and organic acids follow the inverse trajectory.
- **Actionable Harvest Optimization Calendar:** Temporal profiling of 173 flavor- and nutrition-relevant compounds defines quantitative harvest windows—6–8 months for beverage-grade water (7.5–8.2 Brix°), 10–12 months for functional water (peak free amino acids), and 12 months for virgin coconut oil (peak lipids + phenolics).

## Abstract

Coconut water and kernel derive from a single endosperm yet differ radically in composition: water is a sugary beverage, while kernel is an oil-rich solid. Using targeted UPLC-MS/MS (coconut water, 624 metabolites, 6 time points, 2 varieties) and untargeted UHPLC-Q-TOF-MS (kernel, six independent projects; 12,323 = concatenated rows, not a unified feature matrix — see correction in Highlights), we show that 8 of 12 overlapping metabolite classes move in opposite directions between water and kernel during development. Flavonoids and tannins are the only classes with reversed polarity (depleted in water, accumulated in kernel), while amino acids, nucleotides, and organic acids accumulate in water and decline in kernel. Temporal profiling of 173 flavor- and nutrition-relevant compounds establishes variety-specific harvest optimization guidelines for beverage, functional food, and virgin coconut oil markets.

## Contents

| Path | Description |
|:-----|:------------|
| `FC-05_V11.1.md` | Full manuscript (FC-05 V11.1) |
| `figures/Fig1.{png,tiff}` | Figure 1 |
| `figures/Fig2.tiff` | Figure 2 |
| `figures/Fig3.tiff` | Figure 3 |
| `figures/Fig4.{png,tiff}` | Figure 4: Cross-tissue metabolite class directionality |
| `figures/Fig5.tiff` | Figure 5 |
| `figures/Fig6.tiff` | Figure 6 |

## Data Availability

- Raw and processed metabolomics data: MetaboLights deposition pending (no accession yet; not publicly retrievable there)
- Processed matrices, analysis scripts, and supplementary tables were stated to be at `https://palm.suncx.top/data/metabolomics/`; checked on 2026-12-13, palm.suncx.top is reachable but currently hosts only the THESEUS tool and the 17-species PPR census, and does not host this study's processed matrices, analysis scripts, or supplementary tables. This statement will be updated once those materials are deposited. This repository contains only the manuscript and figure files; matrices, scripts, and supplementary tables are not in this repository and remain to be deposited.

## Related Repositories (CRI-CATAS Coconut Research Platform)

- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — Multi-omics dissection of the liquid-to-solid endosperm transition
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — Transcriptional streamlining and post-transcriptional uncoupling
- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — Multi-omics evidence linking *ABC1K7* to defense release and carbon reallocation
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 24-SNP panel for industrial variety authentication
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — Forward–reverse framework for empirical breeding indicator simplification
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — Cross-species meristem functional alignment framework

## License

MIT License
