# CrossBorder Campus - SLAY HACKS 2026 Submission

**Project:** CrossBorder Campus - AI Life Assistant for International Students  
**Hackathon:** SLAY HACKS 2026 - https://slayy-hacks.devpost.com/  
**Repository:** https://github.com/lilfizz22/crossborder-campus  
**Team:** lilfizz22 (individual, first-time hackathon participant)

## 1. Project Name and Overview
CrossBorder Campus is an AI life assistant for international students living between two cities, for example Singapore and China. It shows a boarding-pass style journey, live SGD to CNY rates, budget tracking, and AI budget advice in one place.

## 2. Problem and Solution
**Problem:** International students juggle two currencies, two timelines, visa deadlines, and budgets in SGD and CNY. Exchange rates move daily, and important dates like return flights, visa expiry, and deadlines are easy to miss.

**Solution:** A single app with a dual-city timeline with countdowns, a live FX converter with remittance cashback calculation, expense tracking in SGD and CNY, AI budget advice, and reminders and checklists for return and re-entry.

**Who it helps:** International students, especially first-year students living between two countries.

## 3. AI Implementation
- **AI Budget Coach (full app):** A large language model analyses anonymised monthly totals and returns structured saving advice (headline, summary, 3 tips, one action for today). Only anonymised aggregates are sent, no personal identifiers.
- **AI Budget Coach (this repository):** A local rule-based demo of the same logic and output structure, with three preset scenarios in Demo Mode. Nothing is uploaded.
- **Live FX data:** ExchangeRate-API for real-time SGD to CNY rates, with an offline fallback.
- **Rule-based reminders:** Deadline and checklist logic for return and re-entry.

## 4. Working Demo
Demo video: https://youtu.be/cbdoBlP62pI

To run this repository's static version, open `index.html` in a browser. Enable Demo Mode to see fictional demo data for student Lin Xiaoman, then try the Overview, AI Coach, FX, Expenses and Checklist tabs. The full app is a TypeScript/React fullstack version built in Muse.

## 5. Screenshots
The Devpost gallery screenshots, all captured in Demo Mode with fictional data, show:
- Overview - boarding-pass timeline and budget ring
- AI Coach - structured advice
- FX - live rate and converter
- Expenses and Checklist

## 6. Source Code
This repository. See README.md and CODE-README.md for setup.
- This repository: HTML, CSS, JavaScript, ExchangeRate-API, localStorage.
- Full app: TypeScript, React, hosted web app with server-side AI reasoning.

## 7. Project Demonstration Video
A demo video is included: https://youtu.be/cbdoBlP62pI
It walks through the Overview, AI Coach and FX tabs in Demo Mode.

## Privacy
All demo data is fictional. Demo Mode replaces all amounts, dates, expenses and todos with fictional data for student Lin Xiaoman and disables editing. No real personal financial data is included in this repository or in the submission. The static coach in this repository runs entirely locally and uploads nothing.
