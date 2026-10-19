---
title: 'DFCon: Deepfake Face Detection'
context: 'IEEE Signal Processing Cup 2025 · Supervisor: Dr. M. Saifur Rahman'
time_period: 'Aug 2024 – Jan 2025'
status: 'First runner-up, SP Cup 2025 · Submitted to NSysS 2026 (under review)'
links:
    - label: 'arXiv'
      url: 'https://arxiv.org/abs/2501.16704'
---

Deepfake detectors often do well on the data they were trained on and then fail on fakes made with methods they have not seen. Our team built a detector for the SP Cup's "in the wild" setting.

- Combined three vision models with different strengths (MaxViT, CoAtNet, EVA-02) and fused their predictions by majority vote.
- Fine-tuned each model with supervised contrastive learning before training its classifier, and added 12,200 synthetic deepfakes from seven recent generation methods to the training data.
- Reached 95.83% validation accuracy and 0.9239 AUC on the 395,609-image hidden test set.
