# EvalBench 2.0

EvalBench 2.0 is a 100-question benchmark for evaluating LLM-generated
answers using accepted-answer matching and required-concept coverage.

## Dataset

- 100 questions
- Five categories, 20 questions per category
- Development: 60 questions
- Validation: 20 questions
- Held-out test: 20 questions

## Selected evaluator

A response is classified as correct when:

- An accepted answer phrase is detected, OR
- Required-concept coverage is at least 0.60.

The threshold was selected on development data and locked before
validation and held-out test evaluation.

## Results

| Split | Questions | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| Development | 60 | 90.00% | 92.86% | 92.86% | 92.86% |
| Validation | 20 | 100.00% | 100.00% | 100.00% | 100.00% |
| Held-out Test | 20 | 90.00% | 92.31% | 92.31% | 92.31% |
| Combined | 100 | 92.00% | 94.29% | 94.29% | 94.29% |

## Important limitations

- Human labels were assistant-assisted, not independently adjudicated.
- The benchmark contains only 100 questions.
- The evaluator is a lexical heuristic, not a complete semantic judge.
- Special symbols and incomplete responses can cause matching errors.
- Results are based on one model and should not be generalized to all LLMs.

See [FINAL_REPORT.md](FINAL_REPORT.md) for the complete methodology,
results, error analysis and limitations.

## Files

- `dataset_master.csv`: complete benchmark with split assignments
- `development.csv`, `validation.csv`, `test.csv`: split datasets
- `model_responses.csv`: generated and reused model responses
- `*_human_review.csv`: human-review labels
- `*_predictions.csv`: evaluator predictions
- `*_metrics.csv`: split-level metrics
- `final_metrics_summary.csv`: consolidated metrics
- `SHA256SUMS.txt`: file integrity checksums
