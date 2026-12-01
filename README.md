
# EvalBench — LLM Evaluation & Benchmarking Platform

A Python-based pilot platform for evaluating Large Language Model (LLM)
responses using multiple evaluation metrics, statistical analysis,
and error investigation.

## Overview

LLM outputs are not always easy to evaluate using exact string matching.
A response can be factually correct while using different wording from
the reference answer.

EvalBench investigates this problem by comparing five evaluation methods
on a shared benchmark dataset.

## Objectives

- Build a structured benchmark dataset.
- Generate reproducible model responses.
- Compare lexical, semantic, and rule-based evaluators.
- Measure response latency.
- Analyze evaluator errors and disagreements.
- Apply statistical methods to interpret evaluation results.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Pandas | Dataset processing and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Evaluation metrics |
| Sentence Transformers | Semantic embeddings |
| SciPy | Statistical testing |
| Hugging Face Transformers | Local LLM inference |
| Google Colab | Experiment environment |

## Model

- Model: Qwen/Qwen2.5-0.5B-Instruct
- Environment: Google Colab
- Inference: CPU-based
- Decoding: Deterministic (`do_sample=False`)

This pilot evaluates one model. It does not claim cross-model superiority.

## Benchmark Dataset

The pilot benchmark contains 20 questions across five categories.

| Category | Questions |
|---|---:|
| General Knowledge | 4 |
| Mathematics | 4 |
| Science | 4 |
| Programming | 4 |
| Logical Reasoning | 4 |
| **Total** | **20** |

The benchmark includes reference answers and expected keywords.

## Evaluation Methods

### 1. Strict Exact Match
Checks whether the normalized model response exactly matches
the reference answer.

### 2. Normalized Answer Match
Checks whether the reference answer appears as a complete phrase
within the model response.

### 3. Flexible Evaluator V2
Uses accepted answer variants, question-specific rules,
concept matching, and fallback reference matching.

### 4. Semantic Similarity
Uses sentence embeddings and cosine similarity.
The pilot semantic pass threshold is 0.65.

### 5. Strict Rule-Based V3
Uses question-specific concept requirements and stricter
rule-based checks.

## Final Pilot Results

Results are measured against 20 preliminary AI-assisted audit labels.

| Evaluator | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Flexible Evaluator V2 | 100% | 100% | 100% | 100% |
| Strict Rule-Based V3 | 100% | 100% | 100% | 100% |
| Normalized Answer Match | 80% | 100% | 77.78% | 87.5% |
| Semantic Similarity | 20% | 100% | 11.11% | 20% |
| Strict Exact Match | 10% | 0% | 0% | 0% |

**Important:** V2 and V3 were developed using this same pilot benchmark.
Their results are in-sample and should not be interpreted as independently
validated generalization performance.

## Statistical Analysis

The project includes:

- Confusion matrices
- Accuracy, precision, recall, and F1-score
- Wilson 95% confidence intervals
- Bootstrap confidence intervals
- Kruskal-Wallis category comparison
- Category-level error analysis
- Latency analysis
- Metric disagreement analysis

For both V2 and V3, the observed accuracy was 100%, with a Wilson
95% confidence interval of approximately 83.89%–100%.

## Error Analysis

Two incorrect or incomplete responses were identified:

| Question | Error Type | Description |
|---|---|---|
| Q8 | Response Truncation | The response ended before completing the sum calculation. |
| Q20 | Logical Error | The model answered Friday instead of Thursday. |

The semantic evaluator also produced numerous false negatives:
many correct responses received similarity scores below the selected
threshold.

## Project Workflow

1. Environment setup
2. Dataset creation and validation
3. Model configuration
4. Response generation
5. Evaluation metric implementation
6. Experiment execution
7. Results and visualization
8. Statistical comparison
9. Error analysis
10. Final experiment report

## Outputs

The notebook generates experiment artifacts including:

- `evalbench_dataset.csv`
- `evalbench_v2_results.csv`
- `evalbench_v3_results.csv`
- `evalbench_final_evaluator_comparison.csv`
- `evalbench_final_evaluator_predictions.csv`
- `evalbench_final_confusion_matrices.csv`
- `evalbench_accuracy_confidence_intervals.csv`
- `evalbench_final_category_analysis.csv`
- `evalbench_final_latency_analysis.csv`
- `evalbench_final_audited_dataset.csv`
- `evalbench_final_experiment_report.md`

Additional intermediate CSV files may also be present.

## Limitations

- Small pilot dataset of 20 questions.
- Only one language model evaluated.
- Preliminary AI-assisted audit labels, not independently validated
  human ground truth.
- V2 and V3 were developed and tested on the same questions.
- Question-specific rules may overfit the benchmark.
- Semantic threshold has not been calibrated on an independent dataset.
- Latency depends on the execution environment.

## Future Improvements

- Expand the benchmark to hundreds or thousands of questions.
- Introduce independently reviewed human annotations.
- Use separate development, validation, and held-out test datasets.
- Test multiple language models.
- Improve numerical, logical, negation, and truncation detection.
- Calibrate semantic similarity thresholds.
- Add inter-annotator agreement and experiment tracking.
- Build a user interface for running and comparing evaluations.

## Reproducibility

The primary experiment notebook contains the setup, dataset,
inference, evaluation, analysis, and reporting workflow.

To reproduce the experiment, use the notebook in Google Colab,
install the required dependencies, and execute the notebook cells
in order.

Model inference can take time on CPU. Existing CSV outputs and
the final report can be inspected without rerunning inference.

## Author

Developed as an independent portfolio project exploring
LLM evaluation, benchmarking, statistical analysis,
and model response quality.

---

*EvalBench is an experimental pilot platform, not a production-grade
LLM certification or factuality verification system.*


## EvalBench 2.0

The expanded 100-question benchmark, locked evaluator experiments,
held-out test results and final report are available in the
[`v2/`](v2/) directory.

**Held-out test accuracy: 90%.**
**Combined benchmark accuracy: 92%.**

See [`v2/FINAL_REPORT.md`](v2/FINAL_REPORT.md) for methodology,
metrics and limitations.
