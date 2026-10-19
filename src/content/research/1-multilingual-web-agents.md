---
title: 'Multilingual Evaluation of HTML-based Web Agents'
context: 'Undergraduate Thesis, BUET · Supervisor: Dr. Rifat Shahriyar'
time_period: 'Feb 2024 – Aug 2026'
status: 'Paper submitted to NSysS 2026 (under review)'
links: []
---
Most web agent benchmarks are in English, but most of the web is not. We wanted to know whether HTML-based LLM agents get worse when the page is in another language.

- Fine-tuned XLM-RoBERTa and mT5 agents on Mind2Web tasks translated into seven languages (English, Bengali, Hindi, Spanish, Portuguese, Chinese, and Russian).
- **Offline:** built a benchmark that translates full Mind2Web pages while keeping their structure identical, so language is the only thing that changes. Even with 63% of the page's readable text rewritten, step accuracy dropped by only about 1.5 points, mostly from the text the agent types.
- **Live websites:** ran a Gemini-based agent in a real browser on localized versions of sites like Google Flights, YouTube, Wikipedia, and BBC News, 270 runs in all. About 81% of what the agent reads changed between languages, yet goal completion stayed between 88.6% and 94.3%, with no significant gap against English.
- Found that the type of task mattered more than the language: tasks that need the page content read were about 16 points harder, in every language. The main cost of other languages was tokens, up to 2.4× more on non-English pages.
