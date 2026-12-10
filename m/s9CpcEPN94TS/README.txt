DIAMOND DROP — STANDALONE MIRROR
==================================

File:      mirror-ui-test.bin
Size:      200.0 KB
Mirror of: s9CpcEPN94TS

How to use
----------
1. Unzip this folder somewhere that serves static files.
2. Open index.html (or the folder URL) — that is the download link.

It works with the original host switched off, because the file bytes
are inside the data/ folder next to index.html.

The blob is AES-GCM encrypted. The password typed on index.html is
derived into the key client-side; wrong passwords fail to decrypt.

Notes
-----
- Expiry dates and download caps are not enforced by a static mirror.
- The mirror is a snapshot. Delete the folder to revoke it.
- Upload this whole folder; keep index.html, manifest.json and data/
  together.
