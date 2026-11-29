# citestyle-forge

Generate **Zotero citation styles (`.csl`)** from a target journal's paper (PDF) or reference-page screenshot — for when the journal's CSL file simply doesn't exist in the Zotero Style Repository and you need it for a submission.

Output is **Zotero-compatible CSL 1.0 only** — no other reference-manager formats.

## What you get

| File | Purpose |
|---|---|
| `SKILL.md` | the workflow: feature extraction checklist → style derivation → CSL generation → validation loop (Chinese, evidence-grade) |
| `references/style-recipes.md` | feature-extraction guide: citation system (numeric vs author-date), in-text marker forms (superscript / bracketed / parenthesized), collapse rules (`[1-3]` vs `[1,2,3]`, the ≥3-collapse convention), **baseline position of markers must be confirmed from body-text rendering, not inferred from the reference list**, entry-structure element table |
| `references/format-specs.md` | CSL 1.0 format notes and pitfalls found while reverse-engineering real journal styles |
| `scripts/validate_csl.py` | pure-stdlib structural validator for CSL 1.0 files (7 checks: well-formedness, root `<style>` attributes, complete `<info>` block, exactly one `<citation>`, macro uniqueness & reference integrity, numeric-style collapse configuration hints, category/content consistency) — exit code 0 pass / 1 error |
| `scripts/wiley_abc_merge.py` | post-processor for the Wiley chemistry-house format ("multiple papers merged under one number as a) b) c)") — a format **provably inexpressible in CSL 1.0** (the official angewandte-chemie.csl can't do it either). Merges and renumbers a de-identified plain-text manuscript: in-text `[2,3]` citations become `[2a]`-style, the reference list merges entries as `[2] a) ... b) ...` per Angew. Chem. / Chem. Eur. J. conventions |

## Quick start

Validate a generated style:

```bash
python scripts/validate_csl.py my-style.csl
```

Post-process a manuscript for a Wiley-style journal:

```bash
python scripts/wiley_abc_merge.py manuscript.txt groups.json -o out.txt
# groups.json example: [[2,3],[5,6,7]]  → old 2,3 merge (new number, a/b),
#                                        old 5,6,7 merge (a/b/c); others stay independent
```

## Field-tested hard rules (highlights)

1. Superscript vs inline citation markers must be confirmed from **body-text screenshots or rendered output** — the reference list alone cannot tell you.
2. CSL `collapse="citation-number"` collapses runs of ≥3 by default and leaves pairs uncollapsed — matching Wiley-house samples; don't "fix" it.
3. The Wiley a/b/c merged-reference format cannot be expressed in CSL 1.0 — use `wiley_abc_merge.py` on the manuscript text instead of fighting the style engine.
4. A missing `<bibliography>` is a warning, not an error; a missing `<citation>` is fatal.

Full rule set in `SKILL.md` and `references/`.

## Requirements

- Python 3.8+ standard library only (no citeproc dependency).
- Zotero (to install the generated `.csl`).

## License

MIT — see [LICENSE](LICENSE).
