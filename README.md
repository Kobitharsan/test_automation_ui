# Playwright Image Preview Test — IT3040 Assignment 1

This repository contains the automated test script for **IT3040 ITPM Assignment 1 (Option 2)**.

The script uses **Playwright** (Python) to automate and verify the **preview functionality** of the **Image Format Conversion** feature on [pixelssuite.com](https://www.pixelssuite.com/convert-to-png).

---

## Test Scenario Automated

| Field | Details |
|---|---|
| **TC ID** | Pos_0018 |
| **Feature** | Image format conversion |
| **Input** | Upload a valid PNG image to the Convert to PNG tool |
| **Expected output** | Uploaded image is shown in the Preview section |
| **URL tested** | https://www.pixelssuite.com/convert-to-png |

---

## Project Structure

```
test_automation_ui/
├── image_preview_test.py    # Main Playwright test script
├── execution_results.csv    # Auto-generated results after running the test
├── sample.png               # Sample PNG used as test input
├── results/                 # Screenshots saved here after test run
│   └── preview_pass.png     # Screenshot on PASS (or preview_fail.png on FAIL)
└── README.md                # This file
```

---

## Prerequisites

Install the following before running the test:

- **Python 3.11 or 3.12** — [Download here](https://www.python.org/downloads/)
- **Google Chrome** (recommended) — [Download here](https://www.google.com/chrome/)

---

## Installation (one-time setup)

Open **Command Prompt** and navigate to the project folder:

```bash
cd /d D:\test_automation_ui
```

Then install the required Python packages:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

## Running the Test

From the `test_automation_ui` directory, run:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

### What happens when you run it

1. A Chromium browser window opens automatically.
2. The script navigates to the image format conversion page.
3. It uploads `sample.png` using the file input on the page.
4. It checks whether a **Preview** section becomes visible.
5. A screenshot is saved to the `results/` folder.
6. One result row is appended to `execution_results.csv`.

---

## Checking Results

After the test completes:

1. Open `execution_results.csv` — it should contain one data row with these columns:

| file_type | file_path | preview_detected | status | screenshot |
|---|---|---|---|---|
| PNG | D:\test_automation_ui\sample.png | True | PASS | D:\...\preview_pass.png |

2. Check the `results/` folder for `preview_pass.png` (or `preview_fail.png`).

---

## Optional Arguments

| Argument | Default | Description |
|---|---|---|
| `--url` | https://www.pixelssuite.com/convert-to-png | Target URL to test |
| `--png` | sample.png | Path to the PNG test image |
| `--out-dir` | results | Folder for screenshots |
| `--csv` | execution_results.csv | Path to the output CSV |
| `--headless` | False | Run browser in headless mode |
| `--timeout-ms` | 60000 | Max wait time in milliseconds |
| `--slow-mo-ms` | 0 | Slow motion delay between actions |

Example with custom image:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --png "my_image.png" --slow-mo-ms 2000
```

---

## Assignment Context

- **Module**: IT3040 — IT Project Management (ITPM)
- **Assignment**: Assignment 1 — Functional and Usability Testing of pixelssuite.com
- **Option**: Option 2 (for students not familiar with Sinhala)
- **Automated feature**: Image format conversion — preview functionality (Pos_0018)
- **Total test cases**: 36 (35 manual + 1 automated)
