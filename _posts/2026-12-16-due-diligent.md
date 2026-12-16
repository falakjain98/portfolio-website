---
layout: projects
date: 2026-12-16
project-date: 2026-12-16
title: "due-diligent: Teaching My Old Stock Screener to Read 10-Ks"
category: projects
description: Rebuilding a stock screener into an LLM-powered research assistant, one tested piece at a time.
author: Falak Jain
---

My [custom stock screener](https://github.com/falakjain98/stock-screener) checked S&P 500 companies against the rules Warren Buffett looks for in financial statements, but it was one long, slow, untested script. I'm now rebuilding it as **due-diligent**, a research assistant that screens companies on fundamentals, reads their SEC filings with an LLM, and traces every number back to its source. It's a learning project and a work in progress, built in weekly steps.

**What's done so far:**

- Rebuilt the screener as a tested Python package with CI. Fetching each company once took a run from **over 20 seconds per ticker to about 1.4 seconds**, and the tests caught real bugs in my original code.
- Served it through a **FastAPI** API with caching, packaged in **Docker**.
- Compared two LLM providers on writing short screening notes: similar accuracy, but one was **about 140 times cheaper**.
- Extracted key facts from 10-K filings with an LLM and checked them against SEC XBRL data: **44 of 49 checks matched (90%)**.
- Turned the screener into **LLM tools**: 12 of 13 test questions answered correctly, with every number coming from a tool.

**What's next:** question answering over the filings with citations (in progress), then an evaluation set, cloud deployment with tracing, a research analyst agent, and red-teaming.

*Research tool only. Nothing in this project is investment advice.*

The full story, with what worked and what didn't, is on Medium:
👉 [due-diligent: Teaching My Old Stock Screener to Read 10-Ks](https://medium.com/@falak.jain87/due-diligent-teaching-my-old-stock-screener-to-read-10-ks-043576f44b51?postPublishedType=initial)

The code and every write-up are on GitHub:
👉 [due-diligent](https://github.com/falakjain98/due-diligent)
