# PhishGuard AI

PhishGuard AI is a Proof of Concept phishing and social engineering detection assistant. The system analyzes emails, SMS messages, or chat messages and identifies phishing risks using feature extraction, URL/domain analysis, impersonation detection, risk scoring, and Ollama-based LLM explanation.

## Features

- Phishing and social engineering detection
- Risk score and risk level
- Detected red flags
- URL/domain analysis
- Impersonation detection
- Rule-based explanation
- Ollama-based LLM analyst explanation
- Evaluation metrics
- Confusion matrix
- CSV result export

## Dataset

The prototype was tested using a 30-message dataset containing phishing, legitimate, and ambiguous but legitimate messages.

## Evaluation Result

| Metric | Result |
|---|---:|
| Accuracy | 90.0% |
| Precision | 100.0% |
| Recall | 80.0% |
| F1-score | 88.9% |

## Environment

This project was developed using Glows AI JupyterLab with Python and Ollama.

## Files

- `PhishGuard_AI_Final_PoC_Week16.ipynb`: final PoC notebook
- `phishguard_enhanced_final_results.csv`: final analysis results
- `phishguard_enhanced_evaluation_metrics.csv`: evaluation metrics
- `phishguard_enhanced_confusion_matrix.csv`: confusion matrix
