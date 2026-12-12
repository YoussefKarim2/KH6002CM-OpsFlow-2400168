# OpsFlow: KH6002CMD Project Discovery

Project proposal portfolio for KH6002CMD Project Discovery, Coventry University branch hosted at The Knowledge Hub Universities (TKH).

- **Student:** Youssef Karim, 2400168, Computer Science
- **Supervisors:** Mostafa Badr and Ghada
- **Ethics:** TKH Institutional Review Board, reference 223, pending review

## The project

OpsFlow is a custom ERP system for a small clothing manufacturer that runs its operations on separate Excel files. It replaces those files with one shared system for production, purchasing, invoicing and payroll, and adds two AI features:

1. **AI error detection.** An Isolation Forest model checks each entry and warns staff about entries that look wrong, with the reason.
2. **AI sewing-line balancing.** A model predicts each operator's time for each operation, and the CP-SAT solver in Google OR-Tools suggests a balanced line plan.

## Repository contents

| Path | Contents |
|---|---|
| `proposal/main.tex` | Main LaTeX file. Compile with pdfLaTeX and BibTeX. |
| `proposal/frontmatter.tex` | Cover, declarations and ethics table |
| `proposal/chapters/` | Chapter 1 Proposal, Chapter 2 Literature review, Chapter 3 Methodology, Use of generative AI, Appendices |
| `proposal/references.bib` | IEEE references, 38 entries |
| `proposal/figures/` | Gantt chart and commit history |
| `submission/` | Compiled proposal and presentation PDFs |

## Build

```
cd proposal
latexmk -pdf main.tex
```

On Overleaf, upload the `proposal` folder and press Recompile.

## Planned stack

Python, Django, PostgreSQL, Bootstrap, scikit-learn and Google OR-Tools, built in two-week Scrum sprints.
