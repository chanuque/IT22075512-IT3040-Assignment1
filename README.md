# IT3040 ITPM – Assignment 1 (Option 1: Transliteration Accuracy Testing)

**Student:** C G Gunasekera
**Registration No.:** IT22075512
**Module:** IT3040 – IT Project Management (Semester 1)
**Year:** 3 (BSc Hons in Information Technology)

---

## 1. About this project

This repository contains the Playwright-based automation suite used to evaluate the **Chat Sinhala transliteration** function of the live application at:

> https://www.pixelssuite.com/chat-translator

Fifty negative test cases (TC IDs `Neg_0001` – `Neg_0050`) have been designed to expose situations in which the application **fails to correctly convert chat-style Singlish input into Sinhala**. The fifty scenarios cover all twenty-four Singlish input types listed in Appendix 1 of the assignment specification, with a minimum of two test cases per type.

The automation script reads test data from the Excel file, types each input into the application, captures the actual output, compares it against the expected output, and writes the result back to the same Excel file.

## 2. Repository contents

```
test_automation/
├── Assignment 1 - Test cases.xlsx     # 50 test cases (input + expected output)
├── test_automation.py                 # Playwright automation script
├── README.md                          # This file
└── Commands.txt                       # The exact CLI command used to run the tests
```

## 3. Prerequisites (one-time setup)

1. **Python 3.11 or 3.12** installed and available on the `PATH`.
2. **Google Chrome** installed (recommended) — alternatively, Playwright can install Chromium for you in step 5 below.
3. A writable working directory. Throughout this README the working directory is assumed to be `D:\test_automation` (Windows). On macOS / Linux substitute the path accordingly.

## 4. Installation

Clone or download this repository and open a terminal in the project root.

### Windows (Command Prompt)
```bat
cd /d D:\test_automation
pip install -U pip
pip install playwright openpyxl
playwright install
```

### macOS / Linux (bash / zsh)
```bash
cd ~/test_automation
pip install -U pip
pip install playwright openpyxl
playwright install
```

## 5. Running the tests

From the project root, run:

```bat
python test_automation.py --excel "test_automation/Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

### What each flag means

| Flag | Purpose |
|---|---|
| `--excel` | Path to the test cases workbook |
| `--url` | Application under test |
| `--wait-ms 5000` | Time (ms) to wait after typing for the translation to render |
| `--type-delay-ms 80` | Delay between keystrokes (mimics human typing) |
| `--slow-mo-ms 200` | Slow-motion factor for Playwright (helps visual debugging) |
| `--save-every 1` | Save the workbook after each row (so progress is never lost) |
| `--keep-open` | Keep Chromium open after the run for visual inspection |

The script writes the actual output and PASS/FAIL status back into the workbook under columns **E (Actual output)** and **F (Status)**. Because every test in this suite is a *negative* test, **FAIL** is the *expected* outcome — a FAIL means the application failed to transliterate correctly, which is what the assignment is asked to demonstrate.

## 6. Reviewing results

After the run completes:

1. Reopen `Assignment 1 - Test cases.xlsx`.
2. Verify that columns **Actual output** and **Status** have been populated for all 50 rows.
3. Columns **G (Singlish input types covered)** and **H (Evidence or rationale for the input type covered)** have been pre-filled manually (per Step 7 of the *Automation Steps* document).

Each test case row may span multiple physical Excel rows when the input belongs to more than one Singlish input type — the rows for columns A–F are merged in those cases, while columns G and H list one input-type / rationale pair per row.

## 7. Troubleshooting

| Symptom | Resolution |
|---|---|
| `Could not find Chat UI locators` | Increase `--timeout-ms` (e.g. `--timeout-ms 90000`) or verify the URL is reachable. |
| Output column shows the *previous* test's translation | Increase `--wait-ms` (try 7000 or 8000); the page may be slow to refresh. |
| `playwright install` fails behind a corporate proxy | Set the `HTTPS_PROXY` and `HTTP_PROXY` environment variables before running the install command. |
| Excel file appears locked | Close the workbook in Excel before running the script — `--save-every 1` writes to disk continuously. |

## 8. Notes on test design

- **TC ID prefix:** All fifty test cases use the `Neg_` prefix because they are negative tests (per Appendix 2, Note 1).
- **Length classification (column B):** S = ≤ 30 characters, M = 31–299 characters, L = 300–450 characters (per Appendix 2, Note 2).
- **Coverage:** Each of the 24 Singlish input types has at least 2 dedicated test cases. The 49th and 50th test cases combine multiple input types, including a long-length (L) example.
- **Originality:** No inputs from Appendix 1 or Appendix 2 of the assignment specification are reused.

## 9. License / academic integrity

This repository is an academic submission for the IT3040 module at SLIIT. It is published only for the purpose of allowing markers to review and re-run the tests. Reuse of the Excel file is prohibited under the module's plagiarism policy.
