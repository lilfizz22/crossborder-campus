# CrossBorder Campus — AI Life Assistant for International Students

CrossBorder Campus is an AI life assistant for international students living between two cities, like Singapore and China. Built by [Liu Zhuocheng (Valeria)](https://github.com/lilfizz22) ([@Valeria0520aaa](https://x.com/Valeria0520aaa)), a Communication Engineering student at the National University of Singapore.

**Demo video:** https://youtu.be/cbdoBlP62pI

## Problem
International students juggle two currencies, two timelines, visa deadlines, and budgets in SGD and CNY. Exchange rates move daily, and important dates like return flights, visa expiry, and scholarship deadlines are easy to miss.

## Solution
A boarding-pass style app that shows your Singapore → China → Singapore journey, live SGD to CNY rates, budget tracking, and AI budget advice in one place.

## Features
- Dual-city timeline with countdowns
- Live FX converter with DBS Remit cashback calculation
- Expense tracking in SGD and CNY
- AI Budget Coach that gives structured saving tips from anonymised totals (server-side LLM in the full app; local rule-based demo in this repo)
- Reminders and checklists for return and re-entry
- Demo Mode that switches all data to fictional demo data for privacy

## Two versions
- **Full app (Muse):** TypeScript/React fullstack version. Its AI Budget Coach
  runs server-side LLM reasoning on anonymised monthly totals only — no personal
  identifiers are sent.
- **This repository (static code version):** a dependency-free HTML/CSS/JavaScript
  build of the same core features that runs by opening `index.html`. Its coach is
  a local rule-based demo of the same logic (try the three preset scenarios in
  Demo Mode); nothing is uploaded. Live SGD→CNY rates come from ExchangeRate-API,
  with an offline fallback. See `CODE-README.md` for run instructions.

Demo Mode uses fictional data for a sample student throughout, so the app can be
demoed and screenshotted without exposing real personal data.

## Roadmap
- Stronger reasoning and tool use in the AI Budget Coach (evaluating the Grok API for bilingual Chinese/English advice quality, latency, and tool-calling reliability)
- Agent workflows that proactively flag deadline and FX opportunities instead of only reacting
- More corridors beyond Singapore ↔ China

## Demo
Demo video: https://youtu.be/cbdoBlP62pI
To run this repository's static version, open `index.html` in a browser.
Screenshots are in the Devpost submission.

## Tech
- This repository: HTML, CSS, JavaScript, ExchangeRate-API, localStorage.
- Full app: TypeScript, React, hosted web app with server-side AI reasoning.

Built for SLAY HACKS 2026.
