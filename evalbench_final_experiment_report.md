
# EvalBench: LLM Evaluation Platform

**Experiment type:** Pilot benchmark  
**Report date:** 2026-12-01  
**Model:** Qwen/Qwen2.5-0.5B-Instruct  
**Execution environment:** Google Colab, CPU-based inference  
**Benchmark size:** 20 questions  
**Categories:** General Knowledge, Mathematics, Science, Programming, Logical Reasoning

---

## 1. Project Overview

EvalBench is a pilot LLM evaluation platform designed to assess model responses
using multiple evaluation approaches.

The project compares strict exact matching, normalized answer matching,
flexible rule-based evaluation, semantic similarity, and strict rule-based
concept evaluation.

The objective is to investigate how different evaluation methods behave when
a model provides natural-language answers rather than reproducing reference
answers word for word.

## 2. Dataset

The benchmark contains 20 questions distributed across five categories,
with four questions per category.

The dataset includes:
- Question ID
- Category
- Difficulty
- Question
- Reference answer
- Expected keywords

All 20 responses were included in the final audit.

### Final audit distribution

| Verdict | Count |
|---|---:|
| Correct | 18 |
| Incorrect | 2 |
| Total | 20 |

The audit labels are preliminary AI-assisted review labels and have not yet
been independently validated by multiple human annotators.

## 3. Model Configuration

- Model: Qwen/Qwen2.5-0.5B-Instruct
- Inference: Local model execution in Google Colab
- Hardware: CPU
- Generation: Deterministic decoding (`do_sample=False`)
- Maximum generation length: 128 new tokens
- Recorded performance measure: Response latency

Only one model was evaluated in this experiment. Therefore, this report does
not claim cross-model performance comparisons.

## 4. Evaluation Methods

### 4.1 Strict Exact Match

Checks whether the normalized model response exactly matches the reference
answer.

### 4.2 Normalized Answer Match

Checks whether the reference answer appears as a complete phrase within the
normalized model response.

### 4.3 Flexible Evaluator V2

Uses accepted answer variants, question-specific rules, concept matching,
and fallback reference matching.

### 4.4 Semantic Similarity

Uses sentence embeddings and cosine similarity to compare the model response
with the reference answer.

The semantic pass threshold was 0.65.

### 4.5 Strict Rule-Based V3

Uses question-specific concept requirements and stricter rule-based checks.

The V2 and V3 rules were developed using this pilot benchmark. Their
performance is therefore an in-sample result, not independent validation.

## 5. Consolidated Evaluator Comparison

| Evaluator | Accuracy (%) | Precision (%) | Recall (%) | F1 Score (%) |
| --- | --- | --- | --- | --- |
| Strict Exact Match | 10.00 | 0.00 | 0.00 | 0.00 |
| Normalized Answer Match | 80.00 | 100.00 | 77.78 | 87.50 |
| Flexible Evaluator V2 | 100.00 | 100.00 | 100.00 | 100.00 |
| Semantic Similarity | 20.00 | 100.00 | 11.11 | 20.00 |
| Strict Rule-Based V3 | 100.00 | 100.00 | 100.00 | 100.00 |

### Interpretation

Flexible Evaluator V2 and Strict Rule-Based V3 achieved 100% agreement with
the preliminary audit labels on this pilot dataset.

Normalized Answer Match achieved 80% accuracy. Semantic Similarity achieved
20%, while Strict Exact Match achieved 10%.

These results demonstrate that evaluator design strongly affects the
classification of natural-language model responses.

## 6. Confusion Matrix Summary

Rows represent actual labels; columns represent evaluator predictions.

- True Negative: Incorrect response predicted as incorrect.
- False Positive: Incorrect response predicted as correct.
- False Negative: Correct response predicted as incorrect.
- True Positive: Correct response predicted as correct.

| Evaluator | True Negative | False Positive | False Negative | True Positive |
| --- | --- | --- | --- | --- |
| Strict Exact Match | 2 | 0 | 18 | 0 |
| Normalized Answer Match | 2 | 0 | 4 | 14 |
| Flexible Evaluator V2 | 2 | 0 | 0 | 18 |
| Semantic Similarity | 2 | 0 | 16 | 2 |
| Strict Rule-Based V3 | 2 | 0 | 0 | 18 |

All five evaluators identified both incorrect responses in this small
benchmark. Their main difference was how many correct responses they accepted.

## 7. Statistical Reliability

Wilson 95% confidence intervals were calculated for evaluator accuracy.

