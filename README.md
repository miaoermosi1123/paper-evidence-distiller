# Paper Evidence Distiller

A Codex skill for turning academic paper Markdown or PDF files into compact, evidence-grounded `.distilled.md` cards.

The skill is designed for research workflows where a later reader needs to reuse a paper's claims without losing the evidence trail. It keeps the research question, author answer, key claims, methods, limits, reusable takeaways, and a review appendix that preserves coefficients, p-values, sample details, robustness checks, and source anchors.

## What It Does

- Reads one or more academic paper `.md` or `.pdf` files.
- For PDF input, extracts the PDF into an intermediate Markdown file before distillation.
- Produces one same-named `<paper-stem>.distilled.md` evidence card.
- Requires every important claim, number, method detail, and conclusion to point back to a source location in the supplied or extracted Markdown.
- Separates direct findings, author interpretation, reusable inspiration, and unresolved items.
- Uses only evidence available in the supplied or extracted text; inaccessible PDF content is not reconstructed.

## Install

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\paper-evidence-distiller "$env:USERPROFILE\.codex\skills\paper-evidence-distiller"
```

Or clone this repository and copy `skills/paper-evidence-distiller` to the skills directory used by your Codex setup.

PDF support uses Python packages listed in `requirements.txt`. The PDF extraction script will install missing packages automatically with the active Python interpreter. To preinstall them instead, run:

```powershell
python -m pip install -r requirements.txt
```

Set `PAPER_EVIDENCE_DISTILLER_NO_INSTALL=1` to disable automatic dependency installation.

## Use

Ask Codex to use the skill with a paper Markdown or PDF file:

```text
Use $paper-evidence-distiller on papers/example-paper.md and write the output to distilled/
Use $paper-evidence-distiller on papers/example-paper.pdf and write the output to distilled/
```

If no output directory is specified, the skill writes to `distilled/` relative to the project root.

## Repository Layout

```text
skills/
  paper-evidence-distiller/
    SKILL.md
    agents/
      openai.yaml
    scripts/
      pdf_to_markdown.py
```

`SKILL.md` contains the actual agent instructions. The `agents/openai.yaml` file provides UI metadata for Codex.

## License

Released under the MIT License. See [LICENSE](LICENSE).
