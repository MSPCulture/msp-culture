# Tool Breach IR Workbook

An incident response workbook for MSPs, for when a tool that holds your API keys gets breached and those keys reach your PSA, RMM, documentation platform or anything else.

**Download:** [Tool_Breach_IR_Workbook_v1.1.xlsx](https://github.com/MSPCulture/msp-culture/raw/main/templates/tool-breach-ir/Tool_Breach_IR_Workbook_v1.1.xlsx)

> **Your completed copy is a map of your exposure.** Keep it somewhere restricted, never paste a key or password into it, and don't upload a filled-in copy here or in an issue.

## What's in it

| Tab | What it does |
|---|---|
| **Key Triage** | One row per API key: priority, old key status, exposure, access, misuse check, impact, owner, due date and next action. Three counts on top: old keys still live, P1 keys, customers not contacted |
| **Customer Impact** | One row per customer: risk level, impact summary, internal POC, whether they've been contacted, notice due date and next step |
| **Guide** | Working order, how to set priority and customer risk, what to check by system type, and public vendor status for the Thread and MSPbots incidents as of December 25, 2026 |
| **K01 to K12** | One tab per key, listing the records it exposed |

It's mostly dropdowns and plain fields, so you can start filling it in right away.

## How to use it

1. Save a fresh copy for each incident and put the breached tool's name in the Key Triage title.
2. Type over the EXAMPLE rows on Key Triage, Customer Impact and K01.
3. List every key the tool held, including old ones, and set a priority using the Guide.
4. Revoke the old key at the connected system first. Issuing a new one doesn't kill the old one.
5. List what each key could reach on its K tab, then work Customer Impact from Critical down.

Need more than 12 keys? Duplicate a blank K tab and add a row on Key Triage. Extend the count ranges if you go past row 18.

## Known limits

- Priority and risk are your call. Nothing calculates them for you, so have one person own the triage tab.
- Vendor status is a snapshot. Check the linked vendor pages before you act on it.
- It's general guidance, not legal advice. Have counsel and your cyber insurer weigh in on customer notices.

Works in Microsoft Excel or LibreOffice Calc. No macros, no external connections, no add-ins.

## Verify your download

| File | SHA-256 |
|---|---|
| Tool_Breach_IR_Workbook_v1.1.xlsx | `a4627f750ad170132bc20e7532318784da4392786a74a94dae8e1768afe102bf` |

## Terms of use

See [mspculture.com/terms](https://mspculture.com/terms). In short: use it, modify it and brand it for your clients. Don't resell it or republish it.

## Changelog

- **v1.1 (December 2026):** Simplified. Dropdowns and plain fields replace most of the formulas.
- **v1.0 (December 2026):** Initial release.

---

Powered by MSP Culture
