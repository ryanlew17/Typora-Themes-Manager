# Typora Themes Manager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[English](README.md) | [简体中文](README.zh-CN.md)**

A local, zero-dependency installer for [Typora](https://typora.io/) themes from any GitHub repository: **fetch package → security scan → baseline manifest comparison → selective install → report**. Python standard library only.

### Quick start

Requires Python **3.8+** (Windows / macOS / Linux).

- **Windows** — double-click `start-manager.bat`
- **macOS** — double-click `start-manager.command` (if Gatekeeper blocks it: right-click → Open)
- **Linux** — run `bash start-manager.command`

The web console starts at `http://127.0.0.1:17888/` and opens your browser. Paste a theme repository URL — e.g. `https://github.com/sumruler/typora-theme-phycat` — and click **Add repo**. The console and CLI are bilingual (English / 简体中文).

### Where the theme comes from

The package is resolved automatically, so repositories without zipped releases work too:

1. **Release archive** — zip or tar-family asset of the latest release (7z/rar cannot be unpacked and are skipped with a notice).
2. **Release loose files** — CSS/font files attached to a release directly.
3. **Source tree** — the repository's default branch; only install-relevant files are downloaded.

If none of these works, **manual match** (the `match` command or the console's file picker) aligns your local theme files with any release or the source tree by content hash. Matching only records; it never touches the themes directory. A matched repository is then managed by its records: updates never overwrite files you customized, uninstall and clean reinstall touch only the recorded files, and files added upstream are registered by running a match again.

### Command line

```bash
python theme_manager.py                 # start the web console (default)
python theme_manager.py list            # list repos and install status (read-only)
python theme_manager.py check [ID ...]  # check latest versions (no install)
python theme_manager.py install ID      # install / update
python theme_manager.py uninstall ID    # uninstall (backs up first)
python theme_manager.py add <URL>       # register a repo
python theme_manager.py match ID FILE... # match local files by hash
python theme_manager.py remove ID       # unregister
python theme_manager.py reset-config    # restore default settings (backs up repos.json, keeps registered repos)
```

`--help` lists all options (`--mode clean`, `--update-manifest`, `--scan-scope`, `--lang`, …). Exit codes: `0` success · `1` download/query failure · `2` security scan failed (corrupted archive or path traversal) · `3` install failed · `4` manifest mismatch · `5` paused, waiting for your confirmation.

### GitHub rate limits

The program automatically uses a local `GITHUB_TOKEN` environment variable (falling back to `GH_TOKEN` when it is unset or blank) for GitHub requests — no configuration change needed. Authenticated GitHub API quota is 5000 requests per hour versus 60 anonymous, avoiding the common `403 rate limit exceeded`. Set it in your launch environment or shell profile (for example `export GITHUB_TOKEN=...` in `~/.zshrc`); the token is only sent to GitHub hosts, never to other remote hosts referenced by a theme. Without a token the rate-limit fallback chain still runs, but some release assets may not be resolvable.

### Safety

- Scripts and executables inside a package are never run or installed.
- Before anything is written, a single confirmation lists the remote hosts the theme would contact and any unsafe behavior found; cancelling writes nothing. By default only the files that will be installed are checked — switch to **Full package** at the top of the console to check everything.
- The package's file list is compared with a local baseline; unexpected changes cancel the install until you confirm.
- Only theme CSS and assets are written; every removal is backed up first, and other repos' themes are never touched.
- A corrupted archive or a path-traversal entry always aborts the install.

### License

Released under the [MIT License](LICENSE).
