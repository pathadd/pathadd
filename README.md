# Pathadd

A restrained, local-first desktop app, web toolkit, and browser extension suite built for people who care about control over their content.

**Zero ads. Zero tracking scripts. Zero silent uploads.**

---

## Desktop App (Windows 10 / 11 · 100% Offline)

- **[PathAdd Desk](https://pathadd.com/en/tools/desk/)** · **[Microsoft Store (v1.0.72.0)](https://apps.microsoft.com/detail/9ngrhkndbmc9)** · `winget install 9NGRHKNDBMC9`  
  A 100% offline Windows utility that combines **Everything-speed filename search** with **multi-core content search**, **offline RapidOCR**, **privacy scrubbing**, and an **AES-256-GCM password vault**:
  - **Smart SSD/HDD Scheduling & Millisecond Lookup**: UAC-free NTFS volume & USN journal tracking across millions of files.
  - **Full-Text Search (SQLite FTS5 + ~1.5s Folder Watcher)**: Search inside PDFs, Office docs, source code, logs, PLC (`.st`/`.scl`/`.l5x`), FPGA (`.v`/`.sv`/`.vhd`/`.xdc`), and CNC/CAD text (`.nc`/`.gcode`/`.dxf`/`.step`).
  - **Offline RapidOCR**: Extract & index text locally from pasted screenshots, PNG/JPG/BMP images, and scanned PDFs (up to 40 pages).
  - **Local Privacy & Cleanup**: Large-file discovery (safe Recycle Bin delete), pre-open file inspector, EXIF/GPS & PDF metadata scrubber, 1 GiB file encryption (`PAPFILE1`), and an offline AES-256-GCM password vault.
  - **7-Day Full-Featured Trial**: Includes a friendly read-only grace mode afterward—indexed search and your password vault remain permanently readable.

---

## Browser Extensions (Markdown to Word & PDF)

- **[Chrome Web Store — Pathadd: Markdown to Word](https://chromewebstore.google.com/detail/pathadd-%E2%80%94-markdown-to-wor/gllomoipeokhaggeeocbnncojigfmbip)** ([Open-Source Repo](https://github.com/pathadd/markdown-to-word-extension))
- **[Microsoft Edge Add-ons — Markdown to Word & PDF](https://microsoftedge.microsoft.com/addons/detail/habbfabgmjnjfaaacneipgifhbageeje)**  
  Manifest V3, zero remote scripts, and strict client-side execution. Converts Markdown and AI responses (ChatGPT / Claude / DeepSeek) with native editable Word equations (OMML), matrices, tables, and Mermaid diagrams into real `.docx` files or offline PDFs.

---

## Web Tools ([pathadd.com/en/](https://pathadd.com/en/) · [中文版](https://pathadd.com/zh/))

- **[Markdown to Word](https://pathadd.com/en/tools/markdown2word/)** & **[AI Direct Paste to Word](https://pathadd.com/tools/ai2word/)** — Turn Markdown or pasted AI answers into real `.docx` documents with native OMML equations and Mermaid diagrams locally in your browser.
- **[Table Cleaner & Converter](https://pathadd.com/en/tools/table-convert/)** — Paste Web/Word/Excel tables or import `.xlsx`/`.docx`/`.csv`/`.md`, expand merged cells, and export clean Markdown, CSV, or `.xlsx`.
- **[Evidence & Communication Timeline](https://pathadd.com/en/tools/evidence-timeline/)** — Organize chat/email screenshots with automatic EXIF stripping, optional local redaction, and Word/PDF export.
- **[Pre-Open File Inspector](https://pathadd.com/en/security/file-checkup/)** & **[File Metadata Scrubber](https://pathadd.com/en/security/metadata-scrubber/)** — Magic-byte spoofing check, PDF/ZIP/Office macro static scan, and lossless EXIF/GPS/PDF metadata removal.
- **[Redacted AI Context Packer](https://pathadd.com/en/tools/ai-context/)** — Pack local folders/files with token estimates while masking API keys and internal IPs before anything reaches an AI prompt.
- **[Geek Communication (E2EE & Time-Locked Messaging)](https://pathadd.com/en/security/geek-communication/sensitive-files/)** — End-to-end encrypted, TOTP-authorized, and drand time-locked file/text delivery with client-side key derivation.
- **Everyday Utilities** — Ad-free [JSON Formatter](https://pathadd.com/en/tools/json-format/), [CodeLit](https://pathadd.com/en/tools/codelit/), [Text Diff](https://pathadd.com/en/tools/text-diff/), [Log Redaction](https://pathadd.com/en/tools/log-redaction/), [Time & Timestamp](https://pathadd.com/en/tools/time-system/), [Character Encoding](https://pathadd.com/en/tools/character-encoding/), and [Browser Crypto & TOTP Tools](https://pathadd.com/en/security/key-system/authenticator/).

---

## Writing

- [Why Converting Markdown + LaTeX + Mermaid Into Real Word Docs Is Harder Than It Looks](https://dev.to/pathadd/why-converting-markdown-latex-mermaid-into-real-word-docs-is-harder-than-it-looks-5eip)
- [How a 24-Hour Apache Pulsar Outage Turned Into a Local-First Web Toolkit](https://dev.to/pathadd/how-a-24-hour-apache-pulsar-outage-turned-into-a-local-first-web-toolkit-2j82)
- [DEV Community (@pathadd)](https://dev.to/pathadd) · [X (@pathadd)](https://x.com/pathadd)
