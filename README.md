# install

Source of the MicroPythonOS web installer, served at
https://install.micropythonos.com from a VPS.

This repository is the **GitHub archive** of that site. Pushing here does not
deploy: the live server is updated by rsyncing a working copy with
`../upload_install.sh` from the parent folder (one level up, outside this repo), which also
rewrites `micropythonos.com` to `micropythonos.org` when given `--comtoorg`.

A release adds, for the `esp32`, `esp32s3` and `esp32p4` targets:

- `firmware_images/<target>/MicroPythonOS_<target>_<version>.bin`, taken from
  the GitHub release assets of the MicroPythonOS repository;
- `manifests/<target>/MicroPythonOS_<target>_<major.minor>.x.json`, the current
  image of that release line (older `<major.minor>.x` files stay frozen, so the
  "Show old releases" entries keep working);
- `index.html`: the three current entries, a block of entries for the previous
  release at the top of "Show old releases" (when the minor version changes),
  and the fallback `esp-web-install-button manifest=`.

Do not do that by hand: in the MicroPythonOS checkout run

```
python3 scripts/release_metadata.py <version>
```

which downloads the release assets and rewrites this repo and `../updates`.
Then commit and push here and run `../upload_install.sh`. The full procedure is
in the MicroPythonOS docs, `docs/other/release-checklist.md`.
