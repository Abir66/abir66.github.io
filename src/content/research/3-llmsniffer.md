---
title: 'LLMSniffer: Detecting LLM-Generated Code'
context: 'Course Project, Machine Learning Sessional, BUET'
time_period: 'Aug 2024 – Nov 2024'
status: 'Preprint on arXiv'
links:
    - label: 'arXiv'
      url: 'https://arxiv.org/abs/2604.16058'
    - label: 'Demo'
      url: 'https://huggingface.co/spaces/Abir66/LLMSniffer'
---

A classifier that tells whether a piece of code was written by a person or by an LLM.

- Fine-tuned GraphCodeBERT in two stages: supervised contrastive learning to pull human and LLM-written code apart in embedding space, then an MLP classifier on comment-stripped code.
- Improved accuracy over prior work from 70% to 78% on the GPTSniffer dataset and from 91% to 94.65% on Whodunit.
