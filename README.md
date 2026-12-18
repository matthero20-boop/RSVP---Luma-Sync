# MPower — RSVP ↔ Luma Sync

![Platform](https://img.shields.io/badge/Platform-Make.com-6D00CC?style=flat-square)
![Integration](https://img.shields.io/badge/Integration-Google%20Sheets-34A853?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

A Make.com automation scenario that deduplicates and reconciles event registrations between **Luma** and a master **Google Sheets** RSVP ledger (`2027 RAW RSVPs`) for **AMHM 2027 — Anchor Event RSVP**.

---

## Problem & Solution

When attendees register for **Muslim Entrepreneurship Day** via Luma and also submit the main multi-event **Anchor Event RSVP** form, duplicate entries appear in the `2027 RAW RSVPs` sheet—one native form row and one Luma-synced row (identifiable by `"- Luma"` appended to the attendee's Full Name).

This scenario automatically:
1. Watches for new native RSVP form submissions (ignoring rows already tagged with `"- Luma"`).
2. Searches the sheet for a matching Luma duplicate using a case-insensitive email match.
3. Reconciles attendance for **Muslim Entrepreneurship Day (Column C)**:
   - **Merge route:** If the native submission lists `"Not attending"` for Column C, the scenario preserves the Luma registration by updating Column C to `"1"`, then deletes the redundant Luma row.
   - **Leave Alone route:** If the native submission already specifies attendance (anything other than `"Not attending"`), the scenario keeps the native value intact and deletes the redundant Luma row.

---

## Architecture

```mermaid
flowchart TD
    M1["1. Watch New Rows<br/>(Google Sheets: 2027 RAW RSVPs)"]
    F1{"Filter: Luma FIlter<br/>Full Name (Col F) does NOT contain '- Luma'"}
    M3["3. Search Rows<br/>(Match Email Col G case-insensitive<br/>AND Full Name Col F contains '- Luma')"]
    F2{"Filter: Found dupes<br/>Total bundles > 0"}
    M6(("6. Router"))
    F3{"Route 1: Merge<br/>Col C == 'Not attending'"}
    M5["5. Update Row<br/>(Set native row Col C = '1')"]
    M8["8. Delete Row<br/>(Delete duplicate Luma row)"]
    F4{"Route 2: Leave Alone<br/>Col C != 'Not attending'"}
    M10["10. Delete Row<br/>(Delete duplicate Luma row)"]

    M1 --> F1
    F1 -->|Pass| M3
    M3 --> F2
    F2 -->|Match Found| M6
    M6 --> F3
    F3 -->|Yes| M5 --> M8
    M6 --> F4
    F4 -->|Yes| M10
```

---

## Module Breakdown

| Module ID | App / Action | Role in Workflow |
| :---: | :--- | :--- |
| **1** | `google-sheets:watchRows` | Triggers on new rows added to `2027 RAW RSVPs` (batch limit: `500`). |
| **3** | `google-sheets:filterRows` | Searches `2027 RAW RSVPs` (`A1:CZ1`, limit `1`) for an existing row where Column `G` equals the incoming email (case-insensitive) and Column `F` contains `"- Luma"`. |
| **6** | `builtin:BasicRouter` | Splits execution after the `Found dupes` filter (`__IMTLENGTH__ > 0`). |
| **5** | `google-sheets:updateRow` | **(Merge Route)** Updates Column `C` (`"2"`) to `"1"` on the new native row (`{{1.__ROW_NUMBER__}}`) when its value was `"Not attending"`. |
| **8** | `google-sheets:deleteRow` | **(Merge Route)** Deletes the matched Luma duplicate row (`{{3.__ROW_NUMBER__}}`). |
| **10** | `google-sheets:deleteRow` | **(Leave Alone Route)** Deletes the matched Luma duplicate row (`{{3.__ROW_NUMBER__}}`) without modifying the native row. |

---

## Target Sheet Schema (`2027 RAW RSVPs`)

| Column | Index | Field Name | Used in Automation |
| :---: | :---: | :--- | :---: |
| **A** | `0` | Timestamp | — |
| **B** | `1` | 🏛️ Kickoff Event (Jan 13, 2027) | — |
| **C** | `2` | 💡 Muslim Entrepreneurship Day (Jan 16, 2027) | Checked (`Not attending`) & updated (`1`) |
| **D** | `3` | 📖 Library Festival (Jan 23, 2027) | — |
| **E** | `4` | 🎤 Open Mic Night (Jan 30, 2027) | — |
| **F** | `5` | Full name | Filtered for `"- Luma"` tag |
| **G** | `6` | Email address | Case-insensitive deduplication key |
| **H–L** | `7–11` | Mobile, Organization, First AMHM?, Referral Source, Additional Interests | Preserved on native row |

---

## Quick Start

1. **Download or clone** this repository.
2. **Import the blueprint** into Make.com:
   - Go to **Scenarios** → **Create a new scenario**.
   - Click the **More (`...`)** icon in the bottom toolbar → **Import Blueprint**.
   - Select `blueprints/mpower-rsvp-luma-sync.blueprint.json` and click **Save**.
3. **Reconnect Google Sheets** on all 5 Google Sheets modules (`1`, `3`, `5`, `8`, `10`) using your own Google account connection.
4. **Re-select your Spreadsheet & Sheet** in each module (replacing the sanitized placeholders below).
5. **Run a test** with two sample rows before toggling scheduling **ON**.

For detailed instructions and test cases, see [`docs/SETUP_GUIDE.md`](docs/SETUP_GUIDE.md).

---

## Placeholders to Replace on Import

| Placeholder | Affected Modules | Description |
| :--- | :--- | :--- |
| `<YOUR_GOOGLE_SHEETS_CONNECTION>` | `1`, `3`, `5`, `8`, `10` | Your Make.com Google Sheets OAuth connection |
| `<YOUR_SPREADSHEET_ID>` | `1`, `3`, `5`, `8`, `10` | Target Google Spreadsheet ID (or select via file picker) |
| `<YOUR_SHEET_GID>` | `8`, `10` | Numeric Google Sheet tab GID for `2027 RAW RSVPs` (auto-populated when selected from dropdown) |

---

## Operational Notes & Caveats

- **Drive Source Alignment:** Modules `1`, `5`, `8`, and `10` default to `Shared with me` (`share`), while Module `3` defaults to `My Drive` (`drive`). Verify the drive location matches where your spreadsheet lives when reconnecting.
- **Exact String Matching:** The router routes depend on exact matches against `"Not attending"` in Column `C` and `"- Luma"` in Column `F`. If your form wording or Luma sync naming convention changes, update the filters on Modules `3`, `5`, and `10`.
- **Single-Match Limit:** Module `3` uses `limit: 1` (ascending). If multiple historical Luma duplicates exist for the same email, only the earliest row is removed per trigger execution.
- **Make.com Zone:** Exported from `eu1.make.com` (fully portable across US/EU Make zones).

---

## Repository Structure

```text
mpower-rsvp-luma-sync/
├── blueprints/
│   ├── mpower-rsvp-luma-sync.blueprint.json  # Sanitized Make.com scenario blueprint
│   └── README.md                             # Blueprint usage & naming conventions
├── docs/
│   ├── SETUP_GUIDE.md                        # Step-by-step import & testing guide
│   └── SANITIZATION_LOG.md                   # Record of scrubbed IDs & security checklist
├── assets/                                   # Optional scenario screenshots / diagrams
├── .gitignore
├── LICENSE
└── README.md
```

---

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.
