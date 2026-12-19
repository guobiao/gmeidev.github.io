# Repository Context: `gmeidev.github.io`

This repository is the source for Guobiao Mei's personal website, hosted on GitHub Pages at <https://gmei.dev> (built with Gemfile-free Jekyll and `jekyll-seo-tag`).

## Hosted Sites & Pages

- **Main homepage (`index.md`, `https://gmei.dev`)**: Personal homepage of **Guobiao Mei** (experience, education, publications, and hobbies).
- **Amateur (HAM) radio hobby site (`n1ui/index.md`, `/n1ui/`)**: Station page for **N1UI** (Guobiao Mei's FCC-licensed amateur radio station).
- **Family personal pages**:
  - **Jing Xu** (wife): `jingxu/index.md` (`https://jingxu.gmei.dev`, `/jingxu/`)
  - **April Mei** (daughter): `april/index.md` (`https://april.gmei.dev`, `/april/`)
  - **Aiden Mei** (son): `aiden/index.md` (`https://aiden.gmei.dev`, `/aiden/`)
- **Academic papers (`assets/papers/`)**: Paper PDFs and abstract/BibTeX pages (`Mei08.md`, `MeiShe06.md`, `MeiShe08.md`).

## Build & Local Preview Notes

- Keep the repo clean (there is no `.gitignore`): run local builds/previews with `--destination /tmp/gmeidev-site --disable-disk-cache`:
  - Build: `jekyll build --destination /tmp/gmeidev-site --disable-disk-cache`
  - Serve: `jekyll serve --host 127.0.0.1 --port 4000 --destination /tmp/gmeidev-site --disable-disk-cache`
- Dot-directories (such as `.agents/`) are excluded by Jekyll automatically, whereas non-site files at the repo root (such as `AGENTS.md`, `README.md`, `CNAME`) must be listed under `exclude:` in `_config.yml` so they are not published to GitHub Pages.

## Git & PR Workflow

- Make repository changes on a new branch off an up-to-date `main` and open a pull request rather than pushing directly to `main`.
- When creating PRs with `gh`, pass `--repo guobiao/gmeidev.github.io --head <branch>` explicitly (plain `gh pr create` can abort with a false "must first push" error even after `git push -u`).
