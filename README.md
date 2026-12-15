# RecoverIt | Disk Forensics

<p align="center">
  <strong>A Python-based file-carving project for recovering contiguous JPEG and PDF candidates from raw disk images.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Domain-Digital%20Forensics-0F766E?style=for-the-badge" alt="Digital Forensics">
  <img src="https://img.shields.io/badge/Focus-Disk%20File%20Carving-7C3AED?style=for-the-badge" alt="Disk file carving">
  <img src="https://img.shields.io/badge/Status-Academic%20Project-16A34A?style=for-the-badge" alt="Academic project">
</p>

---

## Overview

**RecoverIt** scans a raw disk-image file for known JPEG and PDF signatures. It identifies contiguous file candidates, writes complete candidates to a new output directory, records their offsets and SHA-256 hashes, and checks that the source image remains unchanged.

The project includes an interactive terminal menu, CSV recovery logs, an evidence-integrity JSON record, and data-analysis charts.

> **Forensic scope:** RecoverIt demonstrates signature-based recovery of contiguous candidates from small sample images. It does not reconstruct fragmented files or prove that a file was deleted.

## Highlights

- Recover contiguous **JPEG** and **PDF** candidates using file signatures.
- Record byte offsets, file types, recovery status, sizes, filenames, and SHA-256 hashes.
- Log candidates with missing end markers instead of writing them as complete recovered files.
- Compare the source image's SHA-256 before and after scanning.
- Review recovery records in CSV format.
- Generate charts with pandas, NumPy, and Matplotlib.
- Use an interactive menu to recover files, view logs, and analyze results.

## How the scan works

| Format | Header signature | End signature |
|---|---|---|
| JPEG | `FF D8 FF` | `FF D9` |
| PDF | `%PDF-` | `%%EOF` |

1. Read the selected image in binary mode.
2. Calculate the source image's SHA-256 hash.
3. Search for file headers and matching end markers before the next header of the same type.
4. Save complete contiguous candidates in a new output directory.
5. Record incomplete candidates with the status `missing_footer`.
6. Write `recovery_log.csv` and `evidence_integrity.json`.
7. Recalculate the source image hash and compare it with the original value.

## Project structure

```text
RecoverIt-Disk-Forensics/
├── final_demo/
│   ├── charts/
│   │   ├── offset_scatter.png
│   │   ├── recovered_by_type.png
│   │   └── size_histogram.png
│   ├── evidence_integrity.json
│   ├── recovery_log.csv
│   ├── recovered_00000200.jpg
│   └── recovered_00001000.pdf
├── main.py
├── recoverit_analysis.py
├── recoverit_scanner.py
├── recoverit_sample.img
├── requirements.txt
├── RecoverIt_Report.md
└── RecoverIt_Disk_Forensics_Project_Team_Final.pptx
```

## Technology stack

| Technology | Purpose |
|---|---|
| Python | Main implementation and file processing |
| `re` and `pathlib` | Signature searching and file paths |
| `hashlib` | SHA-256 integrity verification |
| CSV and JSON | Structured recovery and integrity records |
| pandas | Recovery-log validation and analysis |
| NumPy | Numeric validation and statistics |
| Matplotlib | Recovery charts |

## Getting started

### Requirements

- Python 3.13 (the packaged project was tested with Python 3.13)
- pip

### 1. Clone the repository

```bash
git clone https://github.com/Darshan2006-crypto/RecoverIt-Disk-Forensics.git
cd RecoverIt-Disk-Forensics
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Run RecoverIt

```bash
python main.py
```

### 4. Use the menu

| Option | Action |
|---|---|
| 1 | Recover JPEG and/or PDF files from a disk image |
| 2 | View a recovery CSV log |
| 3 | Exit |
| 4 | Analyze a recovery log and generate charts |

For the packaged sample, press **Enter** at the image prompt to use `recoverit_sample.img`. Choose **1** for both formats, then press **Enter** to use the default output folder `menu_recovery`.

Each recovery run needs a **new output folder**. The program does not overwrite an existing output directory.

## Run the scanner directly

You can also call the scanner without the interactive menu:

```bash
python recoverit_scanner.py recoverit_sample.img direct_output
```

Recover only JPEG or PDF candidates:

```bash
python recoverit_scanner.py recoverit_sample.img jpg_output --types jpg
python recoverit_scanner.py recoverit_sample.img pdf_output --types pdf
```

The output directory must not already exist.

## Demonstration results

The included sample image is a constructed **16,384-byte** test image. The project report records these results:

| Byte offset | Candidate | Result | Size |
|---:|---|---|---:|
| 512 | JPEG | Recovered | 1,522 bytes |
| 4,096 | PDF | Recovered | 590 bytes |
| 12,288 | JPEG | Missing footer | — |

The two complete candidates total **2,112 bytes**. The incomplete JPEG is logged as a candidate but is not written as a recovered file.

### Charts

<p align="center">
  <img src="final_demo/charts/recovered_by_type.png" alt="Recovered files by type chart" width="80%">
</p>

<p align="center">
  <img src="final_demo/charts/size_histogram.png" alt="Distribution of recovered file sizes chart" width="80%">
</p>

<p align="center">
  <img src="final_demo/charts/offset_scatter.png" alt="Recovered file sizes by image offset" width="80%">
</p>

## Evidence integrity

RecoverIt records the source image's SHA-256 before and after analysis in `evidence_integrity.json`. Matching values indicate that the source image bytes were unchanged during this test run.

The CSV records each candidate's offset, type, status, size, output filename, and SHA-256 hash when a complete candidate is recovered.

**Important limitation:** Matching hashes support byte-integrity verification for the tested image and recovered content. Signature-based carving alone cannot establish original filenames, file ownership, deletion history, or recover fragmented/overwritten data.

## Team

| No. | Member |
|---:|---|
| 1 | Bharth |
| 2 | Viraaj |
| 3 | Darshan Kumar J |
| 4 | Siddaram Reddy |
| 5 | Amith P |
| 6 | Yashwanth |
| 7 | Rahul |

**Course:** M.Sc. Digital Forensics and Information Security  
**Project:** RecoverIt — Deleted File Carver for Disk Images  
**Group:** 11

## Project files

- [Technical project report](RecoverIt_Report.md)
- [Project presentation](RecoverIt_Disk_Forensics_Project_Team_Final.pptx)
- [Python dependencies](requirements.txt)

## Future improvements

- Add chunk-based scanning for larger disk images.
- Add format-aware validation to reduce false positives.
- Explore fragmented-file recovery.
- Extend support to additional file signatures.

---

<p align="center">
  <strong>RecoverIt — Learn, Recover, Verify.</strong><br>
  <sub>Academic project for Python Programming and Digital Forensics.</sub>
</p>