| Evaluator | Correct Decisions | Total Responses | Accuracy (%) | Wilson 95% CI Lower (%) | Wilson 95% CI Upper (%) |
| --- | --- | --- | --- | --- | --- |
| Strict Exact Match | 2 | 20 | 10.00 | 2.79 | 30.10 |
| Normalized Answer Match | 16 | 20 | 80.00 | 58.40 | 91.93 |
| Flexible Evaluator V2 | 20 | 20 | 100.00 | 83.89 | 100.00 |
| Semantic Similarity | 4 | 20 | 20.00 | 8.07 | 41.60 |
| Strict Rule-Based V3 | 20 | 20 | 100.00 | 83.89 | 100.00 |

Although V2 and V3 achieved 100% observed accuracy, their Wilson confidence
intervals extend down to approximately 83.89%. The small sample size limits
the strength of any reliability claim.

## 8. Category-Level Analysis

The following table uses all 20 final audited responses.

| category | reviewed_count | actual_correctness | semantic_pass_rate | avg_similarity | avg_latency |
| --- | --- | --- | --- | --- | --- |
| General Knowledge | 4 | 100.00 | 25.00 | 0.63 | 4.11 |
| Logical Reasoning | 4 | 75.00 | 0.00 | 0.35 | 11.78 |
| Mathematics | 4 | 75.00 | 0.00 | 0.30 | 16.78 |
| Programming | 4 | 100.00 | 0.00 | 0.39 | 8.68 |
| Science | 4 | 100.00 | 25.00 | 0.63 | 3.28 |

Category-level results are exploratory because each category contains only
four questions.

## 9. Latency Analysis

| manual_verdict | response_count | average_latency | median_latency |
| --- | --- | --- | --- |
| Correct | 18 | 8.05 | 4.15 |
| Incorrect | 2 | 16.79 | 16.79 |

Latency is reported descriptively. The number of incorrect responses is too
small to establish a reliable relationship between response time and
correctness.

## 10. Error Analysis

Two incorrect or incomplete responses were identified:

### Q8 — Response Truncation

The model correctly introduced the arithmetic-series formula and substituted
the relevant values, but the generated response ended before completing the
calculation or stating the answer, 55.

This was classified as a response truncation error rather than a mathematical
reasoning error.

### Q20 — Logical Error

The question asked for the day of the week ten days after Monday. The model
answered Friday, whereas the correct answer is Thursday.

This was classified as a logical error.

### Semantic Evaluator Failure

The semantic evaluator produced many false negatives: correct responses were
classified as incorrect because their embedding similarity fell below the
chosen threshold.

This illustrates a limitation of relying on a single embedding similarity
threshold as a correctness measure.

## 11. Key Findings

1. Strict exact matching was too restrictive for natural-language answers.
2. Normalized phrase matching improved evaluation performance.
3. Flexible and strict rule-based evaluators performed best against the
   preliminary labels on this pilot dataset.
4. Semantic similarity showed substantial false-negative behavior at the
   selected threshold.
5. Response truncation and logical reasoning errors require different
   error categories.
6. Confidence intervals highlight the uncertainty associated with a small
   benchmark.

## 12. Limitations

- Only 20 benchmark questions were evaluated.
- Only one language model was tested.
- The benchmark has four questions per category.
- Preliminary audit labels have not been independently validated.
- V2 and V3 were developed using the same dataset on which they were tested.
- Question-specific rules may overfit the pilot questions.
- The semantic threshold was not calibrated on an independent validation set.
- The composite score weights are experimental and not externally validated.
- CPU latency is environment-dependent.
- The benchmark does not yet cover complex multi-step reasoning, long-context
  tasks, adversarial prompts, or broad factuality evaluation.

## 13. Future Improvements

1. Create a larger benchmark with more diverse questions.
2. Add independently reviewed human annotations.
3. Separate training, validation, and held-out test questions for evaluator
   development.
4. Test additional language models under controlled conditions.
5. Calibrate semantic thresholds on a separate validation dataset.
6. Improve numeric, logical, negation, and incomplete-response evaluation.
7. Add evaluator agreement analysis and inter-annotator reliability.
8. Introduce automated experiment tracking and reproducible reports.

## 14. Conclusion

EvalBench demonstrates a reproducible pilot workflow for evaluating LLM
responses using multiple complementary metrics.

The experiment highlights that lexical similarity, semantic similarity,
and rule-based correctness checks can produce substantially different
judgments.

The strongest pilot results came from the flexible and strict rule-based
evaluators, but independent testing and human-validated labels are necessary
before making broader reliability claims.

The project provides a foundation for a more comprehensive LLM evaluation
and benchmarking platform.

---

**End of Report**
