# ClearLedger — Revenue Cycle Lab

Independent educational clinical applications analyst case study using fictional patient accounts. This is **not Epic software**, an Epic certification, or an implementation connected to a hospital, clearinghouse, or payer. It is an original simulation of general hospital revenue cycle and billing operations.

## Demo
- Register a synthetic patient and encounter, then capture charges and coding.
- Validate eligibility, diagnosis, required authorization and charge amount. Work claim holds.
- Submit to a mock clearinghouse; simulate a denial and correct/resubmit, or simulate payment.
- Reconcile remittance, contractual adjustment, insurance payment and patient balance. Post patient payment and close the account.
- Manage tier-2 incident scenarios, configure scrub rules, inspect audit records and export CSV.
- Dashboard calculates metrics from 18 initial synthetic accounts; changes are saved locally in the browser.

## Architecture
Dependency-free static web app: `index.html`, `styles.css`, `app.js` and `model.js`. Pure domain operations use explicit lifecycle guards and integer-cent arithmetic. The simulated remittance applies a 20% contractual adjustment and 80% payer payment of the remaining allowed amount for insured accounts. These rates are illustrative, not real contracts.

## Validation
```sh
npm test
npm run dev
# visit http://localhost:8080
```

Test cases cover registration, authorization holds, transition guards, denial correction, remittance, payment caps, nonnegative balances, accounting invariant and incident resolution. The Configuration & QA view runs in-browser smoke checks. Reset data to replay cases.

## Analyst case study
Requirements: registration and coverage validation, configurable claims validation, exception ownership, claim submission and payment reconciliation, user training, documented workflows, and audit history.

UAT: run a valid claim, inactive coverage hold, missing authorization hold, denial correction and resubmission, reconciliation and partial payment, then incident resolution. Compare ledger totals and review account activity. Change a scrub rule and verify audit history.

Go-live plan (simulated): confirm synthetic test data, validate baseline configurations, review user walkthrough; after launch, triage incidents and capture resolution and follow-up. No real go-live or clinical operations performed.

## Constraints
No real patient or financial data, EDI files, authentication, payer integrations, multi-user backend, HIPAA compliance claim, or production Epic experience. LocalStorage is for demo convenience; never enter PHI. Revenue cycle terminology is used for educational purposes only.


Live demo: https://clearledger-rcm-lab-resnesmee.vercel.app
