# Project Structure

```
Data-Quality-Dashboard-/
├── .gitignore
├── .streamlit/
│   └── config.toml
├── app.py
├── LICENSE
├── pyproject.toml
├── README.md
├── requirements.txt
├── data/
│   ├── kaggle_anomaly_ground_truth.csv
│   ├── kaggle_anomaly_test_set.csv
│   ├── kaggle_batch_data.csv
│   ├── kaggle_cleaned_data.csv
│   ├── kaggle_incremental_data.csv
│   ├── kaggle_original_data.csv
│   └── rule_equivalent_baseline.xlsx
├── data_quality/
│   ├── __init__.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── server.py
│   ├── config/
│   │   ├── __init__.py
│   │   ├── loader.py
│   │   └── rules.yaml
│   ├── contracts/
│   │   ├── __init__.py
│   │   ├── derived.py
│   │   └── raw.py
│   ├── engine/
│   │   ├── __init__.py
│   │   ├── cross_record_rules.py
│   │   ├── findings.py
│   │   ├── record_rules.py
│   │   ├── rules.py
│   │   └── validator.py
│   ├── evaluation/
│   │   ├── __init__.py
│   │   ├── latency.py
│   │   └── sensitivity.py
│   ├── fixtures/
│   │   ├── __init__.py
│   │   └── builder.py
│   ├── legacy/
│   │   ├── __init__.py
│   │   ├── baseline.py
│   │   ├── contract.py
│   │   ├── engine.py
│   │   ├── fixtures.py
│   │   ├── pipeline.py
│   │   └── profiling.py
│   ├── pipeline/
│   │   ├── __init__.py
│   │   ├── quality.py
│   │   └── runner.py
│   ├── preprocess/
│   │   ├── __init__.py
│   │   ├── clean.py
│   │   ├── data_prep_log.py
│   │   └── download.py
│   └── reporting/
│       ├── __init__.py
│       ├── evaluation.py
│       ├── figures.py
│       ├── impact.py
│       ├── metrics.py
│       ├── report.py
│       └── run_pipeline.py
└── tests/
    ├── .gitkeep
    ├── conftest.py
    ├── test_api.py
    ├── test_engine.py
    ├── test_evaluation.py
    ├── test_hygiene.py
    ├── test_legacy_contract.py
    ├── test_legacy_engine.py
    ├── test_legacy_pipeline.py
    └── test_preprocess.py
```

## Directory Descriptions

- **data/** - Kaggle dataset files and test data
- **data_quality/api/** - Flask API server for live validation
- **data_quality/config/** - Configuration loader and rule definitions
- **data_quality/contracts/** - Data contract specifications (raw and derived)
- **data_quality/engine/** - Validation engine with 14 rules (R1-R14)
- **data_quality/evaluation/** - Performance evaluation metrics
- **data_quality/fixtures/** - Controlled defect injection for testing
- **data_quality/legacy/** - Superseded single-tier implementation (kept as baseline)
- **data_quality/pipeline/** - Batch and incremental orchestration, dimension scoring
- **data_quality/preprocess/** - Data download and cleaning utilities
- **data_quality/reporting/** - Evidence generation, figures, and documentation
- **tests/** - Comprehensive test suite for all components
