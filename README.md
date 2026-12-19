# IterFold-v0.8: Accurate Biomolecular Interaction Prediction for Protein Design and Virtual Cell Modeling

**Developed by IterMIX Labs**

IterFold is a biomolecular structure prediction framework developed by **IterMIX Labs**, designed to support accurate biomolecular interaction prediction, protein design, and large-scale biomolecular assembly modeling.

This repository hosts the official technical report of IterFold-v0.8.

## Technical Report

[**IterFold-v0.8 Official Technical Report**](./IterFold_v0.8_Technical_Report.pdf) · [**bioRxiv preprint**](https://doi.org/10.64898/2026.12.12.769985)

The report presents the structural prediction performance of IterFold-v0.8, its applications in de novo antibody design, experimental validation of designed VHHs, and large-scale biomolecular assembly reconstruction for virtual cell modeling.

![IterFold structure prediction benchmarks, first-round VHH binding results for four GPCRs, and reconstructions of the actin–Arp2/3 branch junction, microtubule, and clathrin cage.](./IterFold_v0.8_cover.png)

## Abstract

Protein design and the assembly of cellular machines both depend on the geometry of binding interfaces, yet predicting this geometry accurately from sequence remains challenging. Here we introduce IterFold-v0.8, a biomolecular structure predictor that achieves a top-ranked success rate of 77.4% on the FoldBench antibody–antigen benchmark (DockQ ≥ 0.23), compared with 75.6% for IsoDDE and 70.0% for OpenDDE. IterFold-v0.8 predicts 43.1% of interfaces with high accuracy (DockQ ≥ 0.80), substantially outperforming the other leading models evaluated at this threshold.

We used these more accurate interface predictions to guide the *de novo* design of single-domain antibodies (VHHs) against four challenging human G protein-coupled receptors (GPCR), achieving a first-round hit rate of 56.0% (65 of 116 designs). Binding hit rates were approximately 6 times the published Chai-2 rate for CXCR4 and 20 times that for CXCR6, which lacked an experimental structure at the time of design.

Large protein assemblies translate molecular interactions into cellular behavior by coordinating the activities of their constituent proteins in space and time. We therefore extended IterFold-v0.8 to reconstruct large protein assemblies from predicted subcomplexes. Compared with published results from Anthropic’s Claude-optimized Big mode, IterFold achieved higher global TM-scores for both the p97 double hexamer (0.982 versus 0.54) and the PA28-capped proteasome (0.995 versus 0.69). Its largest reconstruction captured the architecture of a 216-chain clathrin cage (TM-score 0.852) comprising 183,600 residues, 2.61 times the residue count of the largest system tested in the Big mode study. Starting from these reconstructed assemblies could substantially shorten molecular dynamics sampling times, making local virtual-cell simulations computationally feasible. IterFold-v0.8 thus provides a common molecular interaction foundation for protein design and virtual-cell modeling.

## About IterMIX Labs

IterMIX Labs develops AI-driven technologies for biomolecular structure prediction, protein design, and virtual cell modeling.

## Version

- Current release: IterFold-v0.8
- Release date: 30 November 2026

## Citation

If you refer to this technical report in your work, please cite our bioRxiv preprint.

> IterMIX Labs Team, Shihao Xu, and Xindong Chen. *IterFold-v0.8: Accurate Biomolecular Interaction Prediction for Protein Design and Virtual Cell Modeling*. bioRxiv, 18 December 2026. <https://doi.org/10.64898/2026.12.12.769985>

<details>
<summary>BibTeX</summary>

```bibtex
@article{itermix2026iterfold,
  author  = {{IterMIX Labs Team} and Xu, Shihao and Chen, Xindong},
  title   = {{IterFold-v0.8}: Accurate Biomolecular Interaction Prediction for Protein Design and Virtual Cell Modeling},
  journal = {bioRxiv},
  year    = {2026},
  doi     = {10.64898/2026.12.12.769985},
  url     = {https://doi.org/10.64898/2026.12.12.769985}
}
```

</details>

## Contact

For inquiries regarding IterFold, please contact IterMIX Labs at shihaoxu@itermix.com.
