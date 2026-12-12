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
- LinkedIn headline: `Backend Engineering & Technical Leadership | Cloud, Distributed & Embedded Systems`; present this as a functional headline, not an official OptimaTech job title.
- Do not guess or silently alter factual details such as dates, role titles, metrics, or project claims.
- The 35% temporary media-storage reduction was measured in staging; keep that scope explicit.
- OptimaTech tenure begins Feb 2026. The user has backend engineering and technical leadership responsibilities but no specific formal title; previously cited titles and role-transition dates are approximate and must not be presented as confirmed. The user sets high-level technical direction, leads backend architecture, and coordinates 12 cross-functional people; implementation approaches remain with each discipline.
- Current certificate PDFs in the repository root are evidence for updating the CV and README; use their exact titles and credential links.
- `Archive/` contains older CV versions and certificates. Preserve it; do not treat archived CVs as current or remove archive contents unless explicitly asked.
- Keep LaTeX build artifacts out of the repository; they are ignored.

## Build and verification

From the repository root, compile with:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error Ferass-Ahmed-Darwish-CV.tex
```

After editing, verify that compilation succeeds, the PDF remains one page with no overfull boxes, and key text remains searchable. Run `git diff --check` before finishing.
