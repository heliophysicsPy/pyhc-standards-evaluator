# PyHC Package Evaluation: SWVO

**Package**: SWVO  
**Version Evaluated**: 1.2.8 (`main` at commit `935b4eb`, 2026-09-18)  
**Repository**: https://github.com/GFZ/SWVO  
**Date**: 2026-09-16, re-evaluated 2026-09-21 against release 1.2.8  
**Evaluator**: Claude Fable 5.1; re-evaluation by Claude Opus 5  

## Standards Compliance Summary

| Standard | Grade | Status |
|----------|-------|--------|
| Community | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | Public GitHub development, contribution guide, and Contributor Covenant code of conduct all present |
| Documentation | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | Read the Docs site with numpydoc API reference; every public class and every non-dunder public function outside the deprecated `RBMDataSet` subpackage is documented, and 48 carry `Examples` |
| Testing | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | 700+ pytest tests, integration tests, 83% Coveralls coverage, CI matrix across Python 3.11–3.14 |
| Software Maturity | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | Installable, on PyPI with regular semver releases, ruff/ty enforced; Windows untested and heavy test data in repo |
| PHEP 3 | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | Python 3.11–3.14 supported and the PHEP 3 compliance checker passes with no errors |
| License | ![Good](https://img.shields.io/badge/Good-brightgreen.svg) | Apache‑2.0, permissive and OSI‑approved, REUSE‑compliant |

## Executive Summary

**SWVO** (Space Weather Virtual Observatory, GFZ Helmholtz Centre for Geosciences) meets every "must" across all six PyHC standard categories as of release 1.2.8. The package excels in testing and engineering hygiene: 713 pytest tests including cross‑source integration tests, 83% measured coverage, ruff and ty type checking enforced in CI and pre‑commit, and a steady cadence of semver releases to PyPI. Release 1.2.8 closed the two gaps identified in the 1.2.7 evaluation: docstrings were completed across the actively maintained code (every public class and every non-dunder public function outside `RBMDataSet` is now documented, and `Examples` sections went from 2 to 48), and the numpy, scipy, xarray, and matplotlib lower bounds were relaxed so the PHEP 3 compliance checker now passes with no errors. The `RBMDataSet` subpackage, which held most of the remaining docstring gaps, was formally deprecated in favour of `el_paso` rather than completed. SWVO fills a genuine niche by unifying access to Kp, Hp, Dst, F10.7, SuperMAG, OMNI, real‑time L1 solar wind, and GFZ ensemble forecast products behind a single reader interface.

## Detailed Assessment

### 1. Community ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

All required community sub‑standards are met: the code is developed openly on GitHub with a contribution guide and a Contributor Covenant code of conduct. Some functionality overlaps with other ecosystem tools, but the GFZ forecast products are unique.

- **Open Development**\*: ✅ Developed publicly at https://github.com/GFZ/SWVO since June 2025 with 84 pull requests (76 merged), 53 issues (50 closed), and external contributors (`DoctorRabbit55`, `Simon060899`, `Parvathy-jani`, `DmitriiGurev`, `xandrd`) alongside the core GFZ team.
- **Duplication**: ✅ SWVO is not a fork and reuses upstream clients where they exist (e.g., the MIDL reader wraps the official `csem-midl` package). Index and archival coverage overlaps substantially with GeospaceLAB, whose datahub already downloads GFZ Kp/ap (including the nowcast), GFZ Hpo (Hp30/Hp60), GFZ SN/F10.7, WDC Dst/AE/ASY‑SYM, and SuperMAG indices, and more loosely with PySPEDAS (`noaa_load_kp`, Kyoto Dst/AE, OMNI, ACE, DSCOVR), SpacePy (`spacepy.omni`), and HAPI clients. What is not available elsewhere in PyHC is the GFZ‑specific forecast and model products (Kp/Hp ensemble forecasts, SWIFT and ENLIL ensemble solar wind, PAGER plasmasphere, IMAP nowcast, MIDL merged L1 record) and the unified `BaseIO` reader interface.
- **Collaboration**\*: ✅ `CONTRIBUTING.md` (mirrored in the docs as a Contributing Guide) covers forking, branching, ruff/ty requirements, running tests, PR expectations, and states that ruff failures must be resolved and at least one maintainer must approve before merging. No issue or PR templates exist in `.github/`.
- **Code of Conduct**\*: ✅ `CODE_OF_CONDUCT.md` is the Contributor Covenant 2.x text with GFZ‑specific contact details.

### 2. Documentation ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

High‑level documentation is solid and published on Read the Docs with a numpydoc‑rendered API reference. Release 1.2.8 completed docstrings across the actively maintained code; the remaining gaps sit almost entirely in the deprecated `RBMDataSet` subpackage.

- **Docstrings**\*: ✅ AST analysis of `swvo/` at 1.2.8 finds docstrings on 40 of 59 modules, 39 of 52 public classes, and 96 of 135 public functions/methods, up from 30/59, 37/52, and 90/127 at 1.2.7. Excluding the deprecated `RBMDataSet` subpackage the picture is effectively complete: **38 of 38 public classes** and **79 of 97 public functions** are documented, and all 18 of those remaining are dunders (`__init__`, `__eq__`, `__post_init__`) or `@overload` type stubs of `enforce_utc_timezone`, none of which require their own docstring under numpydoc convention. The 11 undocumented modules outside `RBMDataSet` are all package `__init__.py` files. Within `RBMDataSet` (modules 2/10, classes 1/14, functions 17/38) the gaps remain, but the subpackage now carries an explicit `.. deprecated::` notice, a module-level deprecation message pointing to `el_paso`, and a runtime `DeprecationWarning` on instantiation, and is excluded from `ruff` and `ty` checks.
- **Docstring Content**\*: ✅ Of the 96 documented public functions, 70 have a `Parameters` section, 76 have a `Returns` section, and **48 now include an `Examples` section**, up from 2 at 1.2.7; `Examples` were added to the public `read()` and `download_and_process()` methods across the readers, as the previous evaluation recommended. The signature drift noted at 1.2.7 is fixed: `PlasmaspherePredictionReader` now documents `data_dir : Path, optional` matching its actual constructor, and its `Raises` section covers the `ValueError` raised when `PLASMASPHERE_OUTPUT_DIR` is unset.
- **Docstring Standards**\*: ✅ Existing docstrings consistently follow numpydoc conventions (see `swvo/io/base.py`, `swvo/io/kp/omni.py`), and `docs/conf.py` loads the `numpydoc` and `napoleon` Sphinx extensions.
- **High-Level Documentation**\*: ✅ `docs/index.rst` provides a README‑based overview, an autosummary API reference, a solar wind tutorial notebook, reference pages for OMNI variables and SuperMAG indices/substorm catalogues, a changelog, and the contributing guide. Only one tutorial exists; the README's per‑index reader table partly compensates.
- **Documentation Accessibility**\*: ✅ Documentation lives in `docs/` under version control and is built by `.readthedocs.yaml` at https://swvo.readthedocs.io/en/latest/ (confirmed live).

### 3. Testing ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

Testing is a clear strength: a large pytest suite with unit and integration tests, measured coverage, and CI across four Python versions. Some network‑dependent tests are flaky, which the project openly acknowledges.

- **Unit Tests**\*: ✅ 713 test functions across 38 test modules in `tests/`, one per reader (e.g., `test_kp_omni.py`, `test_wdc.py`, `test_omni_high_res.py`, `test_RBMDataset.py`), using fixture data and `pytest-mock`. A local offline run of the kp/dst/f10_7/hp/omni subsets gave 326 passed, 13 skipped, 1 xfailed.
- **Integration Tests**\*: ✅ The `read_*_from_multiple_models` test modules (87 tests total, 41 in `tests/io/solar_wind/test_read_solar_wind_from_multiple_models.py`) exercise fallback and ensemble combination across several readers, and `tests/io/omni/test_derived_compatibility.py` tests derived‑variable interplay.
- **Test Coverage**: ✅ Coverage is measured with `coverage` in `.github/workflows/tests.yml` and reported to Coveralls; the badge currently reads 83%. Note that `[tool.coverage.report] exclude_lines` in `pyproject.toml` excludes all `raise` and `logger.error` lines, which inflates the figure somewhat.
- **Automated Testing**: ✅ `tests.yml` runs ruff, ty, and pytest on Python 3.11, 3.12, 3.13, and 3.14 for every push and PR to `main`; `apptainer.yml` additionally runs the suite inside a container image. Four of the last ten `main` runs failed, all on live‑download tests (an IMAP row‑count assertion in `test_imap.py` and a `kp.gfz.de` connection timeout in `test_kp_niemegk.py`), reflecting the network flakiness noted in `CONTRIBUTING.md`.
- **System/Acceptance Testing**: ⚠️ Opt‑in live smoke tests exist (gated by `SWVO_RUN_LIVE_TESTS=1`, marked `@pytest.mark.network`), and the Apptainer workflow acts as an end‑to‑end deployment test, but there is no formal acceptance test suite.

### 4. Software Maturity ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

All "must" sub‑standards are met, with modern packaging, PyPI releases, and enforced linting/type checking. Dependency hygiene was substantially improved in 1.2.8; Windows support and repository weight remain the main areas for improvement.

- **Packaging**\*: ✅ PEP 621 `pyproject.toml` with a setuptools backend; `pip install swvo` and `uv pip install swvo` both work, and the package ships `py.typed`.
- **Releases**: ✅ **PyPI**: yes, 11 stable releases from 1.0.0 (2025‑08‑22) to 1.2.8 (2026‑09‑18), published automatically by `publish_pypi.yml` on GitHub releases, with release candidates (`1.2.7rc0`, `rc1`) tested first. **Conda**: no, `conda-forge/swvo` returns 404. Version is ≥1.0, consistent with the stable API.
- **Semantic Versioning**: ✅ `bumpver` is configured with `MAJOR.MINOR.PATCH[PYTAGNUM]`, and all git tags conform to that pattern.
- **OS Support**: ⚠️ Classifiers list only POSIX, Unix, and macOS; the CI matrix runs only on `ubuntu-latest`. The code uses `pathlib` throughout with no obvious POSIX‑only calls, so Windows may work, but it is neither claimed nor tested. On macOS 26.6 with Python 3.14, the ENLIL live-download test (`tests/io/solar_wind/test_enlil.py`) hung indefinitely: three forked `richpool` worker processes sat blocked on pipe reads for over seven minutes with no output and had to be killed. The `fork` start method combined with macOS system-proxy and DNS lookups in workers is a known fragility, so macOS is only partially validated.
- **Version Control**\*: ✅ Git on GitHub with 900+ commits, protected‑branch PR workflow, and Dependabot for pre‑commit hooks.
- **Coding Style**\*: ✅ `ruff check .` and `ruff format --check .` both pass cleanly on the evaluated commit (104 files), enforcing pycodestyle/pyflakes/isort rules at a 120‑character line length.
- **Static Analysis**: ✅ ruff and the `ty` type checker run in CI (`tests.yml`) and in `.pre-commit-config.yaml`, along with REUSE license‑header linting.
- **Dependencies**: ✅ Fixed in 1.2.8. Runtime dependencies are declared statically under PEP 621 and no longer bundle development tools: `pytest`, `pytest-mock`, `ruff`, `ty`, `pre-commit`, `reuseify`, and `ipython` have all been removed from the runtime list. A package that is never imported (`wget`) and a debugging aid (`icecream`) remain, and `richpool` transitively pulls in `pre-commit`, so there is still minor trimming available, but the substantive problem is resolved.
- **Binaries**: ⚠️ `tests/` holds 137 MB of fixture data including a 28 MB NetCDF file (`tests/io/RBMDataSet/data/ARASE/...T89.nc`) and dozens of 2–3 MB OMNI CSVs; git history also contains several 31 MB CSVs under a former `.swvo/` directory, giving a 256 MB `.git`. A Jupyter notebook is committed at `docs/examples/solar_wind_example.ipynb`, which the standard discourages. The fixtures are also shipped in the PyPI sdist, which is 59.7 MB versus a 0.2 MB wheel.

### 5. PHEP 3 (Python & Upstream Package Support) ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

Fully compliant as of 1.2.8. Python version support was already compliant and new upstream versions are adopted promptly; the dependency lower bounds flagged at 1.2.7 have been relaxed and the PyHC PHEP 3 Compliance Checker now passes with no errors. See [PHEP 3](https://doi.org/10.5281/zenodo.17794207) for full policy details.

- **Python Version Support**: ✅ `requires-python = ">=3.11"` with classifiers and a CI matrix for 3.11, 3.12, 3.13, and 3.14, covering every minor release in the 36‑month window (3.12 through 3.14). The checker notes 3.11 may now be dropped but this is not a violation.
- **Upstream Package Support**: ✅ Release 1.2.8 relaxed the flagged lower bounds to exactly the checker's suggestions: `numpy>=2.4.2` → `numpy>=2.2`, `scipy>=1.17.0` → `scipy>=1.15`, `xarray>=2025.1.0` → `xarray>=2024.10`, and `matplotlib>=3.10.8` → `matplotlib>=3.10`. Running the [PHEP 3 Compliance Checker](https://github.com/heliophysicsPy/pyhc-actions) against `pyproject.toml` at 1.2.8 now reports **0 errors and 1 warning**, the warning being the advisory note that Python 3.11 may be dropped, which is not a violation. The project also adopted the `phep3-compliance@v1` and `pyhc-env-compat@v1` actions into its CI, so future pins are checked automatically. Relaxing the floors was verified safe before the change: the full suite was run on Python 3.12 with numpy 2.2.6, scipy 1.15.3, xarray 2024.10.0, matplotlib 3.10.0, and pandas 2.3.3 installed, giving 900 passed, 19 skipped, 1 xfailed, 1 xpassed, and 1 network test deselected, identical to the outcome on the locked versions. `astropy>=7.2.0` (Nov 2025) and `sunpy>=7.0.5` (Mar 2026) remain aggressive, though neither is a PHEP 3 core package.
- **New Version Adoption**: ✅ No upper bounds are set, and `uv.lock` (used by CI via `uv sync --locked`) resolves to current feature releases of numpy, scipy, pandas, matplotlib, xarray, and astropy, all released within the past six months. The relaxed lower bounds do not change this, since they set a floor rather than a ceiling.

### 6. License ![Good](https://img.shields.io/badge/Good-brightgreen.svg)

The project uses the permissive, OSI‑approved Apache‑2.0 license with full REUSE/SPDX compliance.

- **License Exists**\*: ✅ `LICENSES/Apache-2.0.txt` is present, declared via `license = "Apache-2.0"` and `license-files` in `pyproject.toml`, and every source file carries an SPDX header checked by `reuse_compliance.yml`. GitHub's license detector does not recognize the `LICENSES/` layout (the API reports `licenseInfo: null`), so a root‑level `LICENSE` copy would improve discoverability.
- **License Type**: ✅ Apache‑2.0 is a permissive license suitable for open source scientific software (PyHC's examples are BSD variants, but Apache‑2.0 is equally permissive and adds an explicit patent grant).
- **OSI Approved**: ✅ Apache License 2.0 is OSI‑approved.

*(\* = "must")*

## Recommendations

### 🔴 "Musts"
*These must be addressed to meet minimum PyHC standards*

**None outstanding.** Both "must" items raised against 1.2.7 were addressed in 1.2.8:

1. ~~**Complete docstring coverage**~~ — done for the actively maintained code. Every public class and every non-dunder public function outside `RBMDataSet` is now documented. The `RBMDataSet` gaps were resolved by deprecating the subpackage in favour of `el_paso` rather than by documenting it, which is an acceptable resolution.
2. ~~**Add examples and complete sections in existing docstrings**~~ — done. `Examples` sections went from 2 to 48, covering the public `read()` and `download_and_process()` methods, and the `PlasmaspherePredictionReader` signature drift was fixed.

### 🟡 "Shoulds"
*Important for package quality but not blocking compliance*

1. ~~**Relax core dependency lower bounds to satisfy PHEP 3**~~ — done in 1.2.8, and both `phep3-compliance@v1` and `pyhc-env-compat@v1` were added to CI. A job that actually installs the minimum versions would still be worth adding so the bottom of the supported range stays tested. `astropy` and `sunpy` floors remain aggressive.
2. ~~**Separate development dependencies from runtime dependencies**~~ — largely done in 1.2.8. Remaining trims: `wget` is still declared but never imported, `icecream` is a debugging aid, and `richpool` transitively pulls `pre-commit` into any install.
3. **Fix the macOS forked-worker hang and add Windows/macOS to CI**: Switch the ENLIL download pool to the `spawn` start method or a thread pool so system-proxy and DNS lookups do not run in forked children on macOS, then run the test suite on `windows-latest` and `macos-latest` in `tests.yml`, then add `Operating System :: Microsoft :: Windows` (or `OS Independent`) to the classifiers.
4. **Publish to conda-forge**: Submit a recipe to `conda-forge/staged-recipes` so users in conda environments can install `swvo` without pip.
5. **Reduce repository weight**: Trim or generate the large test fixtures (the 28 MB ARASE NetCDF and monthly OMNI CSVs) to minimal samples, or host them externally and download them during CI; consider moving `docs/examples/solar_wind_example.ipynb` to a separate examples repository or converting it to a Sphinx‑Gallery `.py` script.

### 🟢 Suggested Improvements
*Enhancements that would strengthen the package*

1. **Add a root‑level `LICENSE` file** (a copy of `LICENSES/Apache-2.0.txt`) so GitHub and PyPI license detection recognize the project as Apache‑2.0.
2. **Add GitHub issue and pull request templates** under `.github/ISSUE_TEMPLATE/` to guide bug reports and feature requests.
3. **Stabilize network‑dependent tests**: Mark all live‑download tests with `@pytest.mark.network` and skip them by default in CI (as already done for OMNIWeb), so `main` builds don't fail on upstream data‑service changes.
4. **Tighten coverage exclusions**: Remove the blanket `"raise"` and `"logger.error"` entries from `[tool.coverage.report] exclude_lines` so the reported 83% reflects error‑handling paths too.
5. **Expand tutorials**: Add short guides for the Kp/Hp ensemble forecasts, SuperMAG, and plasmasphere readers alongside the existing solar wind notebook.

## Conclusion

SWVO meets PyHC's "must" requirements across all six standard categories as of release 1.2.8, and earns a "Good" grade in each. It is a well‑engineered, actively maintained package with a particularly strong testing and automation setup for a project of its age. The two gaps identified against 1.2.7 were both closed in the space of a fortnight: the dependency floors were relaxed to the PHEP 3‑suggested versions (which also made SWVO installable alongside the rest of the PyHC Environment), and docstrings were completed across the maintained code with `Examples` added to the reader APIs. The maintainers additionally adopted the `phep3-compliance@v1` and `pyhc-env-compat@v1` actions into CI, which should keep both from regressing.

What remains is entirely in "should" and "suggested" territory: Windows and macOS are still untested in CI, the repository carries 137 MB of test fixtures, there is no conda-forge recipe, and GitHub's license detector still does not recognise the `LICENSES/` layout without a root‑level `LICENSE` copy. None of these block compliance. SWVO stands as a strong example of a modern PyHC package.
