---
title: Towards an AI co-scientist
year: 2025
authors:
  - Juraj Gottweis
  - Wei-Hung Weng
  - Alexander Daryin
  - Tao Tu
  - Anil Palepu
  - Petar Sermanet
  - Sara Ghassemi
  - Khaled Saab
  - Wei-Ting Chen
  - Vivek Natarajan
  - Yossi Matias
  - Joelle Barral
  - Tris Warkentin
  - Aakanksha Chowdhery
  - Shravya Shetty
  - David Fleet
  - Pushmeet Kohli
  - Raia Hadsell
  - Demis Hassabis
  - Quoc Le
  - Alan Karthikesalingam
journal: arXiv
tags:
  - AI-for-science
  - multi-agent
  - hypothesis-generation
  - LLM
  - scientific-discovery
status: to-read
url: https://arxiv.org/abs/2502.18864
date_read:
file: [[Sources/Papers/2025_google_ai-coscientist.pdf]]
---

## Summary

Google's AI Co-Scientist is a multi-agent AI system built on Gemini, designed to assist scientists in generating novel hypotheses and research directions. It frames scientific discovery as a tournament-style reasoning process: agents propose, debate, and refine hypotheses iteratively, with a meta-agent orchestrating the process. The system was evaluated on several biomedical tasks and generated hypotheses that were validated by wet-lab experiments.

## Contributions

- Multi-agent architecture where specialized sub-agents (generation, reflection, ranking, evolution, meta-review) collaborate on scientific tasks
- Tournament-based hypothesis selection using Elo-style ranking
- Demonstrated closed-loop scientific discovery: AI-proposed hypotheses verified in real lab experiments
- Showed superhuman performance on some biomedicine reasoning benchmarks

## Method

- Built on Gemini 1.5 / 2.0
- Agent roles: Generation Agent, Reflection Agent, Ranking Agent, Evolution Agent, Proximity Agent, Meta-review Agent
- Scientist provides a research goal in natural language; agents iterate over many rounds producing and refining hypotheses
- Hypotheses are ranked via pairwise tournaments (inspired by ELO)
- Context grounding via literature retrieval

## Results & Findings

- Validated novel drug repurposing candidates for AML (acute myeloid leukemia)
- Proposed new targets related to liver fibrosis, confirmed by biologists
- Won 56% of pairwise comparisons against expert-generated hypotheses on some tasks

## Strengths

- Closed-loop validation is a strong proof-of-concept
- Tournament ranking is an elegant way to handle hypothesis quality without a single oracle
- Multi-agent debate as a quality filter is well-motivated

## Weaknesses / Limitations

- Biomedical focus — unclear how well it generalises to other scientific domains
- Evaluation is hard: human expert panels are small; lab validation is limited to a few tasks
- Computational cost of many-round tournaments not fully analyzed
- Risk of plausible-sounding but ultimately wrong hypotheses ("hallucinated science")

## My Take

## Questions & Open Problems

- How does this compare to simpler retrieve-and-reason baselines?
- What's the false-positive rate of the validated hypotheses?
- Does the tournament ranking actually correlate with downstream experimental success?

## Related Papers

- [[2023_openai_gpt4]] 
- 
