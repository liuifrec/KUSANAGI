# Gene networks, cell–cell communication and spatial context

Status: proposed design, added 15 December 2026. These workflows extend the KUSANAGI plan; they are not implemented integrations or completed analyses. The existing development activation condition remains in effect.

## Biological purpose

The integrated question is: **when a cell population changes, which intracellular programs accompany that change, which external signals could be relevant, and in what tissue context could those relationships occur?**

scGeo supplies quantitative evidence about changes in molecular state. Gene networks add candidate regulatory explanations. Communication analysis adds candidate relationships between sender and receiver populations. Spatial measurements add physical context. Each contribution has a separate evidence definition.

## Four relationships, four meanings

| Object | Entities and relationship | Interpretation |
| --- | --- | --- |
| Molecular-state representation | Cells or populations related through measured molecular profiles; a neighbor graph is optional | Similarity, displacement, composition and distributional change in a documented representation |
| Regulatory network | TF–gene or TF–regulatory-region–gene relationships | A supplied prior or inferred regulatory model, with its own support and assumptions |
| Communication network | Sender state, interacting molecules and receiver state | A candidate intercellular relationship supported by eligible inputs |
| Physical tissue graph | Cells, spots or bins linked by measured proximity or neighborhood membership | Anatomical opportunity and tissue organization at the assay's resolution |

Store these objects separately and connect them through source-qualified state IDs, donor, specimen, time and tissue. Molecular similarity does not establish physical proximity. A ligand–receptor relationship and a TF–gene relationship must not share an unlabeled edge type.

## 1. Gene-network integration with scGeo

