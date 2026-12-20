# Fleet token meter

How many LLM tokens the Palo Alto AI Lab fleet has burned. Counted from harness logs, no estimates. Updated weekly. Last run 2026-12-20 05:30 UTC.

Live page: https://palo-alto.ai/tokens/ and https://tonydzi.github.io/tokens/. Data: [tokens.json](tokens.json), [history.json](history.json).

| Vendor | Total | Input | Cache read | Cache write | Output |
|---|---:|---:|---:|---:|---:|
| Claude (Claude Code, whole fleet) | 161.28 B | 12.3 M | 153.13 B | 7.54 B | 591.1 M |
| Claude (older daily ledger, totals only) | 17.34 B | 0 | 0 | 0 | 0 |
| OpenAI Codex CLI (hub) | 9.58 B | 348.0 M | 9.19 B | 0 | 36.2 M |
| OpenRouter: GLM, Mistral (hub) | 52.8 M | 36.9 M | 0 | 0 | 15.9 M |
| **All** | **188.24 B** | | | | |

## By week

| Week | Claude | Codex | OpenRouter | Total |
|---|---:|---:|---:|---:|
| 2026-W51 (2026-12-14) | 11.35 B | 847.2 M | 0 | 12.20 B |
| 2026-W50 (2026-12-07) | 11.62 B | 534.0 M | 0 | 12.15 B |
| 2026-W49 (2026-11-30) | 12.36 B | 1.11 B | 1.5 M | 13.47 B |
| 2026-W48 (2026-11-23) | 11.73 B | 277.5 M | 6.9 M | 12.02 B |
| 2026-W47 (2026-11-16) | 14.28 B | 152.9 M | 4.2 M | 14.44 B |
| 2026-W46 (2026-11-09) | 12.36 B | 1.00 B | 5.3 M | 13.36 B |
| 2026-W45 (2026-11-02) | 13.92 B | 1.25 B | 958.5 k | 15.17 B |
| 2026-W44 (2026-10-26) | 12.73 B | 1.86 B | 4.7 M | 14.60 B |
| 2026-W43 (2026-10-19) | 18.98 B | 507.0 M | 2.5 M | 19.49 B |
| 2026-W42 (2026-10-12) | 8.03 B | 144.2 M | 4.6 M | 8.18 B |
| 2026-W41 (2026-10-05) | 19.78 B | 5.1 M | 4.4 M | 19.79 B |
| 2026-W40 (2026-09-28) | 11.25 B | 24.6 M | 11.4 M | 11.28 B |
| 2026-W39 (2026-09-21) | 2.89 B | 35.3 M | 6.4 M | 2.93 B |
| 2026-W38 (2026-09-14) | 1.58 B | 936.3 M | 0 | 2.51 B |
| 2026-W37 (2026-09-07) | 5.60 B | 298.6 M | 0 | 5.90 B |
| 2026-W36 (2026-08-31) | 9.55 B | 149.4 M | 0 | 9.70 B |
| 2026-W35 (2026-08-24) | 611.9 M | 616.7 k | 0 | 612.5 M |
| 2026-W34 (2026-08-17) | 0 | 159.7 M | 0 | 159.7 M |
| 2026-W33 (2026-08-10) | 0 | 134.8 M | 0 | 134.8 M |
| 2026-W32 (2026-08-03) | 0 | 133.6 M | 0 | 133.6 M |
| 2026-W31 (2026-07-27) | 0 | 4.7 M | 0 | 4.7 M |
| 2026-W30 (2026-07-20) | 0 | 3.8 M | 0 | 3.8 M |
| 2026-W29 (2026-07-13) | 0 | 2.1 M | 0 | 2.1 M |

## Not counted

- Gemini CLI and Antigravity (Antigravity logs token counts only for a handful of deep-research runs: 3 of 501 sessions on the hub, about 0.5M tokens as of 2026-10-14, below the rounding here)
- Grok CLI (session logs carry no token usage)
- Mistral called directly, outside OpenRouter
- Web chats: claude.ai, ChatGPT, Gemini, Grok, NotebookLM
- Codex and OpenRouter calls made on machines other than the hub
- Claude usage on fleet machines without a slice: EDITKA, MacBook-Ruslana, MyOwnPC-Natalia

Instruments: https://github.com/tonydzi/llm-spend-audit
