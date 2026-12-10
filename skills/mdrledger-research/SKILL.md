---
name: mdrledger-research
description: Answer questions about FDA MAUDE medical device adverse event reports with the MDR Ledger tools, and report the numbers honestly. Use whenever the user asks how many MDRs or MAUDE reports a device type or product code received, which device or patient problem codes come up, how report counts compare between two periods, which manufacturers appear, or wants the recent reports for a device with links to FDA, for example for post-market surveillance, a PSUR, a trend report or a complaint review.
---

# MAUDE research with MDR Ledger

The `mdrledger` MCP server gives read-only access to MDR Ledger, which loads FDA's public MAUDE bulk files, including the monthly change files, and FDA's classification, 510(k) and PMA data. The user signs in with their own MDR Ledger account, and the tools work within that account's limits, shared with the website. This skill is about choosing the right tool and reporting what it says honestly.

## Pick the tool

- **A device described in words** ("infusion pumps", "PTCA catheter"): `search_product_codes` first. Every other tool takes three-character product codes, so resolve the code before counting. If several codes fit, name them and say which one you used.
- **How many reports, and of what kind**: `count_reports` with the product codes and a receipt period. Add filters for event type, problem codes, manufacturer text or device as the question needs. Set `compare` for "has it gone up" questions: it returns the same counts for the window before.
- **The reports themselves** ("show me the recent deaths for DQY"): `list_records` with the same filters. It returns the 10 most recently received records, each with a link to FDA's page for that report.
- **A problem described in words** ("battery failures", "fractures"): `find_problem_codes`, then pass the codes to `count_reports` or `list_records`.
- **Reading groups for one product code**: `get_triage_groups`, only when the user already ran the triage aid on the website for that exact query. It never starts a run.
- **The user's evidence packages**: `list_packages`. Packages are generated on the website or through the API, not from chat.

## Read the numbers correctly

- Two counts sit side by side. **Report records** count rows in FDA's files. **Events, summary-weighted** count a summary report as the number of events FDA says it summarises. Neither is a count of incidents or patients.
- Periods are by the date FDA **received** the report, not the event date.
- A record with several problem codes counts once in each code's row, so problem-code rows do not add up to the total.
- A shared report number is a flag on the record, not a merge: records are never deduplicated by it.
- Device match labels say how a record was tied to the device: a cited 510(k) or PMA number under the code, a brand known within the code, ambiguous, or unmatched. Unmatched records stay in every count.
- Free accounts query one product code over at most 24 months. When a query was narrowed, the answer's `plan_notes` says how; tell the user.

## Say it honestly

- Quote FDA's statement of the data's limitations whenever you give a number: MDR data is not intended to evaluate rates of adverse events, changes in event rates over time, or compare rates across devices, and a report does not show that the device caused the event.
- Never call a count a rate, an incidence trend, a signal or a safety verdict. A rise in reports received is a rise in reports received.
- Report narratives are not returned. To say what a report describes, link to FDA's page for it rather than guessing.
- Reading groups from the triage aid are provisional: present them as a reading aid, not a finding about harm or causation.

## Example answer shape

> FDA received <N> report records for product code <CODE> (<device name>) between <from> and <to>, <M> events when summary reports are weighted: <deaths>, <injuries>, <malfunctions> by event type as reported. The most frequent device problem was <term> (<code>), in <k> records. These are reports received, not incidents: FDA states MDR data is not meant to evaluate event rates or compare devices. The latest records, with FDA links: <list>.
