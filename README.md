# CivicCast Releases

Binary release assets for [CivicCast](https://civiccast.org) — the
open-source, self-hostable civic broadcast platform.

This repository intentionally contains **no source code**. It hosts the
signed component packs the CivicCast native-Windows installer downloads
during installation (application runtime, database & messaging services).

**Integrity:** every pack carries an ed25519-signed manifest with per-file
SHA-256 hashes. The installer verifies the signature and every file hash
before anything is staged — the download transport is untrusted by design,
so these assets being publicly hosted adds no attack surface.

Source code: the CivicCast project repository. License: Apache-2.0.
