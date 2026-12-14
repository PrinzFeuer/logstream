# LogStream: Log & JSONL Viewer

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/37219?label=JetBrains%20Marketplace&color=d97706)](https://plugins.jetbrains.com/plugin/37219)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/37219?label=Downloads)](https://plugins.jetbrains.com/plugin/37219)
[![Rating](https://img.shields.io/jetbrains/plugin/r/rating/37219?label=Rating)](https://plugins.jetbrains.com/plugin/37219)

**[Install from JetBrains Marketplace →](https://plugins.jetbrains.com/plugin/37219)**

**Open multi-GB `.log`, `.jsonl`, and `.ndjson` files in milliseconds — with Windows rotation-safe Live Tail, ANSI colors, multiline stacktraces, Level Timeline Histogram, Error Pattern Grouping, and PR-Safe Structural Log Diff — directly inside IntelliJ IDEA, PyCharm, WebStorm, Rider, GoLand, DataGrip, and PhpStorm.**

100% local · Zero telemetry · Pure JVM (zero native DLLs, dynamically unloadable without IDE restart) · Never hijacks your Text Editor, Find-in-Files, or Ideolog.

![LogStream Structural Log Diff](./docs/screenshots/01_logstream_structural_diff_dark.png)

---

## Why LogStream?

Developers inspect massive production logs, JSONL/NDJSON microservice streams, CI build logs, and rotated rollovers daily — yet IDE editors freeze past 20 MB, require brittle custom regex configs, lock Windows log rotation, and offer no way to structurally diff error patterns between two releases.

- **Multi-GB Instant Paging:** Sparse 256-entry / 1 MB checkpoint indexing opens huge logs in milliseconds without loading them into RAM — with O(1) seek and bounded per-line memory even on 50 MB single-line payloads.
- **Zero-Config Auto-Detection:** Automatically parses JSONL / NDJSON (with extracted field columns), Log4j / Logback / SLF4J / Spring Boot, Python/Go/Java multiline stacktraces, Syslog, HTTP Access Logs, UTF-16LE BOM PowerShell logs, and ANSI SGR colors.
- **Windows Rotation-Safe Live Tail:** Follows live logs via short-lived `FileChannel` reads and SHA-256 fingerprint rotation detection (`copytruncate` & rename rollover safe — never locks log files).
- **Level Timeline Histogram & Error Pattern Grouping (Pro):** Deduplicates 100,000+ errors into normalized templates (UUIDs, IPs, hex hashes, durations, `cart_<NUM>` / `shard-<NUM>` IDs stripped) with clickable spike buckets.
- **Structural Log Diff & PR-Safe Incident Reports (Pro):** Compare two releases in Project View (`Compare Logs with LogStream`) or Git Log to spot `+ NEW` errors, `↑ SPIKE` regressions, and `✓ RESOLVED` patterns — with automatic secret redaction (Bearer/JWT/AWS/Slack/Stripe/GCP/URL passwords/emails & `@mention` neutralization) ON by default.
- **Hardened Against Hostile Logs:** Strips OSC 8/52 escape sequences, visibly escapes Bidi Trojan-Source overrides (`⟨U+202E⟩`), bounds JSON nesting depth (64), enforces per-entry ReDoS timeouts (200 ms), and disables Swing HTML rendering everywhere.

![LogStream 100k JSONL Viewer & Timeline Histogram](./docs/screenshots/02_logstream_100k_jsonl_dark.png)

---

## Keyboard Shortcuts & Context Menus

All shortcuts are strictly component-scoped (zero global IDE keymap conflicts):

| Action | Shortcut |
|---|---|
| Focus live search | `Ctrl+F` (`Esc` to clear) |
| Inspect full entry / Pretty JSON / Stacktrace | `Alt+Enter` / Double-click |
| Reload & re-index file | `F5` |
| Previous / Next page | `Alt+PageUp` / `Alt+PageDown` |
| Jump to page number | `Ctrl+Alt+G` |
| Copy selection as raw log lines | `Ctrl+C` |
| Copy selection as JSONL (Pro) | `Ctrl+Shift+C` |
| Open grid context menu | Right-click |
| Open rotated log (`.log.1`, `.out`, `.jsonl`) | Right-click in Project View / Editor Tab → **Open in LogStream** |
| Compare two log files structurally | Select 2 files in Project View → Right-click → **Compare Logs with LogStream** |
| Copy PR-safe Error Summary (Pro) | Right-click in Project View / Editor Tab → **Copy Error Summary (LogStream)** |

---

## Free vs. Pro (14-Day Free Trial Included)

| Feature | Free (Forever, No Popups) | Pro |
|---|---|---|
| Unlimited multi-GB `.log`, `.jsonl`, `.ndjson` & rotated log viewer | Yes | Yes |
| Windows rotation-safe Live Tail, ANSI colors & multiline stacktraces | Yes | Yes |
| JSONL auto-extracted columns, Level Pills, live substring search, Cell Inspector | Yes | Yes |
| Copy Raw & Copy Redacted (PR-Safe), Open Line in Text Editor Tab | Yes | Yes |
| Timeline Histogram overview & Diff summary + 5-pattern preview | Yes | Yes |
| ReDoS-safe Regex & Structured Field Queries (`service=payments latency_ms>800`) | — | Yes |
| Error Pattern Grouping & Clickable Timeline Bucket Filtering | — | Yes |
| Full Structural Log Diff & 1-Click PR-Safe Redacted Markdown Reports | — | Yes |
| Export as Markdown / JSONL / RFC-4180 CSV | — | Yes |

---

## Support & Links

- **JetBrains Marketplace:** [LogStream: Log & JSONL Viewer](https://plugins.jetbrains.com/plugin/37219)
- **Website:** [https://prinzfeuer.github.io/logstream/](https://prinzfeuer.github.io/logstream/)
- **Report a Bug:** [Open a Bug Report](https://github.com/PrinzFeuer/logstream/issues/new?template=bug_report.md)
- **Feature Request:** [Request a Feature](https://github.com/PrinzFeuer/logstream/issues/new?template=feature_request.md)
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **License Agreement (EULA):** [EULA.md](./EULA.md)
- **Changelog:** [CHANGELOG.md](./CHANGELOG.md)

---

### More JetBrains Plugins by PrinzFeuer
- **[SheetDiff: XLSX Editor & Diff](https://plugins.jetbrains.com/plugin/37205)** — Lossless `.xlsx`/`.xlsm`/`.xls` editor & structural Git diff
- **[ParquetDiff: Avro Viewer & SQL](https://plugins.jetbrains.com/plugin/37217)** — Unlimited `.parquet`/`.avro` viewer, DuckDB SQL console & Schema/Row Git diff
- **[SQLiteDiff: DB Viewer & Editor](https://plugins.jetbrains.com/plugin/37218)** — Zero-config SQLite 3 browser, WAL-safe transactional editor & Schema/Row Git diff
