# Custom Live Labels: release files

This repository holds only the built files that the Custom Live Labels Print Helper downloads to update the
Custom Live Labels Chrome extension. It contains no source code and no user data.

- `extension/latest.json`: the newest version, its file name and its SHA-256 checksum.
- `extension/live-label-<version>.zip`: the extension's files for that version.

The Print Helper checks the checksum before it installs anything.
