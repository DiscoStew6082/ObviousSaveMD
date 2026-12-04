# Security policy

Opening Markdown files loads plain text without HTML rendering, a web view, or resource fetching. Clipboard paste is separate. It can use Apple's HTML or RTF importer to extract text, so the document-open claims do not cover clipboard imports.

## Supported versions

This project is pre-release. Security notes apply to the current `main` branch after publication unless a release process is added later.

## Supported security checks

When opening a document, the reader rejects:

- symlinks at the final path component
- non-regular files, including directories and named pipes
- files larger than the configured read limit (20 MiB by default)
- files containing NUL bytes or invalid UTF-8

Reading and decoding happen off the main actor. A newer open request supersedes older results. A successful read only replaces the current document if its text, file URL, and unsaved-changes flag still match the values captured before reading.

## Current limitations

- The app bundle is not sandboxed.
- Save checks for final-component symlinks and non-regular existing destinations before Foundation's atomic write. These preflight checks do not guarantee the destination stays unchanged between the check and the write.
- Very large but valid files under the read limit may still be expensive for AppKit text layout.
- There is not yet a formal private vulnerability disclosure channel for this personal project.

## Reporting

For non-sensitive concerns, open a GitHub issue after the repository is published. Do not post exploit details, private files, or secrets in a public issue. If a private disclosure channel is added later, use that channel for sensitive reports.
