# Blueprint Sanitization Log & Checklist

Before packaging `blueprints/mpower-rsvp-luma-sync.blueprint.json` for GitHub, the following private account identifiers were scrubbed from the raw Make.com export:

| Field / Pattern | Modules Affected | Action Taken |
| :--- | :--- | :--- |
| `__IMTCONN__` (Make Connection ID) | `1`, `3`, `5`, `8`, `10` | Replaced numeric connection ID with `null` |
| `restore.parameters.__IMTCONN__.label` | `1`, `3`, `5`, `8`, `10` | Removed personal name, org label, and email; replaced with `<YOUR_GOOGLE_SHEETS_CONNECTION>` |
| `spreadsheetId` | `1`, `3`, `5`, `8`, `10` | Replaced live Google Spreadsheet ID with `<YOUR_SPREADSHEET_ID>` / `/<YOUR_SPREADSHEET_ID>` |
| `sheetId` (numeric tab GID) | `8`, `10` | Replaced numeric tab GID with `<YOUR_SHEET_GID>` |

---

## Pre-Commit Security Checklist (For Future Updates)

Whenever you re-export an updated blueprint from Make.com, verify none of the following remain in the JSON before pushing:

- [ ] Personal or work email addresses inside `restore.parameters.__IMTCONN__.label`
- [ ] Hardcoded Make connection IDs (`__IMTCONN__`)
- [ ] Live Google Spreadsheet IDs or numeric Sheet GIDs
- [ ] Webhook URLs (`hook.eu1.make.com`, `hook.us1.make.com`, etc.)
- [ ] API keys, Bearer tokens, or private client contact data

> Keep raw, unsanitized exports in a local `raw_exports/` folder (already excluded via `.gitignore`).
