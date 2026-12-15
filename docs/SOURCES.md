# Candidate public datasets and sources

Reviewed for project planning on 4 December 2026. These are candidates, not downloaded, harmonized or validated KUSANAGI inputs. Recheck exact files, access conditions, donor metadata and software versions when development starts.

## Software and integration references

- [scGeo](https://github.com/liuifrec/scgeo) and [companion workflows](https://github.com/liuifrec/scgeo-notebooks).
- [scRFU](https://github.com/liuifrec/scRFU), including its [single-cell data workflow](https://github.com/liuifrec/scRFU/blob/main/docs/scverse_tutorial.md) and [BCR scope](https://github.com/liuifrec/scRFU/blob/main/docs/api/experimental_bcr.rst).
- [circyto](https://github.com/liuifrec/circyto), including the documented distinction between measured RNA/circRNA/CNV examples and exploratory candidate-variant workflows.
- [COMET](https://github.com/azizilab/COMET), [method](https://github.com/azizilab/COMET/blob/public-cleanup/method.md), and [input requirements](https://github.com/azizilab/COMET/blob/public-cleanup/comet/README_DATASETS.md). [Preprint](https://www.biorxiv.org/content/10.64898/2026.11.30.770306v2). The v2 full text was inaccessible during the initial planning review; technical assessment used the authors' documentation and implementation.
- [Seurat bridge integration](https://satijalab.org/seurat/articles/integration_bridge).
- [GLUE documentation](https://scglue.readthedocs.io/en/latest/index.html).

## Candidate inputs

| Candidate | Measured modalities | Proposed use and limitations |
| --- | --- | --- |
| [10x healthy PBMC 5-prime v2](https://www.10xgenomics.com/datasets/human-pbmc-from-a-healthy-donor-10-k-cells-v-2-2-standard-5-0-0) | RNA, proteins, TCR and BCR | Small technical example; single donor. Requires exact RNA–VDJ linkage and cell-level sequences. |
| [10x PBMC Multiome](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-granulocytes-removed-through-cell-sorting-10-k-1-standard-2-0-0) | Paired RNA and ATAC | Initial bridge; separate donor from the RNA/repertoire example; no VDJ library implied. |
| [Terekhova healthy-aging atlas](https://doi.org/10.1016/j.immuni.2023.10.013) | RNA, TCR/BCR and proteins | Donor-rich aging reference. [HCA project](https://explore.data.humancellatlas.org/projects/896f377c-8e88-463e-82b0-b2a5409d6fe4). Verify receptor-file access and sample linkage through the [listed resources](https://registry.opendata.aws/singlecellhumanbloodatlas/). |
| [GSE214546](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE214546) | TEA-seq RNA, ATAC and proteins | Age-relevant paired modalities; pediatric/older-adult comparison differs from adult longitudinal follow-up. Raw-data access and processed-file availability differ. |
| [GSE299348](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE299348) | DOGMA/TREK RNA, ATAC, proteins and TCR | Optional same-cell integration example; gut/HIV context differs from healthy PBMC aging. |

HSPC, genomic and circRNA references will be selected for their specific tissue, assay and linkage requirements. Ordinary PBMC RNA matrices do not establish measured circRNA, full receptor sequences or single-cell DNA genotypes.

## Network, CyTOF and spatial extension references

Added for planning on 15 December 2026. These sources motivate candidate adapters; their inclusion does not establish a tested KUSANAGI integration. Pin software, databases and reference versions when an application is implemented.

### Gene networks and communication

- [scGeo displacement explanations](https://github.com/liuifrec/scgeo/blob/main/docs/EXPLAIN_SHIFT.md): the existing documented interface for expression-linked feature/program contributions and optional signed-regulon evidence, with representation requirements.
- [chromVAR](https://doi.org/10.1038/nmeth.4401): Schep et al., *Nature Methods* (2017), motif/annotation-associated chromatin accessibility.
- [SCENIC+](https://doi.org/10.1038/s41592-023-01938-4): Bravo González-Blas et al., *Nature Methods* (2023), candidate TF–enhancer–target networks from accessibility and expression.
- [CellPhoneDB documentation](https://cellphonedb.readthedocs.io/en/stable/RESULTS-DOCUMENTATION.html): input/output contracts, method-specific statistics, microenvironments and CellSign.
- [CellPhoneDB v5 protocol](https://doi.org/10.1038/s41596-024-01137-1): Troulé et al., *Nature Protocols* (2025), integration of communication hypotheses with spatial and TF evidence.

### CyTOF and protein bridges

- [CATALYST preprocessing](https://bioconductor.org/packages/release/bioc/vignettes/CATALYST/inst/doc/preprocessing.html): official preprocessing workflow.
- [CyTOF workflow](https://bioconductor.org/packages/release/workflows/vignettes/cytofWorkflow/inst/doc/cytofWorkflow.html): Nowicka et al., population identification and differential-analysis design.
- [diffcyt workflow](https://bioconductor.org/packages/release/bioc/vignettes/diffcyt/inst/doc/diffcyt_workflow.html): abundance/state analyses and experimental designs. [Primary paper](https://doi.org/10.1038/s42003-019-0415-5), Weber et al., *Communications Biology* (2019).
- [CytoNorm](https://pmc.ncbi.nlm.nih.gov/articles/PMC7078957/): Van Gassen et al., control-supported normalization and its coverage requirements; [DOI](https://doi.org/10.1002/cyto.a.23904).
- [CITE-seq](https://doi.org/10.1038/nmeth.4380): Stoeckius et al., *Nature Methods* (2017), paired RNA and antibody-epitope measurements.
- [Seurat bridge integration](https://satijalab.org/seurat/articles/integration_bridge): official multimodal-reference mapping design; compatibility and performance must be established for the selected CyTOF panel.

### Spatial data

- [Squidpy documentation](https://squidpy.scverse.org/en/stable/) and [spatial graph example](https://squidpy.scverse.org/en/latest/notebooks/examples/graph/compute_spatial_neighbors.html): candidate coordinate/neighborhood tools.
- [Imaging mass cytometry](https://doi.org/10.1038/nmeth.2869): Giesen et al., *Nature Methods* (2014), spatial protein measurements.

No new dataset is selected by these additions. A CyTOF pilot needs FCS/panel/sample information; a spatial pilot needs compatible molecular data, locations, observation-resolution metadata and appropriate specimen replication. Independent public datasets support external context rather than observed cell-level links to in-house samples.

