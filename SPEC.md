# Spec: datasharing

## Overview

**Repository**: `datasharing`
**Type**: Documentation / Guide
**Owner**: Jeff Leek (Leek Group, Johns Hopkins Bloomberg School of Public Health)
**Purpose**: Provide best-practice guidance for sharing data with statisticians to accelerate collaborative data analysis.

---

## Problem Statement

The primary bottleneck in many data analysis collaborations is the quality and format of data when it arrives at the analyst. This repository addresses that gap by documenting a standardized protocol for data delivery, reducing turnaround time and preventing common preprocessing errors.

---

## Scope

This repository contains a single authoritative guide (`README.md`) targeting:

- Scientific collaborators who need statisticians to analyze their data
- Students and postdocs in scientific disciplines seeking consulting advice
- Junior statistics students whose role is to collate or clean datasets

---

## Deliverable Specification

The guide defines a four-part data package that collaborators must deliver:

| Component | Description | Required |
|-----------|-------------|----------|
| Raw data | Unprocessed data exactly as collected | Yes |
| Tidy data set | Cleaned, structured data per tidy data principles | Yes |
| Code book | Variable descriptions, units, and study design | Yes |
| Processing script / pseudocode | Reproducible steps from raw → tidy | Yes |

### Raw Data Standards

A dataset qualifies as raw if:
- No software was run on it
- No numbers were manipulated
- No data was removed
- No summarization was applied

### Tidy Data Principles

Based on [Hadley Wickham's tidy data framework](http://vita.had.co.nz/papers/tidy-data.pdf):

1. Each variable occupies exactly one column
2. Each observation occupies exactly one row
3. One table per "kind" of variable
4. Multiple tables linked via a common key column

### Code Book Requirements

Must include at minimum:
- Variable descriptions and units for all fields
- Summary/aggregation choices made during processing
- Experimental study design description (Study design section)
- Variable-level definitions (Code book section)

### Variable Encoding Rules

| Data Type | Encoding Rule |
|-----------|--------------|
| Continuous | Numeric values with unit documented in code book |
| Ordinal | Text labels (e.g., "poor", "fair", "good") — not integers |
| Categorical | Text labels (e.g., "male", "female") — not integers |
| Missing | `NA` |
| Censored | `NA` in main column + boolean `<VariableName>Censored` column |

**Critical**: All information must be encoded as exportable text. Do not use cell color, formatting, or macros to encode data — these are lost on export.

### Processing Script Standards

- Preferred: executable script in R or Python (raw → tidy, deterministic output)
- Acceptable: pseudocode specifying software name, version, parameters, and per-sample steps
- Must document: OS/platform used, whether output was verified by a second person

---

## Analyst Deliverables (Expected Output)

When the above package is received, the analyst commits to returning:

1. Analysis script covering each analysis step
2. Exact computer code used
3. All output files and figures

These outputs form the supplement for reproducibility verification.

---

## File Structure

```
datasharing/
└── README.md    # Primary guide document (authoritative source of truth)
```

---

## Contribution Guidelines

- Changes to `README.md` should preserve the four-component data delivery framework
- New sections must be consistent with tidy data principles
- Typo fixes and link corrections are welcome via pull request
- Major content changes should be discussed via an issue first

---

## Maintenance

- **Primary maintainer**: Jeff Leek (Leek Group)
- **Community contributors**: See Contributors section in `README.md`
- No build system, dependencies, or deployment pipeline — this is a documentation-only repository

---

## References

- [Tidy Data paper — Hadley Wickham](http://vita.had.co.nz/papers/tidy-data.pdf)
- [Tidy Data video — Hadley Wickham](http://vimeo.com/33727555)
- [Reproducibility in Computational Science — Peng 2011](http://www.sciencemag.org/content/334/6060/1226)
