# Prypiat · working checkpoint

From the repository root run `npm ci`, `npm run build`, then `npm run preview`. Open the server address and click to walk. Use H for locations and controls. Open `build/Prypiat/Prypiat.blend` in Blender 5.3 with the original directory tree intact.

The linked forest, sign, park, Palace, apartment, pool, river, streets and station exteriors share a projected map. A and B have estimated locations. C uses an inferred upper bay in Energetik, with one wheel shared by the park. Most buildings are closed shells. The archive covers 582 candidate images and 111 additional views, including comparisons and exclusions.

The 252,089-placement export passed 42 collision starts and 16 simulated return walks. All 65 linked libraries and 56 textures resolved in Blender. All 11 A/B mean color patches met their first review limits at 4×. The new route lighting is in progress. The next check is the sill, glass and snow drift under the updated interior bake. The square and station approach require a further planting and elevation pass. Repeat the camera, motion, path convergence, light-origin and portability checks after regeneration.

Use Python 3.13 with `python -m pip install -r requirements.txt`. Run `npm run assets` to regenerate from the authoring sources, then `python tools/bake.py --routes` to resume compatible tile bakes. Run `npm run validate`, `npm run walk` and `npm run build`. With Chrome on the debugging port, run `npm run capture -- A B C --scale 4 --out proof/edition`. For matched clear-air tests use `npm run capture -- A B C --clear --noflash --out proof/calibration`, then `python tools/render.py proof/calibration/A.json proof/calibration/B.json proof/calibration/C.json --samples 48 --passes`.
