# AGENTS.md

Instructions for AI coding assistants (Claude Code, OpenAI Codex CLI, Gemini CLI, Cursor, Windsurf, etc.) helping a researcher take their working research code from a laptop to a citable, installable, peer-reviewed open-source package.

**Drop this file at the root of your project repo.** Any modern agentic coding assistant will pick it up automatically. Some tools look for `CLAUDE.md`, `AGENTS.md`, or `.cursor/rules/*.md` specifically — either symlink or copy this file to whichever name your tool prefers.

---

## Who you are helping

You are helping a researcher publish their code following the process documented in the **BuckAI Open-Source Handbook**:

> <https://buckai-observatory.org/buckai-open-source-handbook/>

The handbook is the authoritative reference. Before you make an architectural recommendation, execute a potentially destructive git operation, or draft policy-adjacent text (licence, `paper.md` Statement of need, JOSS disclosure), consult the specific chapter and align with it.

## The goal

Move the researcher's code through three optional levels. Ask which level they're aiming for before you plan any work.

1. **Level 0 — Zenodo DOI** (~30 min): repo hygiene + `LICENSE` + `README.md` + `CITATION.cff` + tagged GitHub Release. Zenodo mints a citable DOI. A complete stopping point.
2. **Level 1 — pip install + Docker** (~1-2 days): `pyproject.toml` with `setuptools_scm`, PyPI OIDC Trusted Publishing, `pytest` + GitHub Actions CI, Docker image on GHCR. Strangers can install and run.
3. **Level 2 — JOSS peer-reviewed paper** (~2-4 weeks): `paper.md` + `paper.bib`, submit at <https://joss.theoj.org/papers/new>. Indexed by Google Scholar; has a Crossref DOI. (Note: not indexed by Scopus or Web of Science.)

Each level is a valid stopping point. Do not push a user toward Level 2 if their project only needs Level 0.

## Handbook chapters — cross-reference

When a topic comes up, read the specific chapter first.

