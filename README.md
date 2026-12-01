# Gated Attention for Key-Value Retrieval

CSCI 267 Graduate Deep Learning Project, Fresno State. Donovan Butler.

## Question
Does gating the attention output (Qiu et al., NeurIPS 2025) improve memory retrieval in a small Transformer, compared with standard attention (Vaswani et al., 2017)?

## Setup
- Task: synthetic key-value lookup
- Model: 2-layer Transformer
- Baseline: standard scaled dot-product attention
- Modifications: 2 gated attention variants (elementwise, head-wise)
- Seeds: 3 per model

## How to run
1. Open the notebook in Colab.
2. Runtime > Change runtime type > T4 GPU.
3. Runtime > Run all.
4. Results tables and plots print at the end.

## Papers
- Vaswani et al. 2017. Attention Is All You Need.
- Qiu et al. 2025. Gated Attention for Large Language Models. NeurIPS 2025.

## Links
- Colab: https://colab.research.google.com/drive/1n_05dpOh7cKbkHy1pJ3TnFv6gtGgtviM
