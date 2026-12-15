# CyTOF pipeline design

Status: proposed KUSANAGI extension, added 15 December 2026. No FCS files have been processed and no CyTOF adapter is claimed to exist. Implementation remains subject to the project's activation condition.

## Purpose and measurement scope

The first CyTOF application should ask whether an immune population changes in abundance, protein phenotype or within-population heterogeneity across a defined biological contrast, and whether those results relate to the corresponding scGeo ATAC/RNA analysis.

CyTOF measures selected antibody-targeted epitopes in individual events. Its panel may include surface, intracellular and phosphoprotein markers. It provides targeted protein phenotyping rather than a comprehensive proteome. The [official CyTOF workflow](https://bioconductor.org/packages/release/workflows/vignettes/cytofWorkflow/inst/doc/cytofWorkflow.html) provides a foundation for marker-based population identification and sample-level analysis.

The primary output should be interpretable within the protein assay before any cross-modal mapping is added. scGeo's application to the resulting protein representations is a proposed extension requiring validation.

## 1. Input contract

| Input | Information to preserve |
| --- | --- |
| FCS files | Original file identity/checksum, acquisition/run identifiers, channels, event metadata and any existing preprocessing |
| Sample manifest | Donor, specimen/aliquot, visit, actual elapsed time, condition, stimulation, collection/processing batch and technical replicate relationships |
| Panel manifest | Channel/isotope, antigen/epitope, antibody clone, panel version, marker purpose and staining protocol |
| Controls | Beads, barcode definitions where used, compensation controls where applicable, shared batch controls and relevant unstimulated/stimulated controls |
| Analysis specification | Population definitions, type/state marker sets, transformations, contrast, replication unit and coverage requirements |
| Cross-assay linkage | Same donor, same specimen, matched aliquot or independent reference; record these as separate relationships |

Inspect the donor–time–batch design before analysis. If time or condition is completely confounded with acquisition batch, computational correction alone cannot identify the biological effect. Missing panel markers remain unmeasured; do not pad them with zeros to create a common panel.

## 2. Proposed processing stages

| Stage | Work | Reviewable output |
| --- | --- | --- |
| Import and inventory | Validate channel/panel mapping, sample manifest and prior processing | Input inventory and donor–time–batch summary |
| Acquisition QC | Examine event/acquisition diagnostics and control behavior | Per-file QC and excluded acquisition intervals where justified |
| Preprocessing | Apply needed bead normalization, debarcoding and control-supported compensation in the assay-appropriate order | Clean event table with a processing record |
| Event selection | Apply documented bead, debris, dead-event and doublet exclusions | Reproducible gates/criteria and retained-event counts |
| Transformation and batch review | Record arcsinh transformation and any marker scaling; inspect controls and sample distributions | Analysis matrix, transformation parameters and batch diagnostics |
| Population annotation | Define populations using selected identity markers; record cluster merging | Annotated cell-event object and population coverage |
| Geometry and differential analysis | Analyze displacement/distributions, population abundance and within-population markers separately | Sample-level effects, uncertainty and coverage |
| Optional cross-modal integration | Relate supported protein findings to RNA/ATAC states or programs | Associations with explicit linkage and mapping confidence |

[CATALYST preprocessing](https://bioconductor.org/packages/release/bioc/vignettes/CATALYST/inst/doc/preprocessing.html) supplies candidate tools for bead normalization, debarcoding and compensation. Determine which steps have already been performed, so a normalized FCS export is not normalized a second time by default. Use an assay-validated order and record each operation.

Avoid a universal gate or transformation setting across incompatible experiments. The chosen gates, arcsinh cofactor, scaling and marker weights must be justified for the actual panel and inspected across samples. Preserve a copy of the measured/preprocessed values as well as analysis transformations.

### Acquisition normalization and batch adjustment

Acquisition drift and between-batch staining differences require distinct diagnostics. Shared-control methods such as [CytoNorm](https://pmc.ncbi.nlm.nih.gov/articles/PMC7078957/) are candidates when controls cover the relevant populations and expression range. Evaluate normalization on suitable held-out control material and inspect extrapolation beyond the learned range.

Do not force biological sample distributions to agree as a substitute for control-based adjustment. If the design lacks information to distinguish batch and biology, report that limitation. Marker, panel or antibody changes may require a restricted common-marker analysis or separate analyses rather than an assumed correction.

## 3. Population identity and functional state

Define the marker sets before interpreting the condition response:

- **Identity markers** establish populations and a stable annotation vocabulary.
- **State markers** describe activation, signaling or other functional differences within those populations.

FlowSOM with documented annotation/cluster merging is a candidate population workflow. The [diffcyt design](https://bioconductor.org/packages/release/bioc/vignettes/diffcyt/inst/doc/diffcyt_workflow.html) separates differential abundance from differential state and supports paired designs and covariates.

Marker roles are analysis choices, not immutable biological categories. Record them and examine sensitivity. Using a condition-responsive marker to define a population can change the population's composition and therefore the interpretation of an apparent within-population response.

## 4. Proposed scGeo protein representations

Start with a documented transformed marker space or PCA derived from it. Keep marker identity/order, transformations, scaling, retained components and loadings. Fit or apply a common representation across the samples being compared; independently fitted PCA spaces cannot be compared by subtracting their coordinates.

Possible representations include an identity-focused view, a functional-state view within defined populations and a prespecified combined panel view. These ask different biological questions. Their agreement is a sensitivity analysis, not independent replication. UMAP can display the results while quantitative effects are computed in the specified analysis space.

Keep three results distinct:

1. **Population abundance:** change in population frequency relative to a documented denominator.
2. **Within-population location:** change in a supported population's protein-state center.
3. **Within-population distribution:** changes in spread, heterogeneity or subpopulation structure that a center shift may miss.

Evaluate marker-subset, transformation, batch and sampling sensitivity. Preserve unavailable comparisons when the population lacks support. A generic scGeo API accepting a matrix does not establish that the CyTOF representation, estimators or uncertainty are scientifically validated.

Gene-specific displacement explanation should not be silently relabeled as protein interpretation. Any feature-contribution extension must verify its numerical mapping and protein-feature semantics. CyTOF inputs also do not supply RNA-velocity measurements.

## 5. Longitudinal inference

For repeated donors, preserve pairing and actual intervals. Estimate contrasts using sample-level summaries or an appropriate model with the donor structure retained. diffcyt or an explicit mixed-model workflow can be selected for the abundance/state questions, while scGeo contributes geometric summaries under a documented uncertainty design.

Cells refine the estimate within a sample; they do not increase the independent donor count. Keep technical replicates and stimulation conditions explicit. Plot individual donor changes and report uncertainty, coverage and multiplicity handling alongside aggregate results.

Distinguish visualization subsampling from analysis sampling. A balanced display should not silently replace the population-count denominators or the observations underlying inference. If cells are subsampled to fit a representation, record the design and examine sensitivity to that choice.

## 6. Integration with RNA, ATAC and immune repertoires

Use the strongest linkage the data actually support:

| Linkage | Proposed analysis | Interpretation boundary |
| --- | --- | --- |
| Matched donor/specimen/visit | Associate changes in population abundance, protein markers and ATAC/RNA program summaries | A matched sample comparison does not identify the same cell across destructive assays |
| Compatible RNA–protein reference | Evaluate protein-state mapping through measured paired RNA/protein data | Transferred programs are inferred annotations and require panel/condition validation |
| Independent public reference | Interpret broad state or program similarity | No observed within-donor molecular association is established |

[CITE-seq](https://doi.org/10.1038/nmeth.4380) provides paired RNA and antibody-epitope measurements and can therefore motivate a reference bridge. [Seurat bridge integration](https://satijalab.org/seurat/articles/integration_bridge) explicitly includes complementary modalities such as CyTOF in its design. These precedents do not validate any specific KUSANAGI bridge.

For a candidate bridge, verify shared epitopes/markers, assay-scale differences, tissue and stimulation compatibility, reference coverage and held-out mapping performance. Retain unresolved labels. A mapping may support broad cell types while failing to distinguish the finer functional states relevant to the study.

Measured receptor identities, mtDNA groups and RFUs remain attached to their original observations. Transferred protein/RNA similarity does not assign a CyTOF event a measured receptor sequence or mitochondrial genotype. ATAC and CyTOF data from independently collected cells can be linked by justified sample/state associations without a forced one-cell-to-one-cell match.

For communication hypotheses, measured receptors or downstream phosphoproteins can add protein support if included in the panel. Unmeasured ligands, complex components and signaling proteins remain unavailable. Protein presence alone does not establish an interaction or its causal effect.

## 7. First pilot and acceptance criteria

Choose one documented immune-cell dataset, one compatible panel, one primary contrast and a limited set of populations. A public cross-sectional pilot can validate workflow behavior but cannot establish performance for paired longitudinal inference; that requires an appropriate repeated-donor design.

The pilot should produce:

- A complete input/panel manifest and QC record, including any steps already performed upstream.
- Native protein-state summaries with explicit population coverage and marker/representation sensitivity.
- Separate abundance, within-state marker and geometric results at the biological-sample level.
- An account of batch, technical replication and any non-identifiable contrasts.
- A bounded cross-modal example only where sample linkage or a validated reference supports it.

The first successful outcome is an interpretable protein application. Comprehensive modality integration, a new embedding algorithm and spatial analysis are not completion requirements for that pilot.

For tissue protein imaging, use the separate [spatial design](NETWORKS_AND_SPATIAL.md); image/segmentation QC cannot be replaced by the suspension-FCS workflow.
