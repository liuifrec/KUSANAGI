# KUSANAGI

<p align="center">
  <img src="docs/assets/kusanagi-logo.png" alt="KUSANAGI logo with an eight-headed dragon surrounding a cell and Susanoo holding a sword" width="480">
</p>

**Knowledge-guided Unified Single-cell Analysis of Networks, Accessibility, Genomes and Immunity**

*Connecting cellular lineage, regulatory programs and cell state.*

KUSANAGI is a planned research framework for connecting genomic variation, cellular lineage, chromatin accessibility, transcriptional programs, noncoding RNA and immune-repertoire information across compatible datasets.

## Status: planned / deferred

KUSANAGI is a **2027 New Year development goal** established on **4 December 2026** by **Yu-Chen Liu (James; 劉祐誠)**.

**Substantive development begins after all manuscripts in the current writing portfolio are published.** January 2027 is a goal horizon, not an automatic kickoff. Submission or acceptance alone does not satisfy the publication milestone. The project owner may explicitly revise this decision.

The current repository contains planning documents. It does not yet provide an installable KUSANAGI package, completed analyses or scientific results.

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
- [2027 development roadmap](docs/ROADMAP.md)
- [Integration architecture and evidence contract](docs/ARCHITECTURE.md)
- [Candidate public datasets and sources](docs/SOURCES.md)
- [Project decisions](docs/DECISIONS.md)
- [Instructions for future development](AGENTS.md)

No analysis data, credentials or private participant information are included in this planning repository.
