# Koboch (কবচ) — Pre-Disbursement Microfinance Risk & Safe-Limit Engine

**Aethermind 2026 — The National Innovation Challenge (BUCC)**  
- **Team:** Koboch  
- **Members:** S. M. Fahim Faisal Arnab, Omar Faruk  
- **Track:** Fintech & Financial Inclusion (Section 2.4)  
- **UN SDG Alignment:** SDG 8 — Target 8.3 & Target 8.10  

## Round 1 Submission Notice
In strict compliance with **Section 3.2 and Section 5.3** of the Aethermind 2026 Official Rulebook, this repository currently contains **only the static Round 1 frontend UI mockup**. No backend services, database schemas, or ML model implementations have been written or committed prior to **December 11, 2026 (12:00 PM)**.

## Overview
**Koboch** helps Microfinance Institutions (MFIs) and cooperatives in Bangladesh prevent borrower over-indebtedness and loan-stacking debt spirals before disbursement by:
1. Analyzing weekly installment (*kisti*) burden relative to net household/business surplus.
2. Recommending a **Safe Maximum Loan & Tenure Cap** instead of binary approval/rejection.
3. Surfacing explainable risk drivers (SHAP feature attribution) for officers and bilingual transparency receipts for borrowers.

## Planned Architecture (Dec 11 – Dec 20 Build Phase)
- **Frontend:** Next.js / React + Tailwind CSS
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL
- **AI / ML Engine:** LightGBM / XGBoost calibrated credit-default classifier + SHAP explainability trained on public tabular credit-risk datasets and calibrated to weekly microfinance installment ratios.

## Transparency & Third-Party Tools Disclosure (Section 7.2)
- UI styling uses Tailwind CSS (CDN for Round 1 static prototype) and Google Fonts (`Plus Jakarta Sans`, `Hind Siliguri`).
- Round 1 prototype uses simulated representative borrower scenarios for UI demonstration only.

## License
Released under the [MIT License](./LICENSE).
