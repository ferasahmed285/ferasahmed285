# Agent Guidance

## Source of truth

- `Ferass-Ahmed-Darwish-CV.tex` is the canonical CV source.
- `Ferass-Ahmed-Darwish-CV.pdf` is the compiled, shareable CV. Rebuild it after source edits.
- `README.md` is the public GitHub portfolio. Keep its experience, projects, and technical skills consistent with the CV; do not introduce claims not supported by the CV or confirmed by the user.

## Editing principles

- Keep the CV ATS-friendly: single-column layout, standard section headings, selectable/searchable PDF text.
- Preserve the one-page format, up to four experience bullets per role, and no more than four featured projects unless the user asks otherwise.
- Add skills only when supported by the CV or explicitly confirmed by the user. Kubernetes is learning-only and should not be presented as hands-on experience unless the user updates this.
- Use the degree title `Computer & AI Engineering` consistently in the CV and README.
- Do not guess or silently alter factual details such as dates, role titles, metrics, or project claims.
- Keep the repository focused on the CV source/PDF, README, `.gitignore`, and this guidance file. LaTeX build artifacts are ignored.

## Build and verification

From the repository root, compile with:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error Ferass-Ahmed-Darwish-CV.tex
```

After editing, verify that compilation succeeds, the PDF remains one page with no overfull boxes, and key text remains searchable. Run `git diff --check` before finishing.
