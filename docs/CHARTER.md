# Project charter

## Identity and purpose

**KUSANAGI — Knowledge-guided Unified Single-cell Analysis of Networks, Accessibility, Genomes and Immunity**

Established: 4 December 2026. Owner: Yu-Chen Liu (James; 劉祐誠).

KUSANAGI will connect complementary molecular measurements to investigate relationships among genomic variation, cellular lineage and regulatory state. Its first application will focus on longitudinal T-cell chromatin changes and mtDNA-defined groups, interpreted through compatible public RNA, RNA–ATAC and RNA–TCR references.

The principal question is:

> Do persistent or expanding mtDNA-defined T-cell groups exhibit chromatin changes associated with reproducible regulatory and receptor-associated transcriptional programs?

These relationships are associations unless the available design supports stronger inference.

## Scope and responsibilities

**scGeo** will quantify observed displacement, composition and distributional changes, with biological-sample handling and representation diagnostics. Paired longitudinal uncertainty must preserve donor pairing explicitly.

**scRFU** will characterize measured TRB sequences and associated RNA states. Standard RFU assignment is TRB-specific; BCR preprocessing is experimental and does not establish a validated BCR RFU reference.

**COMET** will remain an external method with recorded input requirements, assumptions and versions. Its inferred regulatory programs will complement observed geometry. The project is an integration application, with validation directed at the reliability of the combined interpretation.

**circyto and other RNA extensions** will enter where assays support their measurements. CircRNA analyses require appropriate junction-supporting evidence. Different noncoding RNA classes may require different library preparations.

**Nuclear-genome integration** will use donor, sample or cell linkage at the resolution actually supported by the data. Bulk genomic measurements must not silently become observed single-cell genotypes.

**Gene networks and cell–cell communication** will relate changing states to candidate intracellular programs and sender–receiver relationships. CellPhoneDB is the first proposed communication adapter. Network definitions, measured inputs, biological context and inferential support remain explicit; existing COMET and scGeo interpretation workflows provide complementary starting points.

**CyTOF** will extend the design to targeted protein phenotypes through a documented workflow from FCS quality control to native protein-state geometry and donor-level comparisons. **Spatial assays** will add physical neighborhoods and tissue context at their actual measurement resolution. Detailed designs are in [CyTOF pipeline design](CYTOF_PIPELINE.md) and [network and spatial design](NETWORKS_AND_SPATIAL.md).

These extensions are optional. Each application selects a bounded question, compatible data and a reviewable result; completion of every modality is not required for an initial application.

## Evidence standards

The framework will distinguish measured modalities, exact within-sample joins, cross-dataset state correspondence and model-derived estimates. Public receptor assignments remain attached to cells with measured receptors. An ATAC cell's similarity to an RFU-associated reference program is not an observed RFU assignment.

Mitochondrial groups, conventional receptor clonotypes, RFUs and cell states retain separate definitions. Longitudinal analyses preserve donor pairing, sampling intervals and coverage. Reference mapping adds context; native ATAC results remain available to assess reference dependence.

## Activation and current priorities

The project begins with public planning documents. Publication of the current manuscript portfolio remains the priority.

**Substantive development starts after all manuscripts in that portfolio are published.** The 2027 designation is a goal horizon, not a scheduled activation date. No deadline or publication outcome is assumed in this charter. The owner can explicitly revise the project sequence later.

Planning documents may be organized during the hold. The existence of the repository does not establish a software capability, completed analysis or scientific result.

