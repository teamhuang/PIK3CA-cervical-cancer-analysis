# PIK3CA cervical cancer analysis

This release contains the exploratory analysis and numerical verification scripts used for the manuscript. It contains no patient-level source data or inferred CN-CC proteomics sample crosswalk. It does not establish prospective registration.

## Requirements

Use Python 3.10 and the versions in requirements.txt. The scripts expect the historical workspace layout. They require source datasets and previously generated intermediate tables, which are not distributed here. Consult the source publications and their access terms. Some analyses depend on historical derived files that must be reconstructed from the original project.

## Execution

Run from the workspace root with the scripts at that root. analysis_v39.py and pfi_v39.py generate exploratory transfer, protein and PFI outputs. postprocess_v39.py uses the archived specification and historical result tables. verify_headlines_v40.py independently checks the primary permutation arithmetic against the archived specification tables. The scripts write to revision_v39 or revision_v40, so run them in a separate working copy.

The original TCGA discovery and PUMC evaluation are retrospective. CN-CC RNA and Ojesina projections are exploratory. The two TMT/DIA platforms share PUMC patients. No inferred CN-CC protein linkage is included in the reported results.

## Provenance

The original local code snapshots and their timing are described in the manuscript analysis history. This release is a later archive of the scripts and does not independently timestamp the original analysis.

## Historical discovery scripts

The analysis directory includes the historical gene-expression regression, TCGA-only selection, signature definition and sensitivity scripts. They require the corresponding historical inputs. These scripts document the retrospective selection process.
