---
layout: projects
date: 2026-12-30
project-date: 2026-12-30
title: "My RAG System Was Hiding a Bug From Itself"
category: projects
description: Building an evaluation for question answering over SEC filings, and finding out which improvements were real.
author: Falak Jain
---

The newest piece of **[due-diligent](https://github.com/falakjain98/due-diligent)**, my learning project that turns an old stock screener into a research assistant, answers questions about companies' annual reports (10-K filings) and cites the filing and section behind every sentence. On my first 10 test questions it got 9 right and the tenth partly right. It looked done, so I built a proper evaluation to check.

**What I built:**

- **A 54-question test set** over 19 companies' latest 10-Ks. For 30 of the questions, the answer key comes from the companies' own machine-readable XBRL data, so grading is automatic.
- **Three separate measurements:** did search find the right passage, is the answer right, and does each citation actually support its sentence.
- **An AI judge** for the written answers, which I checked against my own hand grades before trusting it (92% agreement).
- **Error bars on every result** (bootstrap intervals and paired tests), plus a repeat run to see how much the numbers move by chance.

**What it found:**

- **A tokenizer bug that a strong reranker was hiding.** Keyword search couldn't match "Tesla's" to "Tesla". The fix lifted keyword-search hits from **73% to 92%**, a change the statistics say is real.
- **Smaller passages, same accuracy, 43% cheaper.** Splitting filings into 150-word passages instead of 300 kept accuracy at **93%** and cut the cost per question by 43%.
- **Most other "improvements" were noise.** With 54 questions, one question is about 2 points, so I only kept changes that held up.
- The whole evaluation (9 experiment runs) cost about **$0.55** in API calls.

*Research tool only. Nothing in this project is investment advice.*

The full story, with the numbers and what I'd do differently, is on Medium:
👉 [My RAG System Was Hiding a Bug From Itself](https://medium.com/@falak.jain87/my-rag-system-was-hiding-a-bug-from-itself-394fcaf67731)

The code, the test set and the evaluation report are on GitHub:
👉 [due-diligent](https://github.com/falakjain98/due-diligent)
