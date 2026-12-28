# Developing The Data Science Project

- Keep shared docs, tests, and CI on `main`. Edit the scaffolds on their independent branches, `imrad_project_cookiecutter` and `installable_imrad_project_cookiecutter`. Do not merge those branches into `main`.
- Preserve the generated `materials/`, `methods/`, and `results/` layout. The simple notebook runs from `methods/`. The installable notebook imports workspace paths from the editable package under `methods/<package_name>/`. Keep study files out of package distributions.
- This file guides repository development. The optional `AGENTS.md` on each template branch guides users of generated studies. Keep those roles separate.
- Update `INTRODUCTION.md` and integration tests when generated behavior changes. Use Python 3.11.4+ for the test runner, install `tests/requirements.txt`, and run `python -m pytest -v tests`. See `tests/README.md` for testing uncommitted template changes with `PROJECT_TEST_SOURCES`.
- CI runs manually on GitHub Actions. When requested, run `gh workflow run integration.yml --ref main` from the repository root to test the latest pushed versions of both templates. See [Run CI manually](tests/README.md#run-ci-manually) for how to verify the results.
