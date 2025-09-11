---
layout: projects
date: 2025-09-10
project-date: 2025-09-10
title: "Bullish, Bearish, or Just Meh? Fine Tuning LLMs to Beat Traditional ML at Financial Sentiment"
category: projects
description: A head-to-head benchmark of ML vs LLMs on financial news sentiment.
author: Falak Jain
---

In the volatile world of financial markets, understanding market sentiment from social media, whether **bullish, bearish, or neutral**, can make all the difference in both decision-making and algorithm design. To tackle this, I explored how **fine-tuned LLMs can outperform traditional ML models** in detecting nuanced financial sentiment.

**What I did:**

- Built and benchmarked **traditional ML models** using a variety of techniques: Bag-of-Words, Word2Vec, Doc2Vec, SBERT, and **open-source instruction-tuned LLMs** (Qwen 2.5, Gemma 2, Phi 3).
- Designed a **`Tester` class** for systematic evaluation with confusion matrices, accuracy, precision/recall, and error diagnostics.
- Fine-tuned **Qwen 2.5 7B Instruct** using QLoRA, transforming it into a domain-specific “bullish/neutral/bearish” classifier with markedly improved precision and robustness.

Curious how the models stack up? Explore the full breakdown, methodologies, and learnings in my Medium article:  
👉 [Bullish, Bearish, or Just Meh? Fine-Tuning LLMs Against Traditional ML for Financial Sentiment](https://medium.com/@falak.jain87/bullish-bearish-or-just-meh-fine-tuning-llms-to-beat-traditional-ml-at-financial-sentiment-e76f91ccc917)

My code, modeling pipelines, relevant files, and data are all available in my GitHub repo:  
👉 [wallstreet_llm](https://github.com/falakjain98/wallstreet_llm)
