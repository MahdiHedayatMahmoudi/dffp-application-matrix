# DFFP Application Matrix (DFFP-AM)

**Transforming scientific documentation into structured, provenance-aware, and machine-actionable data-quality knowledge.**

Developed at the **Julius Kühn Institute (JKI), Federal Research Centre for Cultivated Plants, Germany**, within **FAIRagro — Task Area 3, Measure 3.3: Measures and Application-Data-Matrix for Data Quality and Fitness-for-Use**.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22236818.svg)](https://doi.org/10.5281/zenodo.22236818)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/release-v1.2.0-blue)](https://doi.org/10.5281/zenodo.22236818)

[FAIRagro](https://fairagro.net/en/) · [Data Quality Services](https://fairagro.net/en/services/data-quality-services/) · [JKI](https://www.julius-kuehn.de/en/) · [Archived release](https://doi.org/10.5281/zenodo.22236818)

## Project affiliation and repository status

DFFP-AM is developed and maintained within the FAIRagro research activities at JKI. The primary development repository is hosted privately within the [FAIRagro GitHub organization](https://github.com/fairagro). The [public release repository](https://github.com/MahdiHedayatMahmoudi/dffp-application-matrix) serves as a distribution mirror for approved open-source releases, documentation and long-term archiving through Zenodo. The public mirror is not the primary development repository and may not contain the latest internal changes.

## Contents

- [Background and motivation](#background-and-motivation)
- [What is the DFFP Application Matrix?](#what-is-the-dffp-application-matrix)
- [Key application: retrospective metadata enrichment](#key-application-retrospective-data-quality-metadata-enrichment)
- [Scientific demonstration: PHASE / PhenoPhaseR](#scientific-demonstration-phase--phenophaser)
- [Release and pipeline versions](#release-and-pipeline-versions)
- [Installation and configuration](#installation-and-configuration)
- [Running the pipeline](#running-the-pipeline)
- [Architecture and evidence policy](#architecture-and-evidence-policy)
- [Outputs and reuse](#outputs-and-reuse)
- [Human review and publication](#human-review-and-publication)
- [Deterministic revalidation](#deterministic-revalidation)
- [Testing and troubleshooting](#testing-and-troubleshooting)
- [FAIRagro research context](#fairagro-research-context)
- [Citation, license and acknowledgements](#citation-license-and-acknowledgements)

## Background and motivation

FAIR research data are not necessarily fit for every scientific purpose. Evaluating fitness requires evidence about dataset characteristics, production methods, validation, uncertainty, limitations and the requirements of the intended application.

Much of this evidence is already documented in data papers, methodological publications and technical reports, but it is not consistently available as structured, machine-readable metadata. This restricts its computational discovery, comparison and reuse.

DFFP-AM addresses this gap by extracting and formalizing existing document-based evidence rather than independently measuring data quality. It supports both the documentation of new datasets and the retrospective enrichment of existing research datasets.

## What is the DFFP Application Matrix?

DFFP-AM is research software for extracting, structuring, reviewing, comparing and documenting Data Fitness-for-Purpose (DFFP) information from scientific publications and technical documentation. It represents the relationship between datasets, reported quality evidence and application-specific requirements in a structured schema.

| Information dimension | Examples of represented evidence |
| --- | --- |
| Dataset characteristics | Spatial and temporal coverage, resolution, thematic characteristics |
| Application context | Intended purposes, application requirements, conditions of use |
| Producer workflows | Inputs, methods, algorithms and processing steps |
| Validation and quality indicators | Validation design, quantitative metrics, evaluation scope and support |
| Uncertainty and limitations | Reported uncertainty, methodological constraints and scale limitations |
| Reproducibility | Information supporting methodological transparency |
| Evidence provenance | Source references, evidence types, source modalities and review status |
| Decision risks | Documented or inferred concerns relevant to reuse, subject to expert review |

For multiple documents, the approach can support cross-document comparison and generation of an application–data fitness matrix. The information is intended for researchers, data producers, data stewards and research infrastructure providers. The software does not assign an authoritative fitness judgment merely because a document reports a quality metric.

## Key application: retrospective data-quality metadata enrichment

Many datasets published in repositories such as Zenodo are accompanied by a scientific data paper (PDF), a methodological publication or technical documentation. Although these documents may report validation results, accuracy, uncertainty, limitations and intended applications, the corresponding dataset records may lack machine-readable quality metadata.

DFFP-AM can process the accompanying documentation and convert the reported evidence into structured JSON with explicit provenance and review status. After appropriate expert review, these records can be associated with the corresponding dataset through its persistent identifier, supplementary metadata resources or an RO-Crate. Neither the original dataset nor the original publication needs to be modified.

![Conceptual workflow: a published dataset and accompanying scientific data paper; DFFP-AM extracts, structures and validates evidence, which can be associated with the dataset after human review](docs/figures/dffp-am-metadata-enrichment.svg)

**Figure 1. From document-based evidence to machine-actionable data quality: retrospective enrichment of published research datasets.** The conceptual workflow illustrates how DFFP-AM produces structured, provenance-aware evidence from scientific documentation and how that evidence can be linked to the corresponding dataset. The downstream applications are potential uses, not a claim that automated repository enrichment or quality-aware discovery services are already operational.

Figure files: [SVG (vector)](docs/figures/dffp-am-metadata-enrichment.svg) · [PNG (raster)](docs/figures/dffp-am-metadata-enrichment.png).

### Two complementary application pathways

| Pathway | Input | Purpose |
| --- | --- | --- |
| Prospective quality documentation | Manuscripts and documentation for newly produced datasets | Provide structured quality evidence during dataset publication |
| Retrospective metadata enrichment | Existing data papers, reports and documentation | Unlock previously documented evidence for computational reuse |

Potential downstream uses include metadata enrichment, comparisons of reported quality evidence across datasets, evidence-informed fitness-for-purpose assessment, integration into FAIR Digital Research Objects and future quality-aware discovery services. Comparisons must take account of differences in validation designs, units, scope and application context. Missing evidence is not evidence of poor quality, and a reported metric does not establish suitability for an unrelated use case.

### Example workflow for a published dataset

1. Identify a dataset and its associated data paper; confirm their relationship and persistent identifiers.
2. Obtain the PDF lawfully and confirm that it may be processed by the configured extraction service.
3. Run the extraction pipeline on the paper, retaining the source package and validation artifacts.
4. Review the structured evidence against the original paper, correcting unsupported statements and checking metric scope and resource identifiers.
5. Export the reviewed evidence and associate it with the dataset as a supplementary resource or via RO-Crate, following the relevant publication requirements.

This is a document-driven metadata enrichment workflow, not an automated update of arbitrary Zenodo records. Repository integration and quality-aware search are prospective development directions.

## Scientific demonstration: PHASE / PhenoPhaseR

The v1.2.0 release contains a human-reviewed demonstration based on the draft manuscript *Germany-wide 1 km time series of interpolated phenological phase-entry dates for eight major crop types, 1993–2025*.

The demonstration shows how DFFP-AM documents dataset characteristics, production workflows, validation evidence, uncertainties, limitations and application context. It complements quantitative quality indicators and spatially explicit uncertainty information within the PHASE/PhenoPhaseR workflow.

- [PHASE reviewed demonstration directory](examples/PHASE_reviewed_v353/)
- [Archived software and demonstration files](https://doi.org/10.5281/zenodo.22236818)
- [Related PHASE research resource](https://doi.org/10.5281/zenodo.23261550)
- [Related DFFP resource](https://doi.org/10.5281/zenodo.23263487)

The release includes `application_matrix.machine.json` and `application_matrix.reviewed.json`, together with review provenance, validation information, publication-gate status, JSON Schema and RO-Crate metadata. These files can be inspected without running the extraction pipeline or obtaining an API key.

**Scientific status:** the PHASE example is a human-reviewed demonstration derived from a draft manuscript. It is not the final manuscript-bound PHASE metadata record. Within the PHASE/PhenoPhaseR approach, the structured producer-side evidence can be linked from an RO-Crate alongside the data, software, provenance, validation and uncertainty information.

## Release and pipeline versions

| Component | Version |
| --- | --- |
| Public software release | `v1.2.0` |
| Pipeline implementation | `v3.5.3` |
| DFFP schema | `fairagro-dffp-v3.5.2` |
| System prompt | `system_v2` |
| Extraction prompt | `extraction_v12` |
| Repair prompt | `repair_v4` |

The public release identifier differs from the internal implementation version. Pipeline v3.5.3 retains the v3.5.2 schema and improves deterministic metric/evidence deduplication, table semantics, target-specific evaluation information, provenance portability and revalidation. A schema migration is not required merely because the implementation version advanced.

See the [v3.5.3 change notes](V3_5_3_CHANGES.md), [changelog](CHANGELOG.md) and [version-specific source archive](https://github.com/MahdiHedayatMahmoudi/dffp-application-matrix/tree/v1.2.0).

## Installation and configuration

### Requirements

A Python environment, the dependencies in `requirements.txt`, and access to the OpenAI API are needed for LLM-assisted extraction. The v3.5.3 release candidate was tested on Windows with Python 3.12; see the release change notes for the reported results. Docling may download models on first use unless local model artifacts are configured. Inspection of the example files and the deterministic review workflow do not require new LLM calls.

Clone the public repository (or use your authorized primary development clone). For the exact archived release, check out the version tag:

```bash
git clone https://github.com/MahdiHedayatMahmoudi/dffp-application-matrix.git
cd dffp-application-matrix
git checkout v1.2.0
python -m venv .venv
```

Activate the virtual environment on Linux/macOS:

```bash
source .venv/bin/activate
```

Or on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -U pip
python -m pip install -r requirements.txt
```

The repository also includes a [Windows/Python 3.12 dependency lock file](requirements-lock-windows-py312.txt).

### Environment settings

Copy the template into a local `.env` file:

```bash
cp .env.example .env
```

Windows PowerShell alternative:

```powershell
Copy-Item .env.example .env
```

Set `OPENAI_API_KEY` locally. Never commit a populated `.env` or publish credentials. Check that you are permitted to transmit source-document content to the configured API before processing restricted or confidential documents.

Use the release-aligned defaults:

```dotenv
DFFP_SYSTEM_PROMPT_VERSION=system_v2
DFFP_EXTRACTION_PROMPT_VERSION=extraction_v12
DFFP_SCHEMA_VERSION=fairagro-dffp-v3.5.2
DFFP_SEMANTIC_REPAIR_PROMPT_VERSION=repair_v4
DFFP_RUN_PURPOSE=test
DFFP_ALLOW_RELEASE_CONFIG_OVERRIDE=false
```

The UI uses settings from the environment rather than fixed model/prompt choices. Keep `test` for trials, and select `evaluation` or `publication` intentionally for those workflows. Test runs cannot pass the publication gate. Override release configuration only for deliberate, documented experiments.

## Running the pipeline

### Quick start: one-command extraction

From the repository root, replace `paper.pdf` with the path to your source document:

```bash
python run_pipeline.py paper.pdf --output-dir outputs/phase
```

The default workflow performs ingestion, queued selective multimodal recovery, extraction, deterministic processing and export. To skip visual recovery explicitly:

```bash
python run_pipeline.py paper.pdf --no-recovery --output-dir outputs/phase_no_recovery
```

Skipping recovery leaves unresolved source-fidelity items in the provenance and may generate warnings.

### Run scientific stages separately

**Ingest only:**

```bash
python run_pipeline.py paper.pdf --ingest-only
# Alternative: ingest a directory of papers
python scientific_pdf_ingestion.py --input-dir ./papers --output-root scientific_source_packages
```

**Recover a source package:**

```bash
python run_pipeline.py scientific_source_packages/<package> --recover-only
```

Or invoke the recovery module directly:

```bash
python multimodal_recovery.py \
  --package-dir scientific_source_packages/<package> \
  --priorities high,medium \
  --statuses required,recommended,review
```

Replace `<package>` with the actual source-package directory name. Default recovery includes high and medium priorities with required, recommended and review statuses. Items lacking a recoverable asset remain in provenance rather than stopping the entire batch by default.

**Extract from an existing package:**

```bash
python run_pipeline.py scientific_source_packages/<package> --output-dir outputs/extraction
```

PowerShell example for strict extraction:

```powershell
python run_pipeline.py .\scientific_source_packages\YOUR_PACKAGE_FOLDER --output-dir .\output_current --strict
```

Select the individual package folder, not the parent directory. It must contain `source_package_manifest.json` and `audit/source_fidelity.json`. Reusing a package avoids repeating its completed Docling and visual-recovery stages.

`--strict` is recommended for publication-oriented work. If deterministic errors persist, the CLI exits with code 2 and preserves an `application_matrix.unvalidated.json` together with diagnostic artifacts rather than exporting it as a normally validated matrix.

A focused semantic-repair call can be triggered by remaining ERROR-level checks. Repair is consolidated with the original extraction, retaining supported evidence and quantitative records rather than discarding them wholesale. Set `DFFP_SEMANTIC_REPAIR=false` for controlled single-extraction-call comparisons. The repair configuration also includes `DFFP_SEMANTIC_REPAIR_MAX_ATTEMPTS`.

### Streamlit extraction interface

```bash
streamlit run app_ui.py
```

The extraction UI supports the document-processing workflow. A separate review UI is described below.

## Architecture and evidence policy

```text
Canonical scientific PDF
    |
    v
scientific_pdf_ingestion.py  (Docling + source-fidelity audit)
    |-- original.pdf
    |-- docling/document.clean.md
    |-- docling/document.docling.json
    |-- docling/document.doctags.txt
    |-- tables/, figures/, formulas/
    |-- audit/source_fidelity.json
    `-- audit/recovery_queue.json
    |
    v
multimodal_recovery.py  (selective structured recovery)
    |
    v
source_bundle.py  (provenance-aware representation)
    |
    v
llm_service.py + models.py + prompts/  (structured extraction)
    |
    v
semantic post-processing and deterministic validation
    |
    v
Machine matrix + manifest + validation report + exports
    |
    v
Independent human review -> reviewed matrix -> publication gate
```

### Evidence policy

The original PDF is the canonical scientific source. Docling Markdown and recovered structured table, formula or figure content are machine representations of that source. An authored number recovered from a figure may constitute explicit evidence, but an AI-generated description is not itself an authored scientific claim. Generic image descriptions are disabled by default during ingestion.

`EvidenceRecord` distinguishes `evidence_type` (explicit, inferred, derived, assumed), `source_modality` (authored prose, table, figure, formula, caption) and `representation_method` (Docling Markdown, Docling structured data, visual recovery, native PDF text). These distinctions preserve the difference between the scientific claim and the process that represents it.

### Structured model and quantitative metrics

The model distinguishes dataset characteristics from downstream input requirements, producer inputs from potential reuse requirements, observation gaps from product gaps, and source-document identifiers from related-resource identifiers. Metric scope is separate from evaluation support/population. The canonical metric ledger is `validation_and_diagnostics.validation_metrics`; associated fitness views are derived from it rather than treated as independent measurements.

Each atomic metric record represents one metric, target and aggregation scope. `quantitative_value` stores structured numeric components while `value_or_summary` and `as_reported` retain source-faithful wording. Supported representations include scalars, ranges, estimates with ranges/uncertainty, labeled series and conservative text summaries. No numerical component should be invented. Categorical fitness remains `unassessed` unless supported by the source or a defined deterministic rule.

### Prompt versioning and reproducibility

The active prompts are [system_v2](prompts/system_v2.txt), [extraction_v12](prompts/extraction_v12.txt) and [repair_v4](prompts/repair_v4.txt). Historical prompts remain under [prompts/](prompts/) for reproducing prior experiments. The extraction manifest records effective prompt/schema/model settings, hashes of scientific inputs and prompts, run purpose, source fidelity, token usage and repair-consolidation information. Keep these records with the corresponding outputs.

## Outputs and reuse

Typical validated extraction outputs include:

| Artifact | Purpose |
| --- | --- |
| `application_matrix.json` | Canonical machine-readable DFFP evidence |
| `extraction_manifest.json` | Run configuration, identities and provenance |
| `validation_report.json` | Deterministic validation findings |
| `application_matrix.schema.json` | Structural schema for the JSON output |
| `application_matrix.xlsx` | Normalized tabular inspection of records and evidence |
| `application_matrix.html` | Human-readable inspection |
| `application_matrix_interactive.html` | Interactive inspection |
| `ro-crate-metadata.json` | JSON-LD descriptor linking the research artifacts |

The Excel workbook includes `records`, `record_fields`, `quantitative_metrics`, `related_resources`, `evidence` and `semantic_checks` sheets. Large nested fields are split into auditable chunks; the JSON remains the canonical representation. The source package separately retains the original PDF, Docling outputs, recovery/audit artifacts and `dffp/source_bundle.txt`.

Use the JSON and its schema to explore or consume structured evidence, the workbook or HTML for inspection, and the manifest and validation report for audit. Preserve the relevant artifacts together when integrating outputs with a dataset. An RO-Crate descriptor can package and link the domain JSON, schema, manifest and validation report; it does not independently establish the scientific quality of the data.

## Human review and publication

**DFFP-AM does not independently measure, certify or guarantee data quality or fitness-for-purpose.** Schema validation and deterministic semantic checks do not replace scientific assessment. Human domain-expert verification is required before extracted or inferred statements are treated as authoritative metadata.

The independent, LLM-free review layer distinguishes `machine_extracted`, `human_verified` and `human_corrected` evidence. It retains the hash-protected original machine baseline, review identities and decisions. The extraction model cannot promote its own outputs to human-reviewed status.

The following examples use Windows PowerShell. Substitute your actual directories and reviewer information.

### 1. Initialize the review workspace

Start with a strict-pass extraction and matching audit artifacts:

```powershell
python run_review.py init .\output_63\application_matrix.json `
  --manifest .\output_63\extraction_manifest.json `
  --validation-report .\output_63\validation_report.json `
  --review-dir .\review_63 `
  --reviewer "Reviewer name"
```

The workspace retains:

```text
review_63/
  application_matrix.machine.json
  extraction_manifest.machine.json
  validation_report.machine.json
  review_queue.json
  review_manifest.json
```

Do not overwrite a review workspace with a different machine baseline.

### 2. Review evidence

Launch the interactive review app and select the initialized directory in its sidebar:

```powershell
streamlit run review_app.py
```

Alternatively, substitute an actual review ID for `<review_id>` and record decisions via the CLI:

```powershell
python run_review.py decide .\review_63 <review_id> verify --reviewer "Reviewer name"
python run_review.py decide .\review_63 <review_id> reject --reviewer "Reviewer name" --reason "Unsupported by source"
python run_review.py decide .\review_63 <review_id> defer --reviewer "Reviewer name" --reason "Check final manuscript"
```

For corrections, provide a JSON patch containing the fields to change:

```powershell
python run_review.py decide .\review_63 <review_id> correct `
  --reviewer "Reviewer name" `
  --reason "Correct source-supported identifier" `
  --patch-file .\correction.json
```

Correct, Reject and Defer require meaningful reasons; Verify may be recorded without a note. Corrections must actually change a field. Do not replace parent record `evidence` arrays in a correction patch; review their evidence separately. A retained parent must not lose its last supporting evidence record through a conflicting child rejection.

### 3. Derive and check the reviewed matrix

```powershell
python run_review.py conflicts .\review_63
python run_review.py audit .\review_63
python run_review.py derive .\review_63
python run_review.py gate .\review_63
```

Derivation writes `application_matrix.reviewed.json` from the machine baseline and recorded decisions without modifying the original. Canonical metric corrections propagate to derived fitness views. Structural conflicts can prevent derivation; audit issues can block publication even when draft derivation remains possible.

For legacy v3.3.0/v3.3.1 workspaces, run `python run_review.py migrate .\review_63` before auditing, resolving conflicts, deriving and checking the gate. Retain the original baseline and review history.

### 4. Publication gate

For a final publication workflow, deliberately set `DFFP_RUN_PURPOSE=publication`, freeze the actual manuscript, produce a clean strict extraction with the appropriate versioned pipeline, initialize its review workspace and complete the required review.

Only after the source is genuinely frozen and its identifier has been checked, record that state using the real DOI (the string below is a placeholder):

```powershell
python run_review.py source-state .\review_final `
  --frozen `
  --identifier-checked `
  --source-doi "10.xxxx/final-article-doi"

python run_review.py gate .\review_final
```

The gate blocks publication when required conditions are unmet, including validation findings, unresolved review requirements, draft source state or unchecked identifiers. A test run is not eligible. Never change a draft's status merely to pass the gate.

After the gate passes, publish using the intended stable filename:

```powershell
python run_review.py publish .\review_final `
  --output .\publication\PHASE_DFFP_application_matrix.json
```

Use the appropriate name for your own dataset. The PHASE filename is an example, not a universal pipeline default. The release's draft-derived PHASE demonstration is distinct from a final gated publication record.

## Deterministic revalidation

To rerun normalization and validation after a deterministic code correction, retain the original matrix and its matching extraction manifest. This avoids another LLM extraction call:

```powershell
python revalidate_output.py `
  ".\old-output\application_matrix.unvalidated.json" `
  --manifest ".\old-output\extraction_manifest.json" `
  --output-dir ".\outputs\revalidated" `
  --strict
```

The revalidation manifest records input hashes and `llm_api_called=false`. Clean runs emit the validated matrix and supporting schema, workbook, HTML and RO-Crate descriptor. Revalidation is not a substitute for human scientific review.

## Testing and troubleshooting

Run the automated tests that do not require Docling/model downloads:

```bash
pytest -q
```

The v3.5.3 change notes report 140 passing tests for the release candidate on Windows/Python 3.12. This is a historical release result, not a new test execution or an independent scientific accuracy benchmark.

For controlled evaluation, keep PDF, model, schema and prompt versions fixed as appropriate; retain each source package and extraction manifest. Compare Markdown-only, no-recovery and structured-recovery variants explicitly. Do not overwrite prompts that were used for reported scientific results.

### Troubleshooting

- **Stale `.env`:** use the release-aligned values above (`extraction_v12`, `repair_v4`, `fairagro-dffp-v3.5.2`, `system_v2`) rather than historical v3.2.x settings. Prompt preflight checks run before costly ingestion; restart Streamlit after environment changes.
- **Interrupted ingestion:** if `docling/document.docling.json` exists, rerun without selecting **Rebuild existing source package** so that completed conversion can be reused. Structured visual recovery is also cached by asset hash and prompt version. Rebuild only when intentional.
- **pandas compatibility:** the ingestion compatibility helper uses `DataFrame.map()` where available, with a fallback for older pandas versions. Non-fatal warnings are distinct from an actual traceback.
- **Structured Outputs SDK:** the preferred SDK path uses `client.responses.parse(..., text_format=FAIRagroApplicationDataFitnessModel)` with a compatible `responses.create` fallback. If the required SDK interface is missing, check the installed dependencies and upgrade the OpenAI SDK in the virtual environment if appropriate.
- **Strict failure:** inspect the validation report and unvalidated matrix; retain the manifest. Use deterministic revalidation if the issue was corrected in the deterministic layer. Do not manually rename an invalid output as validated.

### Source repository hygiene

Do not distribute credentials, caches or unapproved generated research artifacts. Generated directories include `scientific_source_packages/`, `outputs/`, `archive_pre_v*/`, `__pycache__/` and `.pytest_cache/`. Retain source packages separately where necessary for provenance and reproducibility, subject to access and licensing restrictions. The curated PHASE example is an intentional public demonstration.

### Development history

Detailed changes are maintained in the repository rather than repeated in the main README. Historical documents describe historical configurations, not the active v1.2.0 defaults.

| Pipeline series | Detailed notes |
| --- | --- |
| v3.2 | [3.2](V3_2_CHANGES.md), [3.2.1](V3_2_1_CHANGES.md), [3.2.2](V3_2_2_CHANGES.md), [3.2.3](V3_2_3_CHANGES.md), [3.2.4](V3_2_4_CHANGES.md), [3.2.5](V3_2_5_CHANGES.md), [3.2.6](V3_2_6_CHANGES.md), [3.2.7](V3_2_7_CHANGES.md), [3.2.8](V3_2_8_CHANGES.md) |
| v3.3 | [3.3.0](V3_3_0_CHANGES.md), [3.3.1](V3_3_1_CHANGES.md), [3.3.2](V3_3_2_CHANGES.md) |
| v3.4 | [3.4.0](V3_4_0_CHANGES.md), [3.4.1](V3_4_1_CHANGES.md) |
| v3.5 | [3.5.0](V3_5_0_CHANGES.md), [3.5.1](V3_5_1_CHANGES.md), [3.5.2](V3_5_2_CHANGES.md), [3.5.3](V3_5_3_CHANGES.md) |

See also [CHANGELOG.md](CHANGELOG.md).

## FAIRagro research context

Within the broader **FAIRagro Data Quality & Fitness-for-Purpose** research activities at JKI, complementary contributions address different aspects of quality-aware research data reuse:

| Contribution | Role |
| --- | --- |
| DFFP Application Matrix | Document-driven evidence extraction, formalization, review and application-specific quality documentation |
| Retrospective metadata enrichment | Practical application of DFFP-AM to existing published datasets |
| DQ Ontology Builder | Assisted construction and curation of semantic data-quality knowledge |
| DQ Ontology | Formal representation of quality concepts and relationships |
| Standardized quality indicators and spatial uncertainty | Quantitative evidence and spatial variability in uncertainty |
| PHASE / PhenoPhaseR | Scientific demonstration and integration |
| FAIR Digital Research Objects | Interoperable packaging, linkage and reuse of research resources |

These are complementary research activities and directions for integration, not a claim that all components already form a single operational service. DFFP-AM provides structured evidence that can support future ontology-based interoperability and quality-aware discovery.

## Citation, license and acknowledgements

### Citation

For scientific reproducibility, cite the particular archived release used:

> Hedayat Mahmoudi, M. (2026). *DFFP Application Matrix (Version v1.2.0)* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.22236818

- [Version-specific DOI](https://doi.org/10.5281/zenodo.22236818)
- [Concept DOI (all archived versions)](https://doi.org/10.5281/zenodo.19693641)
- [Public release repository](https://github.com/MahdiHedayatMahmoudi/dffp-application-matrix)

When citing or reporting results, record the implementation, schema, prompt and model versions alongside the software DOI. The original source documents and datasets should also be cited as appropriate.

### License

The software is distributed under the [MIT License](LICENSE). Third-party scientific documents and datasets retain their respective access conditions and licenses.

### Institutional affiliation and funding

Developed at the **Julius Kühn Institute (JKI), Federal Research Centre for Cultivated Plants, Germany**, within **FAIRagro**, a consortium of the German National Research Data Infrastructure (NFDI), Task Area 3, Measure 3.3.

FAIRagro is funded by the German Research Foundation (Deutsche Forschungsgemeinschaft, DFG), project number **501899475**.

- [Julius Kühn Institute](https://www.julius-kuehn.de/en/)
- [FAIRagro](https://fairagro.net/en/)
- [FAIRagro Data Quality Services](https://fairagro.net/en/services/data-quality-services/)
- [FAIRagro GitHub organization](https://github.com/fairagro)
