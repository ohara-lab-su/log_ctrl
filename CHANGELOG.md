# CHANGELOG

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/ohara-lab-su/log_ctrl/blob/main/CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://github.com/ohara-lab-su/log_ctrl/blob/main/CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Flog_ctrl-181717?logo=github)](https://github.com/ohara-lab-su/log_ctrl/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/log_ctrl/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

## v0.0.8 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.7 (2026-12-22)

- Use the Python selected by `python` when running Python files directly.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.6 (2026-12-22)

- Exposed the installed distribution version through the package
  `__version__` and `version.py`'s `version()`. Manage the version in
  pyproject.toml.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

- Added a type update entry point for the shared Factory using the existing
  device registration. Run `install-pyi.py` as a module or directly.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.5

- On Python 3.7 and later, installing `log-ctrl` also installs
  `device-proxy-factory>=0.0.1`. Install `grpc_frame` separately for gRPC.
- The log reader, server and both clients now evaluate annotations at
  definition time. Log access and public method calls are unchanged.
- Added documentation, repository and issue links to the package metadata.

## v0.0.4

Organized the manuals and API references by language on GitHub Pages.

## v0.0.2

Standardized the distribution name as `log-ctrl`. The Python import name
remains `log_ctrl`.

## v0.0.1

Preparation for publication on PyPI.

### Changes

- Prepared the package for publication on PyPI.
- Added the English README (`README.en.md`).
- Added the changelog.
- Added a Japanese changelog (`CHANGELOG.md`) and an English changelog (`CHANGELOG.en.md`).

There are no functional changes in this version.

## v0.0.0

Initial version.

### Implemented

- Read-only access to a log directory through `LogCtrl`.
- Discovery of `log_name` values from current and rotated log files.
- Retrieval of rotation dates for a specified `log_name`.
- Existence checks for current and date-specific log files.
- `tail()` for retrieving the end of a log.
- `raw_files()` for listing files under the log directory as relative
  paths.
- `read()` for retrieving log files as `bytes`.
- `read_raw()` for retrieving a file specified by a relative path as
  `bytes`.
- Path validation to prevent access outside the configured log
  directory.
- An independent log gRPC server based on `grpc_frame`.
- Chunked log-file transfer using `StreamCall`.
- Synchronous gRPC client `SyncLogGrpcClient`.
- Asynchronous gRPC client `AsyncLogGrpcClient`.
