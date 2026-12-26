# Methodology

## Problem Definition

Public institutions may maintain data in heterogeneous formats and use inconsistent naming conventions, making integration and consolidated analysis difficult.

This project explores a configuration-driven approach to interoperability in environments with limited digital infrastructure.

## Objective

To develop and evaluate a modular framework capable of integrating heterogeneous public budget datasets into a unified data model while preserving source traceability.

## Proposed Approach

The framework was developed incrementally using a modular ETL architecture.

Source-specific mappings were separated from transformation logic to reduce the need for code modifications when integrating datasets with different structures.

## Synthetic Dataset Design

Three synthetic data sources were used to represent different public institutions.

| Institution | Format | Records |
|---|---|---:|
| Ministry of Education | CSV | 6 |
| Municipal Government | Excel | 4 |
| Ministry of Finance | SQLite | 4 |

The datasets contain different field names, structural conventions and intentionally invalid or incomplete records.

## Evaluation Criteria

The prototype was evaluated according to the following criteria:

- Compatibility with heterogeneous data formats.
- Successful transformation into a unified schema.
- Detection and traceability of invalid records.
- Rule-based data quality assessment.
- Persistent storage and duplicate prevention.
- Functional reproducibility of synthetic datasets.

## Experimental Procedure

1. Generate the synthetic Excel and SQLite datasets.
2. Extract records from the three data sources.
3. Apply the corresponding YAML mappings.
4. Transform, validate and assess record quality.
5. Store accepted records and rejection events.
6. Repeat the integration to evaluate duplicate prevention.
7. Execute automated integration and reproducibility tests.

## Limitations

The evaluation uses a small synthetic dataset and focuses exclusively on the budget domain.

The results demonstrate functional interoperability under controlled conditions. They do not establish production readiness, large-scale performance or effectiveness in real governmental environments.