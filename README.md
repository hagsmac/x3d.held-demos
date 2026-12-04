# Held demos

Copies of the pages from the 29 Nov attachments, kept out of x3d.demo until their data questions are settled. Published on GitHub Pages at https://hagsmac.github.io/x3d.held-demos/ (December 2026), with the data caveats below shown on the landing page. The local URLs and preview configs are for working on them.

| Demo | Local URL | Preview config |
|---|---|---|
| kaggle-lane | http://127.0.0.1:8901/ | `held-kaggle-lane` |
| bridge-atlas-260 | http://127.0.0.1:8902/ | `held-bridge-atlas-260` |
| radiotherapy-atlas | http://127.0.0.1:8903/ | `held-radiotherapy-atlas` |
| collider-atlas | http://127.0.0.1:8904/ | `held-collider-atlas` |
| connectome-atlas | http://127.0.0.1:8905/ | `held-connectome-atlas` |
| atmosphere-ocean-atlas | http://127.0.0.1:8906/ | `held-atmosphere-ocean-atlas` |

Serve one: `python3 -m http.server <port> --bind 127.0.0.1 --directory <folder>`, or start its preview config from x3d-blender-io's `.claude/launch.json`.

## Why each is held (from the integration agent's review, 29 Nov 2026)
- **kaggle-lane**: built from the real 724-row kaggle-solutions listing; that listing's licence is unchecked.
- **bridge-atlas-260**: an audit report, not a data demo; the page itself says "send hold until December". Home undecided (x3d.demo, x3d.loom or x3d.docs).
- **radiotherapy-atlas**: embeds an anonymised breast RT plan (CT, structures, dose) from dicompyler-core test data; no licence stated on the page.
- **collider-atlas**: the dimuon set is CMS Open Data via scikit-hep-testdata (BSD-3); the second sample is probably the HZZ tutorial file, possibly simulated, so "real CMS Open Data" may overclaim.
- **connectome-atlas**: the page grades its cortex licence "Suspected"; HCP data use terms apply to the matrix.
- **atmosphere-ocean-atlas**: NOAA ERSST v5 is public domain; ERA-Interim winds and the ROMS TXLA hindcast have no licence on the page.
