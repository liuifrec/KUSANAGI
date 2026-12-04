# Integration architecture and evidence contract

This document is a design proposal. No KUSANAGI implementation or analysis is claimed.

## Initial data arrangement

| Object | Directly measured together | Planned role |
| --- | --- | --- |
| Public RNA + V(D)J | RNA and receptors linked within source samples | Measured TRB RFUs and receptor-associated RNA programs |
| Public multiome bridge | RNA and ATAC in paired cells/nuclei | Cross-modal state mapping |
| Longitudinal query | ATAC and mitochondrial genotypes | Observed chromatin changes and mitochondrial-group associations |
| Future genome/circRNA data | Only the modalities actually linked by the assay | Extension at supported cell/sample/donor resolution |

## Independent analysis responsibilities

- scGeo measures observed geometry and longitudinal change in suitable quantitative coordinates.
- scRFU attaches reference-defined assignments to measured eligible TRB sequences.
- COMET supplies model-derived regulatory/progression information from its documented measured RNA/ATAC inputs.
- circyto supplies circRNA evidence and compatible RNA/genome links where the assay supports them.
- A mapping layer relates biological states across sources; it does not manufacture missing molecular measurements.

## Identity and missingness

Use a source-qualified cell key such as `dataset_id::sample_id::cell_barcode`, retaining its original fields. Identical barcode strings in different libraries are not cell matches. Preserve donor, visit, fraction, genome build, feature identifiers, model/reference version and processing provenance.

Keep at least these states distinct: not measured, processing failure, measured zero, insufficient coverage, noneligible receptor, below-threshold assignment, ambiguous assignment and supported observation.

## Interpretation

A supported statement could be: an mtDNA-defined group occupies a chromatin state corresponding to a public RNA program enriched among measured RFU-assigned cells. This does not establish that the query cells carry that RFU or share an antigen specificity.

Keep native ATAC geometry available alongside mapped coordinates. Preserve donor pairing and actual sampling intervals. Compare effects within compatible coordinate systems; do not take vector cosines between unrelated gene, peak and latent spaces.

Future validation should examine held-out paired-modality state transfer, donor dependence, incomplete reference coverage, depth sensitivity, clonotype influence and representation sensitivity. Validation plans become executable work only after the project activation condition is met.
