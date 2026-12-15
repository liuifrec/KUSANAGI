# KUSANAGI

<p align="center">
  <img src="docs/assets/kusanagi-logo.webp" alt="KUSANAGI emblem showing an eight-headed dragon around a stylized cell, DNA and RNA, with a sword-bearing figure" width="480">
</p>

**Knowledge-guided Unified Single-cell Analysis of Networks, Accessibility, Genomes and Immunity**

*Connecting cellular lineage, regulatory programs, protein phenotypes and tissue context.*

KUSANAGI is a planned research framework for connecting genomic variation, cellular lineage, chromatin accessibility, transcriptional programs, noncoding RNA, immune repertoires, protein phenotypes and spatial context across compatible datasets.

## Project concept

Single-cell assays capture complementary aspects of cellular biology, but no single assay routinely measures every molecular layer. KUSANAGI is designed to connect these partial views through interoperable analysis workflows rather than require every modality to be measured in every cell.

The framework will link nuclear and mitochondrial genomic variation, chromatin accessibility, coding and noncoding transcription, immune receptor repertoires, gene regulatory networks and candidate cell–cell communication. Targeted protein measurements and spatial assays will add phenotypic and tissue context. Its central aim is to understand how cellular ancestry and genomic variation relate to regulatory programs, cellular identity, interactions and changes over time.

The architecture is extensible: each application selects the layers that answer its biological question and have suitable data. scGeo provides the analysis of cell-state geometry; KUSANAGI connects that evidence with assay-specific and network-specific analyses. No fixed number of modalities, universal merged embedding or complete set of measurements is required.

### Integration strategy

- **Direct linkage:** connect modalities measured in the same cells using validated sample and cell identifiers.
- **Reference-guided linkage:** use paired multiome datasets to bridge independently measured RNA, accessibility and repertoire datasets, retaining mapping confidence and unresolved states.
- **Longitudinal geometry:** quantify changes in state composition, displacement and distributions in native representations, with donor-aware analysis and representation sensitivity checks.
- **Regulatory interpretation:** relate observed changes to inferred regulatory networks and receptor-associated expression programs without treating inferred relationships as direct measurements.
- **Communication and spatial context:** connect candidate sender–receiver signals with receiver regulatory programs and measured tissue neighborhoods, retaining the distinction between signaling hypotheses and physical proximity.
- **Protein phenotypes:** analyze CyTOF in a documented protein-marker representation, then relate supported results to other assays at the cell, sample or reference-state resolution actually available.

For example, a public PBMC RNA–TCR reference could establish reproducible receptor-associated transcriptional programs, while a paired RNA–ATAC reference provides a bridge to longitudinal ATAC–mtDNA data. The resulting analysis could connect mitochondrial lineage persistence with chromatin remodeling and candidate regulatory programs. It would not infer measured receptor identities in cells lacking receptor sequencing.

Future applications will extend these principles to nuclear genomic variants, circular RNA, other noncoding RNA and hematopoietic progenitor states, using assay-appropriate evidence and validation.

### Networks at different biological scales

| Relationship | What it connects | Question it supports |
| --- | --- | --- |
| Molecular-state similarity | Cells or populations with related molecular profiles | Which states change, and how consistently? |
| Gene regulation | Transcription factors, regulatory regions and target genes | Which candidate programs accompany the change? |
| Cell–cell communication | Sender and receiver states through candidate molecular interactions | Which signals could connect the changing populations? |
| Physical neighborhoods | Cells or spots located in measured tissue regions | Where can the proposed relationships occur? |

These relationships retain separate definitions and are linked through biological context and provenance. See the [network and spatial design](docs/NETWORKS_AND_SPATIAL.md) for evidence requirements and the [CyTOF pipeline proposal](docs/CYTOF_PIPELINE.md) for the protein extension.

## Development status

KUSANAGI is currently a conceptual research framework in the planning stage. This repository contains design documents and proposed workflows, not an installable package, completed analyses or scientific results.

## Scientific objective

The first application will ask:

> Do persistent or expanding mtDNA-defined T-cell groups exhibit longitudinal chromatin changes associated with reproducible regulatory and receptor-associated transcriptional programs?

The intended development is **application integration**: each method contributes a defined evidence layer to a shared biological question.

## Planned components

| Component | Intended contribution |
| --- | --- |
| [scGeo](https://github.com/liuifrec/scgeo) | Observed state geometry, longitudinal changes and representation sensitivity |
| [scRFU](https://github.com/liuifrec/scRFU) | Reference-defined TRB RFU assignments and receptor-associated cellular programs |
| [circyto](https://github.com/liuifrec/circyto) | CircRNA analysis and multimodal links where suitable measurements exist |
| [COMET](https://github.com/azizilab/COMET) | External regulatory-model integration using compatible measured RNA and ATAC |
| Gene-network integration | Supplied gene programs, motif-associated accessibility and eligible inferred regulatory networks; method-specific evidence is retained |
| Cell–cell communication | Candidate CellPhoneDB adapter linking measured-RNA interaction hypotheses with receiver programs and optional spatial constraints |
| CyTOF | Proposed FCS-to-protein-state workflow with acquisition QC, panel-aware geometry and donor-level abundance/state analysis |
| Spatial analysis | Proposed molecular-state and physical-neighborhood integration for spatial RNA or protein assays |
| Reference mapping | State correspondence between public RNA/repertoire references and ATAC queries |
| Future extensions | Nuclear genomic variation, other noncoding RNA, HSPC references and separately validated BCR analyses |

Existing tools retain their identities and attribution. KUSANAGI will initially coordinate interoperable applications and evidence provenance.

## Start here

- [Project charter](docs/CHARTER.md)
- [Development roadmap](docs/ROADMAP.md)
- [Integration architecture and evidence contract](docs/ARCHITECTURE.md)
- [Gene networks, cell–cell communication and spatial context](docs/NETWORKS_AND_SPATIAL.md)
- [CyTOF pipeline design](docs/CYTOF_PIPELINE.md)
- [Candidate public datasets and sources](docs/SOURCES.md)
- [Project decisions](docs/DECISIONS.md)
- [Instructions for future development](AGENTS.md)

No analysis data, credentials or private participant information are included in this planning repository.

