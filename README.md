# Typora Themes Manager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[English](README.md) | [简体中文](README.zh-CN.md)**

A local, zero-dependency installer for [Typora](https://typora.io/) themes from any GitHub repository: **fetch package → security scan → baseline manifest comparison → selective install → report**. Python standard library only.

The install package is resolved through an automatic fallback chain, so repositories without zipped releases also work:

1. **Release archive** — a zip or tar-family asset of the latest release (7z/rar cannot be unpacked with the standard library and are skipped with a notice).
2. **Release loose files** — CSS/font files attached to a release directly.
3. **Source tree** — the repository's default branch, for repositories with no usable release assets; only install-relevant files are downloaded.

If none of them works, **manual match** lets you pick local theme files (web console file picker or the `match` command). They are aligned by content hash against all releases (newest first) and the source tree, so files from any historical version also match.

A manually matched repository is managed by its recorded structure: updates overwrite only the files you have not customized, missing files are restored, and uninstall / clean reinstall scope strictly to the recorded files. Update checks compare the recorded hashes against the repository side — never the local files — so your customizations are never flagged as outdated. Files added upstream are not adopted automatically; re-run a manual match to register them.

### Quick start

Requires Python **3.8+** (Windows / macOS / Linux).

- **Windows** — double-click `start-manager.bat`
- **macOS** — double-click `start-manager.command` (if Gatekeeper blocks it: right-click → Open)
- **Linux** — run `bash start-manager.command`

The web console starts at `http://127.0.0.1:17888/` and opens your browser. Paste a theme repository URL — e.g. `https://github.com/sumruler/typora-theme-phycat` — and click **Add repo**. The console and CLI are bilingual (English / 简体中文).

### Command line

```bash
python theme_manager.py                 # start the web console (default)
python theme_manager.py list            # list repos and install status (read-only)
python theme_manager.py check [ID ...]  # check latest versions (no install)
python theme_manager.py install ID      # install / update
python theme_manager.py uninstall ID    # uninstall (backs up first)
python theme_manager.py add <URL>       # register a repo
python theme_manager.py match ID FILE... # manually match local files by hash
python theme_manager.py remove ID       # unregister
python theme_manager.py reset-config    # restore defaults (backs up repos.json, keeps repos)
```

Run `--help` for all options (`--mode clean`, `--update-manifest`, `--allow-remote-host`, `--allow-unsafe`, `--scan-scope all`, `reset-config --full`, `--lang`, …). Exit codes: `0` success · `1` download/query failure · `2` security scan failed · `3` install failed · `4` manifest mismatch · `5` paused: confirmation required (remote hosts or unsafe behavior; nothing was written).

### Safety

- Script files (`.sh`, `.command`, `.ps1`, `.bat`, `.cmd`, …) are whitelisted: they are counted and listed in the report, but never extracted, installed, executed or content-scanned — even when they sit inside an asset directory (asset slots accept only fonts/images/media/CSS/SVG).
- Only files that will actually be installed are content-checked. Everything else in the archive (docs, scripts, unused asset folders) is counted but never read, so an uninstalled demo page or font bundle cannot trigger a confirmation.
- The scan scope is switchable at the top of the console: **theme files only** (default, fewest prompts) or **full package** (uninstalled demo pages, scripts and docs are read too). The choice persists in `settings.scan_scope` of `repos.json`; the CLI equivalent is `--scan-scope`.
- Installed CSS and SVG are scanned for remote hosts they would make Typora contact (such themes expose your IP address and usage times). Remote font bundles count too: once they are part of the install set, their hosts appear in the same dialog.
- Both risks are reviewed in **one confirmation dialog** with two buttons; the wording adapts to the case (remote connections only, unsafe behavior only, or both). Continuing records the findings in the report; cancelling writes nothing at all.
- A corrupted archive or a path-traversal entry always aborts the install and cannot be waived by confirmation.
- The package's file list is compared against a local baseline; unexpected changes cancel the install until you confirm them.
- Only theme CSS and assets are written; every removal is backed up first and never touches other repos' themes.
- Bridge files such as `github.user.css` override Typora's built-in themes and are not themes themselves: they are never counted, installed, adopted or removed.
- Manual match writes records only (structure, hashes, timestamps) under the repo's own data directory — the themes directory is never touched.
- A broken `repos.json` is recoverable: **Reset defaults** in the console (or `reset-config`) backs up the file, then resets `settings` while keeping repo registrations and your language choice; if the file cannot be parsed at all, a full default config is written.

### License

Released under the [MIT License](LICENSE).
