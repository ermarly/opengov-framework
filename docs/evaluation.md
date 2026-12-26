# Experimental Evaluation

## Integration Results

The framework was evaluated using three synthetic budget datasets.

| Source | Processed | Accepted | Rejected | Acceptance rate |
|---|---:|---:|---:|---:|
| CSV | 6 | 4 | 2 | 66.67% |
| Excel | 4 | 3 | 1 | 75.00% |
| SQLite | 4 | 3 | 1 | 75.00% |
| Total | 14 | 10 | 4 | 71.43% |

The four rejected records contained intentionally invalid values.

## Data Quality

The average quality score across accepted records was 96.67%.

One accepted record received a lower score of 66.67% due to incomplete information. The remaining nine records received a score of 100% under the configured assessment rules.

## Persistence and Reprocessing

Repeated execution of the integration pipeline preserved the ten accepted records without creating duplicates.

Rejection events accumulated across executions, maintaining a historical audit trail.

## Automated Testing

A total of 109 automated tests passed, including ten multi-source integration tests and one functional reproducibility test.

The tests cover validation, transformation, quality assessment, persistence, rejection handling and duplicate prevention.

## Dashboard

![Monitoring Dashboard](imgs/Dashboard_OpenGovFramework.jpg)

![Rejection Audit Log](img/audit_log.png)

## Clean Installation Verification

The framework was cloned from its public GitHub repository and executed in a newly created Python virtual environment.

The multi-source demonstration reproduced the original integration results: 14 processed records, 10 accepted records, 4 rejected records and an average quality score of 96.67%.

Repeated execution preserved the ten accepted records while accumulating rejection events, confirming duplicate prevention and historical audit retention under the tested conditions.

## Conclusion

The results demonstrate the functional feasibility of configuration-driven integration across CSV, Excel and SQLite sources.

Further evaluation with larger datasets and real institutional data is required to assess scalability and practical applicability.