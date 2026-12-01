# EvalBench 2.0 — Final Experiment Report

## 1. Project Overview

EvalBench is an LLM evaluation and benchmarking platform designed
to assess generated answers using reference answers, accepted-answer
matching, required-concept coverage, and human-reviewed correctness labels.

EvalBench 2.0 expands the original 20-question benchmark into a
100-question benchmark with controlled development, validation,
and held-out test splits.

## 2. Dataset

- Total questions: 100
- Categories: 5
- Questions per category: 20
- Development: 60
- Validation: 20
- Held-out test: 20
- Model: Qwen/Qwen2.5-0.5B-Instruct

The five categories are General Knowledge, Mathematics, Science,
Programming, and Logical Reasoning.

## 3. Experimental Methodology

The benchmark was divided into three independent splits.

1. Development data was used to compare evaluator configurations.
2. Validation data was used to assess the selected configuration
   without changing its threshold.
3. The held-out test set was evaluated once after the evaluator was locked.

The selected evaluator uses:

- Accepted-answer phrase matching, OR
- Required-concept coverage of at least 0.60.

The threshold was selected using development results and retained
for validation and held-out testing.

## 4. Final Results

| Split | Questions | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| Development | 60 | 90.00% | 92.86% | 92.86% | 92.86% |
| Validation | 20 | 100.00% | 100.00% | 100.00% | 100.00% |
| Held-out Test | 20 | 90.00% | 92.31% | 92.31% | 92.31% |
| Combined | 100 | 92.00% | 94.29% | 94.29% | 94.29% |

### Combined confusion matrix

| | Predicted Correct | Predicted Not Correct |
|---|---:|---:|
| Actually Correct | 66 | 4 |
| Actually Not Correct | 4 | 26 |

## 5. Held-out Test Findings

The held-out test achieved:

- Accuracy: 90%
- Precision: 92.31%
- Recall: 92.31%
- F1-score: 92.31%

Two notable evaluator errors were identified:

1. EB2-094: The response was incomplete but accepted-answer phrase
   matching detected the correct phrase before the response was truncated.
2. EB2-072: The response correctly supplied the Python comment symbol
   '#', but normalization removed the special character and caused a
   false negative.

These examples demonstrate limitations of lexical matching.

## 6. Human Review and Label Provenance

The response labels were produced through assistant-assisted review
of the generated answers. They should not be described as independent
expert annotations or an independently adjudicated gold standard.

The development, validation and test reviews were conducted separately.
The test labels were not used to tune the evaluator.

## 7. Limitations

- The benchmark contains only 100 questions.
- Only one small language model was evaluated.
- The evaluator relies on lexical phrase and concept matching.
- Special symbols, numerical formatting, and response truncation can
  create matching errors.
- Assistant-assisted labels may contain annotation bias.
- The 20-question validation and test samples have limited statistical
  power.
- Results should not be generalized to all LLMs or domains.

## 8. Future Improvements

- Add robust numerical and mathematical equivalence checking.
- Add programming-symbol-aware matching.
- Detect incomplete and truncated answers explicitly.
- Expand the benchmark across models and difficulty levels.
- Introduce independent human annotation and adjudication.
- Compare lexical evaluation against semantic and model-based judges.
- Report confidence intervals on larger evaluation sets.

## 9. Conclusion

EvalBench 2.0 demonstrates a reproducible benchmark workflow with
development-based evaluator selection, a locked validation stage,
and a held-out test evaluation.

The selected heuristic evaluator achieved 90% accuracy on the
held-out test set. The error analysis also identifies concrete
weaknesses that can guide future improvements.

The results are promising but should be interpreted in light of
the benchmark size, evaluator design, and human-label provenance.
