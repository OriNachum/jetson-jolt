# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repo is **`jetson-jolt`** — a pure-Python [Click](https://click.palletsprojects.com/) CLI (published to PyPI as `jetson-jolt`) that **sets up and configures NVIDIA Jetson devices**: Docker + NVIDIA runtime, swap/zRAM, NVMe SSD, power mode, and the desktop GUI. It probes hardware, writes an environment profile, and applies host configuration.

It is **not** a container-build framework. Despite the directory being named `jetson-cli` and some stale references (see "Stale references" below), there is **no `jetson-containers/` submodule here** — that framework lives in separate repos in the workspace (`jetson-containers-nv`, `jetson-containers-dusty`). Commands like `jetson-containers build pytorch` belong to those repos, not this one. Don't try to build containers from here.

History: commit `feat(framework): migrate to python` rewrote a set of bash scripts into the Python SDK below; `chore(jolt); rename to jetson-jolt` renamed the package. The original bash scripts are preserved in `scripts/` but are **legacy reference** — the CLI no longer shells out to them.

## Common commands

```bash
# Dev install (editable, with test/lint tools)
pip install -e ".[dev]"

# Run the CLI
jetson-jolt --help
jetson-jolt probe                 # analyze the system (table | --output json|yaml | --save FILE | --tests a,b)
jetson-jolt init                  # write an environment profile (.env)
jetson-jolt setup                 # full setup (--skip-docker/--skip-swap/--skip-ssd, --interactive/--non-interactive)
jetson-jolt configure docker      # one component: docker | swap | ssd | power | gui
jetson-jolt status                # status table (--format json)
jetson-jolt disable-zram          # stop+disable nvzramconfig and active zRAM devices
```

### Running off a Jetson (dev machines / CI)
The CLI group warns when it can't detect Jetson hardware. Set this to silence it and exercise the read-only/status paths anywhere:
```bash
JETSON_JOLT_SKIP_PLATFORM_CHECK=1 jetson-jolt status --format json
```

### Tests
```bash
pytest tests/                                                   # the real suite (unittest-style, under tests/)
pytest tests/ --cov=jetson_jolt --cov-report=xml               # with coverage (matches CI)
pytest tests/test_sdk.py::TestStorageManager::test_parse_size_to_bytes   # a single test
python -m unittest tests.test_sdk.TestSystemManager -v          # unittest runner alternative
python test_migration.py                                        # standalone migration smoke-script (see note)
```
`pytest` only collects `tests/` (see `[tool.pytest.ini_options] testpaths`). The root-level **`test_migration.py` is NOT collected by pytest** — it's a hand-run smoke script that prints results; run it directly. The `tests/test_sdk.py` cases only call read-only manager methods, so they pass on non-Jetson hardware.

### Lint / format (CI enforces all of these against `jetson_jolt/`)
```bash
black jetson_jolt          # line-length 88; CI runs `black --check`
isort jetson_jolt          # black profile; CI runs `isort --check-only`
flake8 jetson_jolt         # CI hard-fails on E9,F63,F7,F82; other findings are warnings
bandit -r jetson_jolt      # CI: medium severity + medium confidence, non-zero exit on findings
```

## Architecture

Two layers: a thin **CLI** and a reusable **SDK**.

- **`jetson_jolt/cli.py`** — the Click command group and every subcommand. It does presentation only: spins a Rich `Progress`, calls one or more SDK managers, and renders their results. The group-level callback runs `check_jetson_platform()` and warns (doesn't abort) when off-Jetson. `--version` reads `__version__` from `jetson_jolt/__init__.py`.

- **`jetson_jolt/sdk/`** — five manager classes, exported from `sdk/__init__.py`:
  - `SystemManager` (`system.py`) — `probe_system()`, `format_probe_results()`, `create_env_profile()`, `load_config()`, plus `_get_platform_info()` / `_get_jetson_specific_info()`. The largest module; owns probing and profile generation.
  - `DockerManager` (`docker.py`) — `setup_docker()`, `is_docker_installed()`, NVIDIA-runtime + data-root-on-NVMe configuration.
  - `StorageManager` (`storage.py`) — `setup_swap_file()`, `configure_nvme_ssd()`, `disable_zram()`, `get_storage_info()`.
  - `PowerManager` (`power.py`) — `get/set_power_mode()`, `get_available_power_modes()`, thermal/consumption info.
  - `GUIManager` (`gui.py`) — `configure_gui()`, `get_gui_status()`, display/desktop-session detection.

  **Result protocol (important):** SDK methods return a plain `dict` with a `status` key — one of `success | warning | error | info | cancelled` — plus a `message` and an optional `details` list. The CLI branches on `status` to pick the icon/color and decides exit code (any `error` → `sys.exit(1)`). When adding or changing a manager method, keep this shape; the CLI depends on it.

- **`jetson_jolt/utils.py`** — `check_jetson_platform()` / `get_jetson_info()` (inspect `/proc/device-tree/model`, `/etc/nv_tegra_release`, `nvcc`), `ensure_root()`, `format_size()`, and `get_script_path()`/`run_script()` (legacy helpers that still locate bash scripts in the package or repo `scripts/` dir — vestigial from the bash era).

- **`scripts/`** — legacy bash scripts (`configure-*.sh`, `probe-system.sh`, `create-env-profile.sh`, `setup-system.sh`) kept for reference, plus **`scripts/system-config.yaml`**, the declarative config schema (`*.should_run: ask|yes|no`, swap size/path, power mode `0`/`1`/`2`, etc.) that mirrors what `setup`/`configure` honor.

## Versioning & release

- **Source of truth: `jetson_jolt/__init__.py` `__version__`** (currently `0.8.0`). `setup.py` reads it by parsing that line; `cli.py` imports it. Bump it there.
- **Conflict to be aware of:** `pyproject.toml` declares `dynamic = ["version"]` via `setuptools_scm` (`write_to = "jetson_jolt/_version.py"`), but nothing actually consumes `_version.py` and `__init__.py` is hardcoded. So the setuptools_scm path is effectively dead — don't rely on it; edit `__init__.py`. The repo also still ships **both** `setup.py` and `pyproject.toml`.
- **Release is automated** (`.github/workflows/release.yml`): every push to `main` runs `bump2version` on `__init__.py` (bump type auto-inferred from recent commit messages — `breaking`/`major` → major, `feat`/`feature`/`minor` → minor, else patch; overridable via `workflow_dispatch`), tags, builds, creates a GitHub release, and publishes to PyPI. There is **no `.bumpversion.cfg`** — the workflow passes `--current-version` inline.

## CI

`.github/workflows/ci.yml` runs the test/lint matrix on Python **3.8–3.12**, smoke-tests `jetson-jolt --version` / `--help`, and uploads coverage to Codecov. `test-install.yml` validates `pip install jetson-jolt` from PyPI (and in a Docker image) on every published release.

## Stale references (don't be misled)

Several files still assume the old jetson-containers-submodule layout that **no longer exists in this repo**:
- `ci.yml` checks out with `submodules: recursive` and shellchecks `jetson-containers/scripts/` — both no-ops/errors here since there's no submodule.
- `_config.yml` (a GitHub Pages / `jekyll-seo-tag` config for the project's docs site) describes the project as building containers "using the jetson-containers framework."

Treat this repo as the standalone `jetson-jolt` host-setup CLI. If you touch CI, the dangling `jetson-containers/` shellcheck step is a candidate for cleanup.
