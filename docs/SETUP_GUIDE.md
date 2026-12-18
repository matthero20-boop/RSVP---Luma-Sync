# Setup & Testing Guide

Follow these steps to import and validate **MPower — RSVP ↔ Luma Sync** in your Make.com workspace.

---

## 1. Prepare Your Google Sheet

Ensure your Google Sheet contains a tab named `2027 RAW RSVPs` (or update the sheet name in all modules upon import) with headers in Row 1 matching at least:

- **Column C (`2`):** Muslim Entrepreneurship Day attendance status (uses `"Not attending"` when declined, or a numeric/positive response when attending)
- **Column F (`5`):** Full name (Luma-synced rows must contain `"- Luma"`, e.g., `Jane Doe - Luma`)
- **Column G (`6`):** Email address

---

## 2. Import the Blueprint into Make.com

1. Open [Make.com](https://www.make.com/) and click **Create a new scenario**.
2. Click the **More (`...`)** button in the bottom toolbar and choose **Import Blueprint**.
3. Upload `blueprints/mpower-rsvp-luma-sync.blueprint.json` and click **Save**.

---

## 3. Reconnect Modules

Click each module below and bind your own Google Sheets connection, Spreadsheet, and Sheet tab:

1. **Module 1 (`Watch New Rows`):**
   - Select your Google connection.
   - Choose your Drive (`My Drive`, `Shared with me`, or `Shared Drives`), Spreadsheet, and `2027 RAW RSVPs` sheet.
   - Keep `Table contains headers = Yes` and `Limit = 500`.
2. **Module 3 (`Search Rows`):**
   - Select your Google connection and the same Spreadsheet & `2027 RAW RSVPs` sheet.
   - Confirm the filter checks `Column G` (`Equal to (case insensitive)`) = `{{1.6}}` **AND** `Column F` (`Contains`) = `- Luma`.
   - Confirm `Limit = 1`.
3. **Module 5 (`Update a Row` — Merge Route):**
   - Select your Google connection, Spreadsheet, and `2027 RAW RSVPs` sheet.
   - Confirm `Row number` = `{{1.__ROW_NUMBER__}}` and Column `C` (`2`) is mapped to `1`.
4. **Module 8 (`Delete a Row` — Merge Route) & Module 10 (`Delete a Row` — Leave Alone Route):**
   - Select your Google connection, Spreadsheet, and `2027 RAW RSVPs` sheet (selecting from the dropdown automatically populates the numeric Sheet GID).
   - Confirm `Row number` = `{{3.__ROW_NUMBER__}}`.

---

## 4. Validate Both Router Paths

Before turning the scenario **ON**, test both logic branches on dummy rows:

### Test Case A — Merge Route (`Col C == "Not attending"`)
1. Add an existing Luma row: `Full name = "Test User A - Luma"`, `Email = "testa@example.com"`, `Col C = "1"`.
2. Add a new native row: `Full name = "Test User A"`, `Email = "TESTA@example.com"`, `Col C = "Not attending"`.
3. Click **Run once** (choose to start from the newly added native row).
4. **Expected Result:** Native row `Col C` updates from `"Not attending"` to `"1"`, and the `"Test User A - Luma"` row is deleted.

### Test Case B — Leave Alone Route (`Col C != "Not attending"`)
1. Add an existing Luma row: `Full name = "Test User B - Luma"`, `Email = "testb@example.com"`, `Col C = "1"`.
2. Add a new native row: `Full name = "Test User B"`, `Email = "testb@example.com"`, `Col C = "2"`.
3. Click **Run once**.
4. **Expected Result:** Native row `Col C` remains `"2"`, and the `"Test User B - Luma"` row is deleted.

### Test Case C — Ignored Luma Row
1. Add a new row with `Full name = "Test User C - Luma"`.
2. Click **Run once**.
3. **Expected Result:** Stops cleanly at `Luma FIlter` before Module 3 (1 operation total).

---

## 5. Activate Scheduling

Once all three tests pass, set your polling interval (e.g., every 15 minutes) and toggle the scenario **ON**.
