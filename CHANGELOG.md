# Changelog — LogStream: Log & JSONL Viewer

## 1.0.1 (2026-12-10)
- Updated Marketplace title to **LogStream: Log & JSONL Viewer**.
- Zero-warning compatibility across IntelliJ Platform 2024.3 – 2026.1+ (migrated `FileEditorManager.openFile` / `openTextEditor` to `OpenFileDescriptor.navigate(true)`).
- Improved Light-Mode ANSI contrast handling for bright terminal colors.

## 1.0.0 (2026-12-09)
- Initial release for IntelliJ Platform 2024.3 – 2026.1+ (Pure JVM, zero native dependencies, dynamically unloadable).
- Multi-GB sparse-indexed `.log`, `.jsonl`, and `.ndjson` viewer with O(1) seek, UTF-16LE BOM support, and bounded per-line memory.
- Windows rotation-safe Live Tail with SHA-256 fingerprint rollover detection (`copytruncate` & rename safe).
- Zero-config auto-detection for JSONL/NDJSON, Log4j/Logback/SLF4J/Spring Boot, Python/Go/Java multiline stacktraces, Syslog, HTTP Access Logs, and ANSI SGR colors (contrast-safe in Dark & Light themes).
- Error Pattern Grouping (10k template cap + overflow bucket), clickable Level Timeline Histogram, ReDoS-safe Regex & Structured Field Queries.
- Structural Log Diff (`+ NEW`, `↑ SPIKE`, `✓ RESOLVED`, `↓ DROP`) with PR-safe Secret-Redacted Markdown Incident Reports (Bearer/JWT/AWS/Slack/Stripe/GCP/URL credentials/emails & `@mention` neutralization).
- Project View & Editor Tab actions (`Open in LogStream`, `Compare Logs with LogStream`, `Copy Error Summary (LogStream)`), native right-click context menus, and component-scoped keyboard shortcuts.
