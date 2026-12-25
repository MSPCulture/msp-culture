# Tool Breach IR Workbook

An incident response workbook for MSPs, for when a tool that holds your API keys gets breached and those keys reach your PSA, RMM, documentation platform or anything else.

**Download:** [Tool_Breach_IR_Workbook_v1.0.xlsx](https://github.com/MSPCulture/msp-culture/raw/main/templates/tool-breach-ir/Tool_Breach_IR_Workbook_v1.0.xlsx)

> **Your completed copy is a map of your exposure.** Keep it somewhere restricted, never paste a key or password into it, and don't upload a filled-in copy here or in an issue.

## What's in it

| Tab | What it does |
|---|---|
| **Key Triage** | One row per API key: status, exposure, access, reach, log review, persistence check, impact, owner and due date. Calculates a priority and next action for each key, with headline counts on top |
| **Customer Impact** | One row per customer: impact summary, internal POC, contact status and notice due date. Risk level and record counts roll up from the key tabs |
| **Reference** | Working order, what each dropdown choice means, what to look for by system type, and public vendor status for the Thread and MSPbots incidents as of December 25, 2026 |
| **K01 to K12** | One tab per key, listing the records it exposed, by customer |

## How to use it

1. Save a fresh copy for each incident and put the breached tool's name in the Key Triage title.
2. Overtype the rows marked EXAMPLE on Key Triage, Customer Impact, K01 and K02. They count in the totals until you do.
3. List every key the tool held, including old ones. Blank and unknown answers count as worst case.
4. Work Key Triage from P1 down. Revoke the old key at the connected system first. Issuing a new one doesn't kill the old one.
5. List what each key could reach on its K tab, then work Customer Impact from Critical down.

Customer names have to match exactly between the K tabs and Customer Impact. Mismatches are counted at the top of both.

## Known limits

- Built for 12 keys and 100 customers. Going past that means extending the formulas.
- Vendor status is a snapshot. Check the linked vendor pages before you act on it.
- It's general guidance, not legal advice. Have counsel and your cyber insurer weigh in on customer notices.

Works in Microsoft Excel or LibreOffice Calc. No macros, no external connections, no add-ins.

## Verify your download

| File | SHA-256 |
|---|---|
| Tool_Breach_IR_Workbook_v1.0.xlsx | `d157683bf3eb394c0a50f05c7deeefc619f818961aa5882304fd14c831b039df` |

## Terms of use

See [mspculture.com/terms](https://mspculture.com/terms). In short: use it, modify it and brand it for your clients. Don't resell it or republish it.

## Changelog

- **v1.0 (December 2026):** Initial release.

---

Powered by MSP Culture
