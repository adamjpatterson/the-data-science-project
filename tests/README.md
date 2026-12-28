# Integration tests

## Run CI manually

CI has no schedule and does not run on pushes or pull requests. The manual
workflow uses the tests on `main` and the latest pushed versions of both
templates. Push any changes you want to include before starting a run.
For unpushed changes, use the local test instructions below.

Start the workflow on `main` from the repository root with the GitHub CLI.

```bash
gh workflow run integration.yml --ref main
```

To start the same run in GitHub, open **Actions → Project integration tests**,
choose **Run workflow**, select `main`, and click **Run workflow**.

Open the run under [Project integration tests](https://github.com/adamjpatterson/the-data-science-project/actions/workflows/integration.yml)
and check that all six jobs pass. Expand **Show template commits** in each
job to see which commits it checked out from the two template branches.

## What the suite checks

The suite renders both templates, executes notebooks, and verifies editable
imports and source-layout paths. It checks that package archives include
the package version module and exclude study files. Tests also cover custom
names, metadata escaping, optional `AGENTS.md` guidance, and running the
installable project without the optional `utils.py` module.

The test runner uses Python 3.11; generated projects are built, installed, and
executed in fresh environments using Python 3.8, 3.11, 3.13, and 3.14 on Ubuntu
24.04, plus Python 3.13 on Windows Server 2025 and macOS 15 (Apple Silicon).
The same suite runs on all six configurations. Other OS, architecture, and Python
combinations are not covered. Source templates and their notebook outputs are
never modified.

<details>
<summary>Run tests locally</summary>

From the repository root, on Linux or macOS, use Python 3.11.4 or newer and
network access to install dependencies. Make sure `python` selects that version:

```bash
python -m venv /tmp/data-science-project-tests
/tmp/data-science-project-tests/bin/python -m pip install -r tests/requirements.txt
/tmp/data-science-project-tests/bin/python -m pytest -v tests
```

On Windows, use PowerShell from the repository root with Python 3.11.4 or newer:

```powershell
$testEnv = Join-Path $env:TEMP "data-science-project-tests"
python -m venv $testEnv
& "$testEnv\Scripts\python.exe" -m pip install -r tests/requirements.txt
& "$testEnv\Scripts\python.exe" -m pytest -v tests
```

Tests use local `origin/*` refs for the two template branches, falling back to
local branches if a remote ref is absent. Run `git fetch origin` first to test
the latest remote commits.

To use another Python for generated projects:

```bash
PROJECT_TEST_PYTHON=/absolute/path/to/python3.8 /tmp/data-science-project-tests/bin/python -m pytest -v tests
```

The test runner still requires Python 3.11.4 or newer. `PROJECT_TEST_PYTHON`
controls only generated projects' environments and builds; when unset, they
use the test runner's Python.

</details>

<details>
<summary>Test uncommitted templates and work across branches</summary>

The two independent template branches are `installable_imrad_project_cookiecutter`
and `imrad_project_cookiecutter`. They are not feature branches to merge into
`main`, which holds shared documentation and tests.

To test uncommitted work, set `PROJECT_TEST_SOURCES` to a directory containing
one subdirectory or symlink per template, named exactly like its branch:

```bash
PROJECT_TEST_SOURCES=/absolute/path/to/template-sources /tmp/data-science-project-tests/bin/python -m pytest -v tests
```

Create the test environment using the local instructions above first. Sources
are copied to temporary directories before testing.

When checking out local template branches, configure tracking:

```bash
git branch --set-upstream-to=origin/installable_imrad_project_cookiecutter installable_imrad_project_cookiecutter
git branch --set-upstream-to=origin/imrad_project_cookiecutter imrad_project_cookiecutter
```

A push from `main` does not push the template branches. For coordinated changes:

```bash
git push origin main installable_imrad_project_cookiecutter imrad_project_cookiecutter
```

</details>

<details>
<summary>Test release 1.1.0</summary>

In a separate clone, run the following from the repository root on Linux or
macOS, with `python` selecting Python 3.11.4 or newer. The release dependency file is `tests/requirements.txt`.

```bash
git fetch origin --tags
git checkout v1.1.0
python -m venv /tmp/data-science-project-release-tests
/tmp/data-science-project-release-tests/bin/python -m pip install -r tests/requirements.txt
release_sources=$(mktemp -d)
mkdir "$release_sources/installable_imrad_project_cookiecutter" "$release_sources/imrad_project_cookiecutter"
git archive installable-imrad-project-v1.1.0 | tar -x -C "$release_sources/installable_imrad_project_cookiecutter"
git archive imrad-project-v1.1.0 | tar -x -C "$release_sources/imrad_project_cookiecutter"
PROJECT_TEST_SOURCES="$release_sources" /tmp/data-science-project-release-tests/bin/python -m pytest -v tests
```

The fixed 1.1.0 release contains the earlier Linux/macOS test runner; Windows
support for the test runner was added afterward on `main`.

Dependencies are resolved at test time; the release does not include a lockfile
for third-party packages.

</details>
