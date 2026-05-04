# Playwright Image Preview Test — IT3040 Assignment 1

This project automates the verification of the **image preview functionality** of the **Image Format Conversion** feature on [pixelssuite.com](https://www.pixelssuite.com/convert-to-png) using **Python Playwright**.

---

## Test Scenario

| Field | Detail |
|-------|--------|
| Feature tested | Image format conversion |
| Scenario | Upload a valid PNG file and verify the preview is displayed |
| Test type | Positive |
| Tool | Playwright (Python) |

---

## Prerequisites

- **Python 3.11 or 3.12** — [Download here](https://www.python.org/downloads/)
- **Google Chrome** (recommended) — [Download here](https://www.google.com/chrome/)

---

## Setup Instructions (One-Time)

### 1. Clone or download this repository

```bash
git clone <your-repo-url>
cd test_automation_ui
```

Or extract the ZIP and navigate into the folder.

### 2. Install required Python packages

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

> On some systems you may need to use `pip3` instead of `pip`.

---

## Running the Test

From inside the `test_automation_ui` folder, run:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

### What this does:
1. Opens a Chrome browser (visible, not headless)
2. Navigates to the image format conversion page
3. Uploads the included `sample.png` file
4. Waits for a preview image to appear on the page
5. Takes a screenshot and saves it to the `results/` folder
6. Records the test result (PASS or FAIL) in `execution_results.csv`

---

## Checking the Results

After running:

1. Open `execution_results.csv` — it should contain **one data row** (in addition to the header) with:
   - `file_type`: PNG
   - `preview_detected`: True
   - `status`: PASS
   - `screenshot`: path to the screenshot file

2. Open the `results/` folder — it should contain a file called `preview_pass.png` (a screenshot of the page after the preview appeared).

---

## Project Structure

```
test_automation_ui/
├── image_preview_test.py    # Main Playwright test script
├── execution_results.csv    # Test results (auto-generated)
├── sample.png               # Sample PNG used for testing
├── README.md                # This file
└── results/                 # Screenshots saved here
    └── preview_pass.png     # Generated after a successful test run
```

---

## Troubleshooting

| Problem | Solution |
|--------|---------|
| `playwright` command not found | Run `pip install playwright` then `playwright install` |
| Chrome not launching | Run `playwright install chromium` |
| Test fails (status: FAIL) | The website may have changed — try re-running or check the screenshot in `results/` |
| Permission error on pip install | Add `--user` flag: `pip install --user playwright openpyxl` |
