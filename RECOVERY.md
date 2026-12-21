# Recovered Prypiat work

This branch preserves every artifact available from the interrupted winter Prypiat/Chernobyl reconstruction session: 133 files totaling about 306 MB before Git LFS compression/deduplication.

## Important limitation

The original source tree, Blender files, generated runtime bundles, lighting bakes and validation scripts are **not** in this recovery. They were still local to the original session VM at `C:/Users/Administrator/repos/Chernobyl` when the organization ran out of quota. The session was suspended before it pushed the branch, and this recovery session cannot mount that VM. The GitHub remote still contained only the empty initial commit before this branch.

Consequently, this branch is a forensic artifact archive, not a runnable reconstruction. Resume or push the original session VM before deleting it if the full implementation is needed.

## What is included

- `artifacts-manifest.csv` — ordered inventory of all 133 recovered files, with attachment IDs, hashes, sizes and categories.
- `recovered-artifacts/` — lossless copy of every artifact, grouped by original attachment ID so duplicate filenames remain distinct.
- `CHECKPOINT.md` — latest checkpoint recovered from the session; note that its bake status was still pending.
- `overlay.html` — final interactive photographic/render comparison recovered from the session.
- `board.html` and `register.csv` — Wikimedia Commons reference board and 557-reference register.
- `measurements.json` — comparison measurements.

## Recovered final state

The original session's last verified state reported:

- one shared scene revision for the road, sign and window captures;
- about 316,513 placements, 2,061 assets, 66 linked Blender files and 56 textures;
- all 42 camera starts and 16 simulated round trips passing, covering 14.98 km;
- browser geometry bundles and surface files hash-matched in a separate checkout;
- final unified-scene comparison available in `overlay.html`;
- the wider 468-tile landscape lighting bake and final visual QA still unfinished.

## Recovery source

Recovered from artifacts attached to the original session: <https://app.devin.ai/sessions/a17ed819b7ea4befb1661f277558c7bf>
