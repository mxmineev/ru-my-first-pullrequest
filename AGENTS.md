# AGENTS.md

## Cursor Cloud specific instructions

This repository (`ru-my-first-pullrequest`) is a Hexlet-style "first pull request"
practice sandbox, **not** a runnable software product. Key facts for future agents:

- There is **no application to build or run**, no services, and no databases.
- There are **no dependencies to install**: no `package.json`, `requirements.txt`,
  `pyproject.toml`, `Makefile`, `Dockerfile`, or any other project manifest exists.
  The update/setup script is intentionally a no-op.
- There are **no lint/test/build commands**. The loose files at the repo root
  (e.g. `hello.py`, `InsertionSort.java`, `HelloTwo.cs`) are unrelated standalone
  greeting/exercise snippets dropped in by learners, not part of a buildable project.
- The repo's **core functionality is the Git/GitHub pull request workflow itself**:
  a contributor adds a small greeting file (or a line to `readme.md`), commits,
  and opens a PR. The only automation is `.github/workflows/automerge.yml`, a
  GitHub Action (`pascalgn/automerge-action`) that auto-merges incoming PRs on the
  upstream repository.
- To "demonstrate the environment works," make a small contribution on a
  `cursor/...` branch and open a pull request — that is the intended exercise.
