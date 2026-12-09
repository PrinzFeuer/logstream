# Privacy Policy — LogStream for JetBrains IDEs

**Effective Date:** December 9, 2026  
**Vendor:** PrinzFeuer (`volker@bugl.tech`)

## 1. 100% Local Processing & Zero Telemetry

LogStream processes all `.log`, `.jsonl`, `.ndjson`, and rotated log files **exclusively on your local machine**.

- **No file contents, log lines, stacktraces, timestamps, or query strings are ever transmitted** to PrinzFeuer or any third-party server.
- **No analytics, usage tracking, telemetry, or crash reporting** is collected by LogStream.
- **PR-Safe Redaction by Default:** Built-in Markdown report exports automatically mask Bearer tokens, JWTs, AWS keys, GitHub tokens, URL passwords, and email addresses locally before copying to your clipboard.

## 2. Licensing & Payment Processing

If you start a 14-day free trial or purchase a LogStream Pro license through JetBrains Marketplace, licensing and billing are handled solely by **JetBrains s.r.o.** via the IDE's native `LicensingFacade`. LogStream verifies the cryptographic license stamp locally and receives no payment or personal data directly.

## 3. Local Files

LogStream reads local log files read-only via short-lived `FileChannel` handles (so log rotation is never blocked) and stores non-local archive/VFS preview copies only temporarily inside your IDE's local system directory (`<IDE system path>/logstream`), deleting them automatically when the editor closes.

## 4. Contact

Questions regarding privacy: `volker@bugl.tech`
