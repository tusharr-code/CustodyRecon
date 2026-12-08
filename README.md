# Custody Reconciliation Project

**Author:** Tushar Dayanand Ramugade  
**Portfolio focus:** Investment operations · custody reconciliation · data mapping · exception management

## Overview
The project involved setting up custody data feeds for position and cash reconciliation, configuring matching rules in a reconciliation platform (TLM/TLP), and creating field-mapping rules to align source data with the target reconciliation model. The work supported end-to-end setup and implementation.

## Documented contributions
- Set up custody data feeds for position and cash data to flow into the reconciliation platform.
- Configured reconciliation rules at TLM/TLP level to support matching and break identification.
- Created mapping rules to align data fields across source and reconciliation systems.
- Contributed to end-to-end project execution from setup through implementation.

## Tools and evidence boundaries
| Tool | Evidence-safe description |
|---|---|
| Excel | Designed Excel-based reconciliation templates and process automation; resume reports effort reduction equivalent to 2 FTEs. |
| TLM/TLP | Configured reconciliation rules and mapping rules in the custody-reconciliation project. |
| Bloomberg | Used for security identifier, terms and pricing validation in role experience; not specifically attributed to this project. |
| Alteryx | Alteryx for Financial Services certification is documented. Project deployment is not established; do not claim it without confirmation. |

## Quantifying the 2-FTE result
The resume states that Excel-based templates and process automation reduced manual reconciliation effort by the equivalent of **2 FTEs**. It does not state baseline hours, post-change hours, measurement period, team size or financial value.

Illustrative conversion only:
- Assumption: 1,800 productive hours per FTE per year.
- Capacity equivalent: 2 × 1,800 = **3,600 hours/year**.
- Monthly equivalent: 3,600 ÷ 12 = **300 hours/month**.

The 1,800-hour assumption is illustrative, not a verified employer standard. This is capacity released/avoided, not automatically payroll savings. Use `Savings_Model` in the workbook to replace assumptions with validated evidence. Do not publish a currency saving without approved hourly cost and realized-benefit evidence.

## Reproducible workbook
Use `Custody_Reconciliation_Reproducible_Template.xlsx`:
- `Custody_Data` and `Internal_Books` contain synthetic sample rows.
- `Matching_Exercise` demonstrates a union-of-keys comparison and classifies matches, breaks and missing-side records.
- `Run_Metrics` calculates basic counts and match rate.
- `Savings_Model` provides a transparent framework for validating the FTE-equivalent claim.

Demo key: `as_of_date + account_id + security_id + record_type`. Production keys, tolerances and exception rules require formal approval.

## Public disclosure
This is an anonymized case study based on professional experience. All sample records and calculations are synthetic or illustrative. No client names, account identifiers, production records, proprietary screenshots, licensed Bloomberg data or confidential configuration values are included.

## Files
- `Custody_Reconciliation_Case_Study.pdf`
- `Custody_Reconciliation_Portfolio_Deck.pptx`
- `Custody_Reconciliation_Reproducible_Template.xlsx`

## Suggested tags
`#InvestmentOperations` `#FundAccounting` `#Reconciliation` `#CustodyOperations` `#DataQuality` `#ExcelAutomation` `#FinancialServices`