There is already an upstream entry point: [scGeo's displacement-explanation documentation](https://github.com/liuifrec/scgeo/blob/main/docs/EXPLAIN_SHIFT.md) describes gene/program contributions and optional signed-regulon target evidence. It conditions the explanation on the expression matrix, numerical representation and estimator that generated the displacement. It requires a verified affine mapping for that contribution accounting; arbitrary nonlinear embeddings do not satisfy this requirement automatically.

The proposed KUSANAGI integration has three levels:

1. **Observed feature/program changes.** Preserve the original displacement analysis and report which eligible features or prespecified programs accompany it. ATAC features, RNA expression and protein markers keep their own meanings.
2. **Regulatory annotations.** For ATAC, candidate motif-associated accessibility summaries can be obtained with methods such as [chromVAR](https://doi.org/10.1038/nmeth.4401). Motif support is an accessibility proxy; shared motifs may not uniquely identify one TF, and accessibility does not establish TF occupancy.
3. **Inferred regulatory networks.** Use compatible measured RNA and ATAC for an explicitly selected model. Existing [COMET](https://github.com/azizilab/COMET/blob/public-cleanup/method.md) outputs provide one planned route. [SCENIC+](https://doi.org/10.1038/s41592-023-01938-4) is a candidate when the biological question needs TF–enhancer–target relationships. Preserve paired versus unpaired mode, matching assumptions, feature universe, priors and model versions.

The first integration should accept one documented network output, with fields for regulator, target, optional regulatory region, weight/sign where defined, biological context, source and evidence status. Avoid averaging scores from unrelated methods as if they had a common calibration.

Initially ask whether activity of a defined program changes with a state. A change in network topology or an edge weight requires an additional analysis: comparable feature coverage, sufficient sample support, consistent fitting and stability to resampling. Different fitted networks alone do not establish biological rewiring.

Programs inferred from the same measurements used to define the geometry provide interpretation. For independent support, use held-out donors, independently measured markers or a justified external dataset. COMET's inferred progression and scGeo's observed condition contrasts also retain distinct meanings; pseudotime does not replace elapsed time.

## 2. Cell–cell communication

### First proposed adapter: CellPhoneDB

[CellPhoneDB](https://cellphonedb.readthedocs.io/en/stable/RESULTS-DOCUMENTATION.html) combines molecular-interaction knowledge with expression and cell-type information. Its statistical workflow uses cell-label permutations to assess interaction specificity. That statistic does not, by itself, test a longitudinal change across donors. Complex subunits, expression support, normalization and the selected database/method must remain recorded.

The [CellPhoneDB v5 protocol](https://doi.org/10.1038/s41596-024-01137-1) describes integration with spatial microenvironments and downstream TF information. Its CellSign interface provides a useful connection to receiver regulatory programs. In this design, a TF estimate supports prioritization; it is not a direct measurement of receptor activation.

### Proposed sequence

1. Define the sender and receiver populations, biological contrast, eligible specimen/time combinations and coverage requirements.
2. Use measured RNA to generate candidate interactions. Follow the selected method's input normalization and identifier conventions; keep all required complex components visible.
3. Summarize support per sample where coverage permits, or use a documented model/upstream differential-expression analysis that preserves the experimental design. Keep donor pairing and multiplicity control explicit.
4. Associate receiver TF/program evidence with eligible interactions. ATAC motif accessibility can supply regulatory context; gene activity and transferred expression remain proxies, not measured ligand/receptor RNA.
5. Relate supported sample/state summaries to the corresponding scGeo changes. Report composition, within-state change and signaling hypotheses separately.
6. Add spatial context when a compatible spatial dataset exists.

Each candidate must retain its source context. Public PBMC RNA can establish a reproducible reference hypothesis, but public cells cannot be assigned as physical signaling partners of independently collected in-house ATAC cells. A T-cell-only assay also cannot establish which unmeasured myeloid or stromal population supplied a signal.

For comparisons, freeze eligible populations, feature definitions and score construction where possible. A measured zero population count remains a population-abundance observation, while within-population expression and communication estimates for that missing population are unavailable. Insufficient sampling and unmeasured ligands must not be encoded as measured zero interactions. Counts of significant interactions are sensitive to coverage and thresholds and should not be the sole biological outcome.

## 3. Spatial extension

### Two assay routes

| Assay route | Inputs to retain | Appropriate scope |
| --- | --- | --- |
| Spatial transcriptomics | RNA measurements, coordinates, images where available, section/field IDs and cell/spot/bin definitions | Expression and neighborhood context at the measured resolution; mixture interpretation for multi-cell spots |
| Spatial protein imaging | Images, panel metadata, segmentation masks, cell-feature tables and physical coordinates | Targeted protein phenotypes and cellular neighborhoods, subject to panel and segmentation quality |

[Imaging mass cytometry](https://doi.org/10.1038/nmeth.2869) is one route that connects targeted protein phenotyping to tissue imaging. Its image processing and segmentation require a separate workflow from suspension CyTOF, even if markers overlap.

### Proposed pipeline

1. **Verify images and observation units.** Inspect tissue masks, segmentation, background, marker/transcript coverage and excluded regions. Record coordinate units and section/field identity.
2. **Annotate molecular states.** Preserve native molecular representations and uncertainty in transferred labels. Deconvolved cell-type fractions in a mixed spot are estimates, not directly measured cell identities.
3. **Construct physical neighborhoods.** Specify adjacency, contact, radius or another justified rule and its units. [Squidpy](https://squidpy.scverse.org/en/latest/notebooks/examples/graph/compute_spatial_neighbors.html) is a candidate for coordinate-derived graphs and downstream spatial analyses. Keep sections disconnected unless a validated registration and physical relationship justify linking them.
4. **Describe niche composition.** Define niche labels from anatomy, baseline information or a documented discovery step. Inspect sensitivity to segmentation and neighborhood scale.
5. **Connect niches to molecular-state change.** Ask whether a state differs across niches or whether comparable niches differ across conditions. scGeo operates on the chosen molecular representation; physical coordinates provide context.
6. **Constrain candidate communication.** Supply compatible microenvironments or a separately documented spatial restriction. Contact-dependent and diffusible signals can require different neighborhood assumptions.
7. **Compare biological specimens.** Respect fields and sections nested within specimens and donors. Resampling or permutation schemes must respect that structure and spatial dependence. Many neighboring cells do not replace independent specimens.

Spatial proximity and expression compatibility support a candidate interaction; they do not prove signaling or its direction. Repeated biopsies can reveal changes in niche composition and state distributions without tracking the same individual cells. Unregistered physical coordinates across samples cannot be interpreted as cellular movement.

## 4. A bounded first application

Start with a T-cell state showing a reproducible longitudinal ATAC change. Add one regulatory program and a small set of candidate incoming signals from a suitable public RNA reference. The first result can be a well-supported state/program association with an explicit external communication hypothesis.

If matched CyTOF becomes available, ask whether measured protein phenotypes change in the same donor/visit contrast. If suitable tissue data become available, test whether compatible states and candidate partners occupy plausible neighborhoods. Each step should remain useful even when the next modality is unavailable.

The integrated report should make each claim inspectable:

| Result field | Example of its meaning |
| --- | --- |
| Affected state and contrast | Defined T-cell state; later versus earlier visit |
| Geometric evidence | Native representation, effect, uncertainty and coverage |
| Regulatory evidence | Motif/program/network result with source and confidence |
| Candidate communication | Sender/receiver, interacting molecules and subunit coverage |
| Protein support | Measured panel markers and actual sample linkage, if available |
| Spatial support | Measured niche, observation resolution and proximity rule, if available |
| Replication and provenance | Donor consistency, model/reference versions and shared inputs |
| Interpretation | Observed association, inferred mechanism candidate or external-reference hypothesis |

Acceptance requires an auditable chain of evidence and transparent limitations, not agreement among every layer. Missing evidence and conflicting results remain part of the report. This is an application-integration plan; it does not require installing every available network or communication method.

See [architecture](ARCHITECTURE.md), [CyTOF design](CYTOF_PIPELINE.md), [roadmap](ROADMAP.md) and [sources](SOURCES.md).
