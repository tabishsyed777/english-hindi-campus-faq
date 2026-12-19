# English–Hindi Campus FAQ

Retrieve approved campus answers in English or Hindi, including Romanized Hindi queries. Campus staff can add new bilingual entries without training a model.

## Quick start

From this directory, run these commands with Python 3.12 or 3.13. The example corpus is fictional and runs offline with the standard library.

```sh
python3 core.py ask 'library hours'
python3 core.py build data/source.json snapshot.json
python3 core.py ask 'पुस्तकालय का समय' --snapshot snapshot.json
python3 -m unittest discover -v
python3 evaluate.py
```

## Asking questions

Enter a listed English question, Hindi topic, or Hinglish alias such as “library kab khulti hai”. Hindi and Hinglish inputs return Hindi.

## Using your own sources

Use the records in `data/source.json` as a schema example. Supply unique citation IDs and usable source locators. Build a new snapshot after additions, edits, or deletions. A successful build atomically replaces the previous snapshot. Results contain the answer, retrieval method and source locators. Unsupported queries return `insufficient_evidence`.

Retrieval uses a curated bilingual alias dictionary. New phrasing needs an alias. The demo handbook describes a fictional campus.

See [QA.md](QA.md) for measured results, review status and release limits.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["english-hindi-campus-faq"]
    root --> n0["qa/ (9 files): Project file"]
    root --> n1["data/ (2 files): Datasets"]
    root --> n2["common.py: Python source module"]
    root --> n3["core.py: Core logic"]
    root --> n4["domain.py: Python source module"]
    root --> n5["evaluate.py: Python source module"]
    root --> tests["Tests & Verification"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `english-hindi-campus-faq` |
| **Status** | Active repository |
| **Files (tracked scope)** | 21 |
| **Primary Languages** | Python (7) |
| **Tests** | Included |
| **CI / Workflows** | Not configured |
| **License** | Not specified |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `data/` | Directory | 2 | Datasets and sample data |
| `qa/` | Directory | 9 | Project directory |
| `.gitignore` | File | 1 | Git ignore rules |
| `common.py` | File | 1 | Python source module |
| `core.py` | File | 1 | Core logic and utilities |
| `domain.py` | File | 1 | Python source module |
| `evaluate.py` | File | 1 | Python source module |
| `extra_checks.py` | File | 1 | Python source module |
| `QA.md` | File | 1 | Documentation |
| `README.md` | File | 1 | Project documentation |
| `test_app.py` | File | 1 | Automated test module |
| `test_domain.py` | File | 1 | Automated test module |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `python3 -m unittest discover -p 'test*.py'` |
