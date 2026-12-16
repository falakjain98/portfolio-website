---
layout: projects
date: 2026-12-16
project-date: 2026-12-16
title: "due-diligent: Teaching My Old Stock Screener to Read 10-Ks"
category: projects
description: Rebuilding a stock screener into an LLM-powered research assistant, one tested piece at a time.
author: Falak Jain
---

A couple of years ago I built a [custom stock screener](https://github.com/falakjain98/stock-screener) that checked S&P 500 companies against the kind of rules Warren Buffett looks for in financial statements. It did its job, but it was one long script: slow, untested, and only runnable on AWS.

This fall I started rebuilding it as **[due-diligent](https://github.com/falakjain98/due-diligent)**, a research assistant that screens companies on fundamentals, reads their SEC filings with an LLM, and explains *why* a company looks the way it does, with every number traceable to a source. It's a learning project and very much a work in progress: I'm building it in weekly steps to get hands-on with how real LLM applications are built, tested and measured.

> **Research tool only. Nothing in this project or this post is investment advice.** The screener describes how companies score against fixed rules; it says nothing about whether to buy or sell anything.

### What's done so far

**1. A proper Python package, with tests that caught real bugs**

- Split the old script into small modules: fetching data, computing ratios, applying screening rules, and saving results (locally or to S3).
- The old script downloaded each company's data about 20 times. Fetching it once took a run from **over 20 seconds per ticker to about 1.4 seconds**.
- Wrote tests first for the bugs I found in my own original code, including an **inverted debt-to-equity ratio** and a capex sign error that gave every company the best rank. Each fix went in through its own pull request, with GitHub Actions running the tests on every push.

**2. An API in a container**

- A **FastAPI** service: `/tickers/{symbol}` scores one company live, and `/screen` serves the latest ranked list with an optional sector filter.
- An in-memory cache took repeat lookups from about 0.34 s to **about 0.016 s**.
- Packaged in **Docker** (slim image, pinned dependencies, non-root user), plus a short design doc covering the data source choice (yfinance vs SEC EDGAR), the rules, caching and known limitations.

**3. LLM fundamentals, measured rather than guessed**

- Gave two model providers the same job: turn one company's screening result into a 5-sentence plain-English note, for 10 companies, graded blind.
- Both were accurate, but the cheaper model was faster and **roughly 140 times cheaper per note**. The bigger model followed the format more reliably, which turned out to be easy to check in code instead. Lesson: pick the model for the task, not the leaderboard.

**4. Reading the 10-K filings**

- Pulls the latest 10-K for 10 companies from **SEC EDGAR**, and an LLM extracts fiscal year, revenue, net income, total debt, business segments, top risk factors and guidance into a validated schema.
- The model copies numbers exactly as printed; Python does the maths. Then every number is checked against the **XBRL data** filed with the same 10-K.
- Result: **44 of 49 checks matched (90%)**. Revenue, net income and fiscal year matched for all 10 companies; total debt matched for only 4 of 9, mostly because "total debt" is defined differently in different places. The whole run cost about 7 cents.

**5. The screener as LLM tools**

- An assistant answers questions like *"Which profitable tech stocks have debt-to-equity under 1?"* by calling three tools (`get_metrics`, `run_screen`, `compare`) instead of answering from memory. Every tool input is validated before it runs.
- On a fixed set of 13 questions: **12 correct and 1 partly correct, with zero numbers that didn't come from a tool**. Asked for buy or sell advice, it politely declines and explains how the company scores instead.
- The one real miss was choosing the wrong tool, and the fix was rewriting two tool descriptions, not changing the model. Tool design is prompt design.

### What I'm working on now

**Asking questions of the filings, with citations.** The 10-Ks are being split into chunks by section (Business, Risk Factors, MD&A), embedded and stored in a vector database. Search runs two ways at once, by meaning and by exact keywords, and a reranker picks the best passages. The goal: ask *"What does NVIDIA say about export controls?"* and get a short answer where every sentence cites the company, filing and section it came from, with Python checking that each citation and number is real.

### What's next

- **Evaluation:** a set of 50 to 100 questions with known answers, to measure how often the right passage is found, whether answers are correct and whether citations hold up, with error bars so I can tell a real improvement from noise.
- **Deployment:** run the API and the filings Q&A in the cloud, with tracing on every LLM call (prompt, tokens, cost, latency).
- **A research analyst agent:** screen, pick the top companies, read their filings and write a one-page cited summary for each, built once from scratch and once with a framework to compare the two.
- **Red-teaming:** try to break it myself, with prompt-injection text hidden in documents, pushes for buy or sell calls and requests for uncited numbers, then turn every attack into an automated test.

I'll keep posting as each piece lands, including what didn't work. The code, write-ups and every result so far are on GitHub:
👉 [due-diligent](https://github.com/falakjain98/due-diligent)
