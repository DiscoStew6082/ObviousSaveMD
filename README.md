# ObviousSaveMD

[![CI](https://github.com/DiscoStew6082/ObviousSaveMD/actions/workflows/ci.yml/badge.svg)](https://github.com/DiscoStew6082/ObviousSaveMD/actions/workflows/ci.yml)

ObviousSaveMD is a native macOS editor for people who want to edit Markdown and plain text without a preview. It uses SwiftUI and AppKit. When you open a Markdown file, the editor displays it as text in an `NSTextView` without rendering HTML or fetching resources referenced by the document. The Swift test suite covers editor behavior, document state, and file validation.

![Mock illustration of the ObviousSaveMD editor window](docs/assets/obvioussavemd-window.svg)

## Features

- Open and edit Markdown or plain-text files.
- Save existing files or save untitled drafts with Save As.
- Show the current file name, path, save state, and macOS document-edited indicator.
- Wrap long lines with a vertical scrollbar.
- Preserve UTF-8 text, including non-ASCII Markdown.

## File safety

The file picker filters for Markdown and plain-text types, not a strict list of filename extensions. After selection, the reader validates the file off the main actor. It rejects symlinks at the final path component, non-regular files (including named pipes), files over 20 MiB by default, NUL bytes, and invalid UTF-8. A successful read only replaces the document if no newer open was requested and the text, file URL, and unsaved-changes flag still match the snapshot.

Saving checks the final path component for symlinks and checks that an existing destination is a regular file before Foundation's atomic write. The bundle is not sandboxed. It relies on macOS file permissions and user-selected paths, not security-scoped bookmarks. See the [security policy](SECURITY.md) for limitations and reporting.

## Use

Build the app bundle, then open the printed `.app` path in Finder. Use Open, Save, and Save As from the toolbar or the standard keyboard shortcuts:

- Open: Command-O
- Save: Command-S
- Save As: Shift-Command-S

The editor prompts before replacing a document or closing its window if there are unsaved changes.

## Requirements

- macOS 14 or newer
- Xcode or Swift toolchain compatible with Swift 6.3

## Build

Run the test suite:

```sh
swift test
```

Build a Finder-launchable app bundle:

```sh
Scripts/build-app.sh
```

The script prints the generated absolute app path. The exact path varies by checkout and configuration, for example:

```text
/path/to/ObviousSaveMD/.build/<triple>/debug/ObviousSaveMD.app
```

To build a release bundle:

```sh
CONFIGURATION=release Scripts/build-app.sh
```

GitHub Actions runs `swift test` on push and pull request events via `.github/workflows/ci.yml`.

## Status

This is an early local editor without autosave or notarized distribution packaging.

## License

ObviousSaveMD is released under the [MIT License](LICENSE).
