# CrossBorder Campus — AI Life Assistant for International Students

CrossBorder Campus is an AI life assistant for international students living between two cities, like Singapore and China. Built by [Valeria Liu](https://github.com/lilfizz22) ([@Valeria0520aaa](https://x.com/Valeria0520aaa)), a Communication Engineering student at the National University of Singapore.

**Demo video:** https://youtu.be/cbdoBlP62pI

## Problem
International students juggle two currencies, two timelines, visa deadlines, and budgets in SGD and CNY. Exchange rates move daily, and important dates like return flights, visa expiry, and scholarship deadlines are easy to miss.

## Solution
A boarding-pass style app that shows your Singapore → China → Singapore journey, live SGD to CNY rates, budget tracking, and AI budget advice in one place.

## Features
- Dual-city timeline with countdowns
- Live FX converter with DBS Remit cashback calculation
- Expense tracking in SGD and CNY
- AI Budget Coach that gives structured saving tips from your anonymised totals
- Reminders and checklists for return and re-entry
- Demo Mode that switches all data to fictional demo data for privacy

## AI Implementation
- AI Budget Coach uses a large language model to analyse anonymised monthly totals and give personalised saving advice
- Live FX data from ExchangeRate-API
- Rule-based reminders for deadlines

## Roadmap
- Stronger reasoning and tool use in the AI Budget Coach (evaluating the Grok API for bilingual Chinese/English advice quality, latency, and tool-calling reliability)
- Agent workflows that proactively flag deadline and FX opportunities instead of only reacting
- More corridors beyond Singapore ↔ China

## Demo
Live demo is available in Muse as a fullstack app. Screenshots are in the Devpost submission; see the demo video above.

## Tech
TypeScript, React, hosted web app with server-side AI reasoning.

Built for SLAY HACKS 2026.
