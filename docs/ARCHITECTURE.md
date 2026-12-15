# Integration architecture and evidence contract

This document is a design proposal. No KUSANAGI implementation or analysis is claimed.

## Initial data arrangement

| Object | Directly measured together | Planned role |
| --- | --- | --- |
| Public RNA + V(D)J | RNA and receptors linked within source samples | Reference-defined RFU assignments on measured TRB sequences and receptor-associated RNA programs |
| Public multiome bridge | RNA and ATAC in paired cells/nuclei | Cross-modal state mapping |
| Longitudinal query | ATAC and mitochondrial genotypes | Observed chromatin changes and mitochondrial-group associations |
| CyTOF | Selected antibody-marker signals within each measured event | Native protein-state geometry and sample-level abundance/state changes |
| Spatial RNA or protein assay | Molecular measurements and locations at the assay's actual resolution | Tissue neighborhoods and context for molecular states and candidate communication |
| Future genome/circRNA data | Only the modalities actually linked by the assay | Extension at supported cell/sample/donor resolution |

## Independent analysis responsibilities

- scGeo measures observed geometry and longitudinal change in suitable quantitative coordinates.
- scRFU attaches reference-defined assignments to measured eligible TRB sequences.
- COMET supplies model-derived regulatory/progression information from its documented measured RNA/ATAC inputs.
- circyto supplies circRNA evidence and compatible RNA/genome links where the assay supports them.
- A mapping layer relates biological states across sources; it does not manufacture missing molecular measurements.
- A communication adapter supplies candidate sender–receiver relationships from suitable measured inputs, with CellPhoneDB as the first proposed integration.
- A protein adapter preserves CyTOF event, panel and preprocessing information before providing quantitative representations to scGeo.
- A spatial adapter preserves image/coordinate evidence and builds physical neighborhoods independently of molecular-state similarity.

These are optional application modules. The network, CyTOF and spatial additions described here are proposals, not implemented KUSANAGI capabilities. See [network and spatial design](NETWORKS_AND_SPATIAL.md) and [CyTOF pipeline design](CYTOF_PIPELINE.md).

## Four kinds of relationship

Keep molecular similarity, gene regulation, candidate cell–cell signaling and physical proximity as separate objects. Each requires its own node definitions, edge meaning, score scale and uncertainty. A shared cell-state label can connect these objects without asserting that their edges are equivalent.

For example, a changing T-cell state can be associated with a regulatory program, a candidate incoming signal and a tissue niche. An independently collected public reference supports a state-level hypothesis; a measured tissue neighborhood supports physical context in that tissue. Neither becomes an observed interaction in an unrelated ATAC specimen.

## Proposed integration contract

Each imported result should carry enough information to reconstruct the biological claim:

| Field group | Required meaning |
| --- | --- |
| Identity and context | Dataset, donor, specimen, visit/elapsed time, condition, tissue, source-qualified observation ID and cell-state annotation version |
| Observation unit | Cell, nucleus, cytometry event, spatial spot/bin, segmented cell, population or sample |
| Measurement provenance | Measured modality, feature/panel universe, preprocessing, reference/genome version and method version |
| Linkage | Same cell, matched specimen/aliquot, matched donor/visit, inferred state correspondence or independent reference |
| Result definition | Contrast, representation, source/target entities, score units, graph type and inference method where applicable |
| Support | Biological-sample count, per-state coverage, uncertainty, missingness reason and mapping confidence |
| Evidence status | Measured, directly joined, database prior, model-derived or reference-transferred; retain all applicable stages |

A matched aliquot supports a sample-level association, not a same-cell join. A pooled reference supports an external annotation, not additional donor replication. Different visits contain different sampled cells even when the donor is the same.

Cell-level matrices, sample-level summaries, regulatory edges, communication edges and spatial graphs should remain separately inspectable. The initial implementation can use simple documented tables and existing analysis objects; a new graph database or universal latent model is not a prerequisite.

## Identity and missingness

Use a source-qualified cell key such as `dataset_id::sample_id::cell_barcode`, retaining its original fields. Identical barcode strings in different libraries are not cell matches. Preserve donor, visit, fraction, genome build, feature identifiers, model/reference version and processing provenance.

Keep at least these states distinct: not measured, processing failure, measured zero, insufficient coverage, noneligible receptor, below-threshold assignment, ambiguous assignment and supported observation.

For CyTOF, retain antigen/epitope, antibody clone, isotope/channel, panel version and transformation. For spatial data, retain section/field identity, coordinate units, segmentation version and cell-versus-spot resolution. Unmeasured panel markers and unresolved spot mixtures must remain explicit.

## Interpretation

A supported statement could be: an mtDNA-defined group occupies a chromatin state corresponding to a public RNA program enriched among measured RFU-assigned cells. This does not establish that the query cells carry that RFU or share an antigen specificity.

Keep native ATAC geometry available alongside mapped coordinates. Preserve donor pairing and actual sampling intervals. Compare effects within compatible coordinate systems; do not take vector cosines between unrelated gene, peak and latent spaces.

Likewise, compare CyTOF visits using a common documented marker representation. Spatial coordinates remain a distinct physical space. A shift in molecular-state geometry does not imply movement through tissue, and independently oriented sections do not support raw coordinate-displacement comparisons.

Any inferential comparison must preserve the experimental unit: paired donors for longitudinal contrasts and appropriate nesting of sections/fields within specimens. Communication label-permutation statistics are not automatically donor-level condition tests. Joint interpretation should report abundance, within-state molecular changes, network support and neighborhood changes separately.

Track shared inputs and priors across modules. A program used to construct an embedding or mapping is not independent validation of the resulting geometry. Cross-modal support should include held-out samples or measurements when available, and preserve disagreement rather than force agreement.

Future validation should examine held-out paired-modality state transfer, donor dependence, incomplete reference coverage, depth sensitivity, clonotype influence and representation sensitivity. Validation plans become executable work only after the project activation condition is met.

