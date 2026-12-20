# Expedited Appeal FAX Triage Tool

100% offline, zero-AI, zero-data-storage Python tool for triaging scanned FAX appeal PDFs into **EXPEDITED**, **NEEDS REVIEW**, or **STANDARD**, while highlighting and tagging exact lines/boxes directly inside the output PDF.

## Features
- **Zero-AI & 100% Offline:** Uses classical OpenCV preprocessing, local Tesseract OCR, deterministic dictionary/fuzzy rules, and geometry-based checkbox & handwriting detection.
- **Zero Data Storage:** Processed entirely in memory. No database, no history logs, no persisted patient files.
- **Internal PHI Masking:** Strips Member Name, ID, SSN, DOB, Phone, Fax, and Address from internal text before rule evaluation and UI summaries.
- **4-Way Detection Engine:**
  1. **Printed Keywords & Phrases** (`EXPEDITED` — Red) with OCR fuzzy tolerance and unchecked-option/negation guards.
  2. **Clinical Urgency / Life & Death Risk** (`LIFE / DEATH RISK` — Purple) for terms like *death*, *life threatening*, *serious jeopardy*, *organ failure*, etc.
  3. **Checkbox State Detection** (`EXPEDITED CHECKBOX TICKED` / `UNCLEAR`) via OpenCV interior ink density paired with adjacent OCR labels.
  4. **Non-AI Handwriting & Add-Info Detection** (`NEEDS REVIEW` — Orange) for residual non-printed ink regions, low-confidence clusters, and sparse "Add Info" cover sheets lacking appeal content.
- **Exact Page & Line PDF Tagging:** Draws colored boxes, tag badges, and PDF annotations directly on the matching page and line so reviewers get instant visual confirmation.

## Quick Start (Demo / Local Use)

Double-click `Setup_Tool.bat` once to install dependencies, then double-click `Run_Tool.bat`, or run from PowerShell:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```
