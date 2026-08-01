# CivicCast Releases

Binary release assets for [CivicCast](https://scottconverse.github.io/civiccast/) — the
open-source, self-hostable civic broadcast platform.

This repository intentionally contains **no source code** (GitHub's
auto-generated "Source code" archives on releases contain only this
README). It hosts the signed component packs (`.ccpack` files — a
CivicCast component pack: a zip with a signed manifest) the CivicCast
native-Windows installer downloads during installation (application
runtime, database & messaging services).

**Integrity:** Each pack carries a manifest of per-file SHA-256 hashes
signed with an ed25519 key; the installer verifies the signature and every
file hash before staging anything. The current packs are signed with a
development key; a production signing key and published verification key
will accompany the first tagged beta.

The installer downloads additional signed component packs (~550 MB) from
this repository's releases during setup; an offline/air-gapped installation
path is not yet available in this beta.

Source code: the [CivicCast project repository](https://github.com/scottconverse/civiccast).

License: CivicCast source code is Apache-2.0 (documentation CC BY 4.0 — see
the source repository's LICENSE files). The installer and component packs
bundle third-party open-source components under their own licenses; the
installed product ships a per-file license BOM and LEGAL-NOTICES.
