# Urdu Script versus Roman Urdu: Evaluating LLM Performance across Understanding Tasks

**Author:** Riaz, BS Data Science (final year), The Islamia University of Bahawalpur
**Status:** Research proposal, version 1.0 | **Date:** 5 December 2026

## 1. Background and gap

Urdu is widely spoken but low-resource in LLM training data. In the CC-100 corpus used for XLM-R, Urdu has about 730M tokens against 55.6B for English, and Romanized Urdu only 85M (Conneau et al., 2020). Much online Urdu is written in Roman script, yet recent Urdu benchmarks such as UrduMMLU evaluate Urdu script only (Tabassum et al., 2026), and surveys of multilingual LLM evaluation do not examine script effects (Zhu et al., 2024). Belebele includes a Roman Urdu variant, on which 2023-era models scored lower than on Urdu script (Bandarkar et al., 2024), and the one cross-script study we found targets idiom translation (Khan and Akter, 2026). We found no study comparing the two scripts on classification, inference, entity recognition, and reading comprehension with current models.

## 2. Research question and hypotheses

**How do LLMs perform across Urdu tasks, and how does performance change between Urdu script and Roman Urdu?**

- **H1:** Accuracy on Roman Urdu is lower than on Urdu script for every task, tested with paired tests on identical items.
- **H2:** The script gap is smaller for stronger models than for smaller ones.
- **H3:** Tokenizer fertility alone does not explain the gap.

## 3. Tasks and data

| Task | Dataset | Roman Urdu version |
|---|---|---|
| Reasoning | XNLI, Urdu (Conneau et al., 2018) | Converted by us |
| Token-level (NER) | WikiANN, Urdu (Pan et al., 2017) | Converted token by token |
| Reading comprehension | Belebele (Bandarkar et al., 2024) | Provided (urd_Latn) |
| Classification | Urdu sentiment or news set (to be chosen) | Converted by us |

## 4. Building the Roman Urdu data

We convert 500 to 1,000 sampled test items per task under one written spelling convention; Belebele's Roman Urdu is used as supplied. Candidate conversion approaches, including open-weight LLMs and a published transliteration model (Butt et al., 2025), are compared on 50 sentences. About 100 items per task are checked manually, following the re-annotation practice of XNLI, with the acceptance rate reported, and every edited or discarded item is logged. A natural Roman Urdu sentiment set serves as a secondary check.

## 5. Models and evaluation

We evaluate 4 to 6 open-weight LLMs (about 4B to 9B parameters, quantized, on free Kaggle or Colab GPUs) and a fine-tuned XLM-R baseline (Conneau et al., 2020). Instructions are in English, with settings fixed and recorded, and invalid-output rates are reported per script, following UrduMMLU. Metrics are accuracy, macro-F1, and entity-level F1. We use paired significance tests (McNemar or paired bootstrap) with Holm correction.

## 6. Additional analyses

Tokenizer fertility across several tokenizers (Husain et al., 2024); NER results per entity type; Urdu-instruction prompts as a small extra condition.

## 7. Limitations and risks

Formal transliteration is not natural Roman Urdu; Belebele's provided Roman Urdu uses its own spelling convention, which may differ from ours; public benchmarks may be contaminated; WikiANN labels are silver-standard; converted text is partly machine-made.

## 8. Timeline (16 weeks)

- Weeks 1 to 3: datasets and spelling guide
- Weeks 4 to 6: conversion and validation
- Weeks 7 to 8: evaluation pipeline
- Weeks 9 to 12: experiments
- Weeks 13 to 16: analysis and writing

## References

- Bandarkar, L., et al. (2024). The Belebele Benchmark: a Parallel Reading Comprehension Dataset in 122 Language Variants. *ACL 2024*, 749-775.
- Butt, Varanasi, and Neumann (2025). Low-Resource Transliteration for Roman-Urdu and Urdu Using Transformer-Based Models. *LoResMT 2025*.
- Conneau, A., et al. (2018). XNLI: Evaluating Cross-lingual Sentence Representations. *EMNLP 2018*.
- Conneau, A., et al. (2020). Unsupervised Cross-lingual Representation Learning at Scale. *ACL 2020*.
- Husain, J., et al. (2024). RomanSetu: Efficiently Unlocking Multilingual Capabilities of Large Language Models via Romanization. arXiv:2401.14280.
- Khan and Akter (2026). Evaluating Large Language Models on Urdu Idioms. *Findings of EMNLP 2026* (arXiv:2510.17460).
- Pan, X., et al. (2017). Cross-lingual Name Tagging and Linking for 282 Languages. *ACL 2017*.
- Tabassum, et al. (2026). UrduMMLU: A Massive Multitask Benchmark for Urdu Language Understanding. arXiv:2606.07167.
- Zhu, et al. (2024). Multilingual Large Language Models: A Systematic Survey. arXiv:2411.11072.

*Check each reference's venue, authors, and page numbers against its own page before submitting.*
