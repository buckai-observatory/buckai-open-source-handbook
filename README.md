# BuckAI Open-Source Handbook

Turn your research code into a citable, installable, peer-reviewed open-source package. Zenodo DOI in 30 minutes, PyPI + Docker in a couple of days, a JOSS paper in a few weeks.

Built at the [BuckAI Observatory](https://buckai-observatory.org) at Ohio State University.

## Live site

📖 **Rendered handbook:** <https://buckai-observatory.github.io/buckai-open-source-handbook/>

🖥️ **Companion HPC Handbook:** <https://buckai-observatory.github.io/buckai-hpc-handbook/>

🛰️ **Reference implementation:** [`geoai-datacubes`](https://github.com/buckai-observatory/geoai-datacubes) — the BuckAI package this handbook draws its examples from.

## What this is

A practical, opinionated walk-through for turning working research code into a **citable, installable, peer-reviewed open-source package** — written for BuckAI Observatory students, postdocs, and collaborators, but useful for anyone at OSU (or beyond) with a research script they'd like to see out in the world.

It takes you from *"my code works on my laptop and I paste it into emails when someone asks"* to *"my code is `pip install`-able, has a DOI I can cite, runs in a public Docker container, and has a peer-reviewed paper attached to it in Google Scholar."*

The handbook is **opinionated** about workflows that work well in practice, and explicitly warns about the ones that look fine but break in expensive ways — accidentally committing credentials to git history, choosing a PyPI name someone will fight you for, `Co-Authored-By` trailers that stick around forever, etc.

## What's covered

| Section | Topics |
|---|---|
| **Why bother?** | The three levels (Zenodo DOI, PyPI + Docker, JOSS paper); effort vs. reward at each level; how to decide which level fits your project. |
| **Step-by-step handbook** | Repo hygiene · Zenodo DOI · `pyproject.toml` · PyPI Trusted Publishing (OIDC) · pytest + GitHub Actions CI · Docker on GHCR · `paper.md` + `paper.bib` for JOSS · the JOSS submission form, field by field. |
| **Special topics** | When your training data isn't fully open (bathymetry, medical, restricted satellite) · Using AI coding assistants (Claude Code, Copilot) safely + JOSS disclosure requirements · Week-by-week checklist. |
| **Appendices** | Anatomy of `geoai-datacubes` as a walk-through reference · Common pitfalls and how to avoid them. |

## Building the site locally

The handbook uses [Quarto](https://quarto.org). To render locally:

```bash
git clone https://github.com/buckai-observatory/buckai-open-source-handbook.git
cd buckai-open-source-handbook
quarto preview      # live-reload dev server
# or
quarto render       # build to docs/ for deployment
```

The rendered HTML lives in `docs/` and is served by GitHub Pages from the `main` branch.

## Contributing

Suggestions, corrections, and pull requests are welcome. Please open an issue first if you're proposing a whole new chapter — the handbook is deliberately opinionated, and some topics may already be intentionally scoped out.

## License

Content is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — you may reuse and adapt any of it, with attribution to the BuckAI Observatory.
