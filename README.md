# KUSANAGI

<p align="center">
  <img src="docs/assets/kusanagi-logo.webp" alt="KUSANAGI emblem showing an eight-headed dragon around a stylized cell, DNA and RNA, with a sword-bearing figure" width="480">
</p>

**Knowledge-guided Unified Single-cell Analysis of Networks, Accessibility, Genomes and Immunity**

*Connecting cellular lineage, regulatory programs and cell state.*

KUSANAGI is a planned research framework for connecting genomic variation, cellular lineage, chromatin accessibility, transcriptional programs, noncoding RNA and immune-repertoire information across compatible datasets.

## Project concept

Single-cell assays capture complementary aspects of cellular biology, but no single assay routinely measures every molecular layer. KUSANAGI is designed to connect these partial views through interoperable analysis workflows rather than require every modality to be measured in every cell.

The framework will link nuclear and mitochondrial genomic variation, chromatin accessibility, coding and noncoding transcription, immune receptor repertoires and regulatory networks. Its central aim is to understand how cellular ancestry and genomic variation relate to regulatory programs, cellular identity and changes over time.

### Integration strategy

- **Direct linkage:** connect modalities measured in the same cells using validated sample and cell identifiers.
- **Reference-guided linkage:** use paired multiome datasets to bridge independently measured RNA, accessibility and repertoire datasets, retaining mapping confidence and unresolved states.
- **Longitudinal geometry:** quantify changes in state composition, displacement and distributions in native representations, with donor-aware analysis and representation sensitivity checks.
- **Regulatory interpretation:** relate observed changes to inferred regulatory networks and receptor-associated expression programs without treating inferred relationships as direct measurements.

For example, a public PBMC RNA–TCR reference could establish reproducible receptor-associated transcriptional programs, while a paired RNA–ATAC reference provides a bridge to longitudinal ATAC–mtDNA data. The resulting analysis could connect mitochondrial lineage persistence with chromatin remodeling and candidate regulatory programs. It would not infer measured receptor identities in cells lacking receptor sequencing.

Future applications will extend these principles to nuclear genomic variants, circular RNA, other noncoding RNA and hematopoietic progenitor states, using assay-appropriate evidence and validation.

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
| Reference mapping | State correspondence between public RNA/repertoire references and ATAC queries |
| Future extensions | Nuclear genomic variation, other noncoding RNA, HSPC references and separately validated BCR analyses |

Existing tools retain their identities and attribution. KUSANAGI will initially coordinate interoperable applications and evidence provenance.

## Start here

- [Project charter](docs/CHARTER.md)
- [Development roadmap](docs/ROADMAP.md)
- [Integration architecture and evidence contract](docs/ARCHITECTURE.md)
- [Candidate public datasets and sources](docs/SOURCES.md)
- [Project decisions](docs/DECISIONS.md)
- [Instructions for future development](AGENTS.md)

No analysis data, credentials or private participant information are included in this planning repository.
