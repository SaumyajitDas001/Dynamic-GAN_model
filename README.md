# Dynamic GAN Malware Dataset Utilities

Utilities for building a combined dynamic malware analysis dataset from several local archives. The current script normalizes metadata and dynamic-analysis records from AndMal2020, CAPE, CICMalDroid2020, MalAPI2019, MalBehavD-V1, and API-call sequence datasets into CSV and JSONL outputs.

## Repository Contents

```text
.
├── combine_dynamic_malware.py
├── combined_dynamic_malware/
│   ├── README.md
│   └── summary.json
├── .gitignore
├── LICENSE
└── requirements.txt
```

Generated dataset exports are intentionally not tracked because the JSONL output can exceed GitHub file-size limits. Regenerate them locally from the source archives.

## Requirements

- Python 3.10+
- Local source archives arranged under `data/archives`

The combiner uses only Python standard-library modules, so no third-party packages are required.

## Expected Input Layout

Place the source archives in this structure:

```text
data/archives/
├── AndMal2020/dynamic/AndMal2020-Dynamic-BeforeAndAfterReboot.zip
├── cape/public_labels.csv
├── cape/public_small_reports.zip
├── cicmaldroid2020/CSV.zip
├── MalwareAnalysisDatasetsAPICallSequences/archive.zip
├── MalAPI2019/Mal-API-2019.zip
└── MalBehavD-V1/MalBehavD-V1-dataset.csv
```

Missing datasets are skipped, which makes it possible to build from a partial archive collection.

## Usage

Build the malware-only combined dataset:

```bash
python combine_dynamic_malware.py
```

Include benign rows from mixed datasets:

```bash
python combine_dynamic_malware.py --include-benign
```

Use custom paths:

```bash
python combine_dynamic_malware.py --archive-root path/to/archives --out-dir path/to/output
```

Default outputs are written to:

```text
data/processed/combined_dynamic_malware/
├── combined_dynamic_malware.csv
├── combined_dynamic_malware.jsonl
└── summary.json
```

## Output Schema

The CSV contains the portable metadata columns:

- `combined_id`
- `source_dataset`
- `source_file`
- `row_index`
- `sample_id`
- `label`
- `label_name`
- `family`
- `malware_type`
- `phase`
- `modality`
- `feature_format`
- `feature_count`
- `sequence_length`

The JSONL output keeps source-specific fields such as feature vectors, API-call sequences, and CAPE report archive/member pointers.

## Current Local Build

The checked-in summary reports a malware-only local build with 176,800 rows. See `combined_dynamic_malware/summary.json` for dataset and family counts.

## Notes

- Source archives and generated outputs are ignored by Git to avoid committing large or licensed datasets.
- If you need to publish dataset artifacts, use GitHub Releases, Zenodo, Kaggle, Hugging Face Datasets, or Git LFS depending on licensing and size.
- Review each source dataset license before redistributing generated data.
