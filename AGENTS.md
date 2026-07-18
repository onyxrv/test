# AGENTS.md

## Cursor Cloud specific instructions

This repository is a small Python standard-library data task, not a service-based
application. It contains only data files:

- `2023-01-01test.xml` — POS invoice export (café/restaurant "Menta y Chocolate Madrid").
- `1.80.txt` — an invoice-line replacement snippet (an XML fragment, not a standalone document).
- `invoice_numbers.txt` — comma-separated list of invoice numbers to target.
- `modified_code.xml` — output file (currently empty).

### Environment
- Runtime: Python 3 is preinstalled (`python3`, tested with 3.12). No third-party
  packages are required — the intended processing uses only the standard library
  (`xml.etree.ElementTree`), so there is nothing to `pip install`.
- There is no dependency manifest, build system, linter, or test suite in the repo.
  Do not expect `pytest`, `npm`, `make`, etc. to exist here.

### Running / demonstrating
- The repo's purpose is to transform the invoice XML by replacing invoice lines for
  the invoice numbers listed in `invoice_numbers.txt`. A Python script that did this
  once lived in `.github/workflows/python-app.yml` (it was Python code mistakenly saved
  as a workflow file) and has since been deleted; see git history commit `74ca940`.
- Note the script referenced `2023-01-01.xml`, but the file in the repo is named
  `2023-01-01test.xml`. Also `1.80.txt` is a multi-element fragment, so it is not
  directly parseable with `ET.fromstring` as a single-root document without wrapping.
- To verify the environment works, run Python directly against the data, e.g. parse
  `2023-01-01test.xml` with `xml.etree.ElementTree` and iterate `.//Invoice` / `.//Line`
  elements. Work on a copy outside the repo if producing output, to avoid clobbering
  the tracked data files.
