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
