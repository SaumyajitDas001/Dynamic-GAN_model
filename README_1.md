# Combined Dynamic Malware Dataset

Generated from the local archives in `data/archives` with:

```bash
python combine_dynamic_malware.py
```

Outputs:

- `combined_dynamic_malware.csv`: lightweight metadata table for browsing, filtering, and joining.
- `combined_dynamic_malware.jsonl`: full records with source-specific dynamic values where available.
- `summary.json`: row counts by dataset, label, and family/class.

The default output keeps malware rows only. To also include benign rows from mixed datasets, run:

```bash
python combine_dynamic_malware.py --include-benign
```

Important fields:

- `source_dataset`: original dataset name.
- `sample_id`: source sample/hash/id when available.
- `label` / `label_name`: normalized binary label.
- `family` / `malware_type`: source family/type/class label when available.
- `feature_values`: dynamic feature-vector values for AndMal2020 and CICMalDroid2020 rows.
- `api_sequence`: ordered API-call tokens for API-sequence rows.
- `report_archive` / `report_member`: CAPE JSON report location inside the local zip archive.

Current malware-only total: 176,800 rows.