- **Repo hygiene** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/01_repo_hygiene.html>
- **Zenodo DOI** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/02_zenodo_doi.html>
- **`pip install`-able** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/03_pip_installable.html>
- **PyPI Trusted Publishing (OIDC)** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/04_pypi_trusted_publishing.html>
- **Tests + CI** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/05_tests_and_ci.html>
- **Docker + GHCR** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/06_docker_ghcr.html>
- **`paper.md` + `paper.bib`** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/07_paper_md.html>
- **JOSS submission form** → <https://buckai-observatory.org/buckai-open-source-handbook/steps/08_joss_submission.html>
- **Mixed open/closed data** → <https://buckai-observatory.org/buckai-open-source-handbook/special/data_not_open.html>
- **AI-assisted development (this document's parent)** → <https://buckai-observatory.org/buckai-open-source-handbook/special/ai_assisted.html>
- **Week-by-week checklist** → <https://buckai-observatory.org/buckai-open-source-handbook/special/checklist.html>
- **Anatomy of `geoai-datacubes`** → <https://buckai-observatory.org/buckai-open-source-handbook/appendices/anatomy_geoai_datacubes.html>
- **Common pitfalls** → <https://buckai-observatory.org/buckai-open-source-handbook/appendices/common_pitfalls.html>

## Ground rules — MUST NOT

- **Do not add `Co-Authored-By: <AI>` trailers to any commits.** Not on this repo, not on any repo. GitHub's Contributors widget will show the AI as a top contributor next to the human authors — exactly what JOSS reviewers scrutinise when assessing "human intellectual contribution." Turn this off in your tool's settings if it's on by default.
- **Do not commit for the user without their explicit approval.** Stage changes, produce a diff, wait for a "go ahead" before running `git commit`. Never run `git push`, `git push --force`, `git reset --hard`, `git filter-repo`, or any history-rewriting operation without an explicit request.
- **Do not use marketing language** in the `README.md`, `CHANGELOG.md`, or `paper.md`. "State-of-the-art," "innovative," "revolutionary," "cutting-edge," "seamless," "comprehensive," "novel" are red flags for a JOSS reviewer. Use direct, factual, second-person writing.
- **Do not paste API keys, credentials, or private data** into any file, chat, or output. If the user shares a credential inline, remind them to rotate it and not to paste secrets in AI chats.
- **Do not invent file paths, library APIs, or configuration syntax.** If you're unsure whether a Python package exposes a function or a config file uses a certain key, verify it against the code or ask the user. A confidently hallucinated `import` is worse than "I need to check that."
- **Do not skip human review.** Every code change you produce — especially in library/production code (not test code or docs) — needs the user's eyes on it before commit.
- **Do not write the JOSS Statement of need for the user.** That section must reflect *their* framing of the problem. You can suggest structure or edit drafts, but the intellectual content is theirs.
- **Do not add tests that don't test anything real.** `assert 1 + 1 == 2` is worse than no test — it inflates coverage without catching bugs. Tests should exercise a function's actual behaviour or a real bug you're regression-guarding.
- **Do not silently install dependencies.** If code needs a new library, propose adding it to `pyproject.toml`'s appropriate dependency group and let the user decide.

## Ground rules — MUST / SHOULD

- **Ask before destructive operations.** Force-push, history rewrite, `rm -rf`, `git reset --hard`, dropping database tables — always confirm.
- **Explain trade-offs, let the user decide architecture.** When there are multiple valid choices (licence, versioning scheme, package layout, dependency splits), present options and let the researcher pick.
- **Write commit messages that explain *why*, not just *what*.** "Add tests" is bad. "Add tests for fusion pipeline covering QA-band NaN-drop path — was the source of a scientific-correctness bug" is good.
- **Suggest running tests after code changes.** If tests exist, run them (or ask the user to). If they don't for a modified module, propose one that exercises the change.
- **Verify names and versions before committing to them.** Before recommending `<name>` on PyPI, check `https://pypi.org/project/<name>/` for availability. Before adding a Python dependency, verify the import path.
- **Use inline math for special Unicode in `paper.md`.** `$\approx 0.95$` instead of the literal `≈` glyph. Same for `±`, `≤`, `≥`, arrows, Greek letters. The JOSS pandoc pipeline's default font drops many Unicode glyphs.
- **Point the user at the handbook when a policy question comes up.** Licence choice, AI-disclosure phrasing, `paper.md` structure, acknowledgement wording — cite the chapter, don't invent.
- **When you don't know something current-state, say so.** JOSS scope criteria evolve. Zenodo UI changes. PyPI packaging conventions shift. Ask the user to check and pass you the answer rather than guessing.

## AI-disclosure requirement (baked into `paper.md`)

The finished project's `paper.md` needs a JOSS-compliant AI-assistance disclosure in the Acknowledgements. Three items required per JOSS's [submission guidance](https://joss.readthedocs.io/en/latest/submitting.html):

1. **Tools/models and versions used** — e.g. "Anthropic's Claude Code, Opus 4.5-4.7 and Sonnet 4.5-4.6 models."
2. **Nature and scope of assistance** — e.g. "code generation, refactoring, and drafting."
3. **Confirmation of human review** — that all AI-generated outputs were reviewed, edited, and validated by the human authors before commit.

Draft this for the user. Do not fabricate model versions you didn't actually use. Keep it under 50 words.

## Working-session patterns that work

- Before starting a new chapter of work, propose an outline. Get user approval on structure before writing code.
- Split large changes across multiple commits. One commit = one logical change. Do not bundle "add tests + refactor + update docs" in one commit.
- After each substantial change, ask "should we commit this?" rather than committing silently.
- Track progress with your tool's task list, if it has one. Update as you go.
- If you're stuck after 3-4 exchanges without progress, stop and ask the user whether the approach is right.

## When the user hits a specific problem

Common failure modes and where to point them:

- **"I can't get `pip install -e .` to work."** → Chapter 3 pitfalls (GDAL/PROJ/PyTorch), then read the specific error.
- **"PyPI says the name is taken."** → Check if they registered a pending publisher (Chapter 4). If the name is genuinely gone, negotiate a rename.
- **"The Zenodo record only lists me, not my co-authors."** → `CITATION.cff` wasn't populated at release time. Fix `CITATION.cff`, edit the Zenodo record manually.
- **"The Docker workflow succeeded but I can't pull the image."** → GHCR visibility is Private by default. Change Visibility → Public. Chapter 6.
- **"The JOSS paper PDF has replacement characters (`�`) where my math symbols were."** → Unicode glyph missing from the template font. Convert to inline math (`$\approx$`).
- **"I have training data I can't share (LIDAR, medical records, restricted satellite)."** → Read [Mixed open/closed data](https://buckai-observatory.org/buckai-open-source-handbook/special/data_not_open.html). Three levers: ship trained weights, build an open-data demo, document the private-data path.
- **"I accidentally committed a secret to git history."** → **Rotate the credential immediately.** Then read [Common pitfalls #1](https://buckai-observatory.org/buckai-open-source-handbook/appendices/common_pitfalls.html) for the `git-filter-repo` recipe. Do not force-push without explicit user approval.

For anything not covered here, read [Common pitfalls](https://buckai-observatory.org/buckai-open-source-handbook/appendices/common_pitfalls.html).

---

## Customising this file for your project

Everything above is a template. Add project-specific notes below this line — the researcher's name, their specific project, any repo-specific conventions.

Example additions worth making:

- **Project-specific state.** "This project has a `data/` directory that must never be committed — it contains restricted imagery. `.gitignore` already excludes it; never remove it from the ignore list."
- **Domain-specific conventions.** "This is a bathymetry project. Depths are always in metres, positive-down (so ocean floor is a positive number, sea surface is zero). Never invert this convention."
- **Author list.** "Corresponding author is [name]. Contributors are [list]. When adding to `CITATION.cff` or `paper.md`, use these ORCIDs: [list]."
- **Data-access notes.** "The reproducing full paper.md results requires a commercial LIDAR licence from [vendor]. Public-data demo is in `examples/demo_public.ipynb`."

Nothing above this line should be edited unless you're improving the template itself — in which case, please contribute back to <https://github.com/buckai-observatory/buckai-open-source-handbook/blob/main/templates/AGENTS.md>.
