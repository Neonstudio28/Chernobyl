# PRYPIAT / BLUE HOUR
## GPT-6.3 Astra · Production prompt for a walkable winter reconstruction in Blender and Three.js

You are responsible for shipping the working environment. Act as a location researcher, survey modeler, environment artist, vegetation artist, cinematographer, light transport engineer, technical artist and browser graphics programmer. Work in the actual project, use the tools available to you, open the images, make the assets, run the build, play it, render it, judge it, correct it and deliver the source. A proposal or a beautiful still alone leaves the assignment unfinished.

**The first thing I should see is the road in photograph 1.** I am standing in a shallow pair of tire ruts. The first few meters of snow still have texture. A dark trunk on the right cuts up through a web of much finer branches. The blue sky occupies a narrow irregular opening high above the vanishing point. Further down the road I can still distinguish successive rows of trees before their contrast dissolves. If I look down I can study how a tire pushed snow sideways. If I take six steps left I can turn around and see where I started. If I keep walking, the geography holds together all the way into Prypiat.

At a clearing the sky opens to the blue of photograph 2. A small old radiation warning triangle catches light. A handful of out-of-focus flakes pass very close to the lens. The black tangle behind the sign contains real gaps. Beyond the trees are the streets, apartments, public square, cultural center, amusement park, river landscape and distant industrial mass of the Chornobyl nuclear power plant. From a broken bank of windows I can find the same Ferris wheel that I can walk around outside.

**Lighting authority, in order. Photograph 1 defines the default hour and density. Photograph 2 defines the same blue hour under open sky, with snowfall and a local photographic light response. Photograph 3 defines architecture, framing, damage, snow ingress and the distant wheel ONLY. Relight every surface of photograph 3 under the world of 1 and 2. Reject its pale violet daylight, warm sky breaks, gray daylight snow and white horizon as color targets. This instruction overrides any other look-development reference, example, sky asset, model default, grade or automatic exposure.**

### 01 · The contract

Build a geographically coherent, human-scale, freely explorable reconstruction of Prypiat (Pripyat, Прип’ять), its surrounding Polissia woodland and the publicly visible exterior landscape of the Chornobyl (Chernobyl, Чорнобиль) nuclear power station in Ukraine. Use winter 2019–20 as the working period. The choice puts the New Safe Confinement in its established position and gives every date-sensitive decision a common reference. Reconstruct the quieter blue interval after sunset on a snowy, partly overcast winter day. It is still possible to orient oneself by the residual light of the sky. The ground reflects that light. Most windows are dark.

Use real meters, real spatial relationships, real texture measurements, real lighting calculations, real rendered geometry and local simulation. Treat “indistinguishable from photography” as a test to attempt under close examination at full size and in motion. Report the evidence and the remaining differences. Claim surveyed accuracy only for measured features. Keep inferred details legible in project records without covering the scene in labels.

Produce all of the following from a shared editable Blender world.

- A desktop browser experience in Three.js and TypeScript. Walk, look, crouch, inspect close detail, change direction, return along the route, enter modeled civilian spaces, open a simple photo mode, and resume movement without reloading.
- A complete, editable, linked Blender project including local scene files, source meshes, Geometry Nodes systems, textures, guides, camera solves, linked object libraries, LODs, collision proxies, simulation masks and reproducible exporters. Keep the original resolvable source for every visible physical asset.
- An interactive renderer with physically plausible shading and traced indirect lighting, plus a genuine progressive path-traced mode for stationary inspection at arbitrary camera positions on capable hardware. Include real ray queries in a working rendering path and verify them with diagnostic views.
- A separate, reproducible light-origin transport render for comparison. Use an actual light tracer or a bidirectional integrator with confirmed light-to-camera connections. Provide a matched Cycles reference and the corresponding browser render. Explain exactly what ran where.
- A photo reference register, geographical coverage map, working build, reference-matched captures, off-axis captures, continuous walking proof, quality report and reproducible run commands.

Avoid time compression tricks, force-directed map layouts, invented landmarks, teleport seams disguised by a fade, collapsed distances between city and plant, 2.5D projection theaters, locked views and scenery that ends outside a favorite crop. Every hero photograph is a camera inside a world. Each is a demanding inspection point within a much larger job.

### 02 · Read the supplied pixels first

Locate the images by content and shape even if the host renames them all image.png. Keep immutable originals. The optional ZIP provides A-road.png, B-sign.png and C-window.png. The companion commons-candidates.csv is a source index. Read it if present. If it is absent, use the search and archive instructions below. Never send the reference photos into the shipping framebuffer, use them as sky cards, project them over the foreground, draw a screen-space sign, or replace a render with a generative edit. The references belong in research and comparison tools only.

Use top-left pixel coordinates with x right and y down. The following landmarks are starting estimates from the supplied small images. Check them on the original pixels before optimizing. Use normalized coordinates for different render sizes. Maintain the original crop for comparison. Keep independent wider playable views.

#### A · The road · 236 × 314

- Look at the silhouette first. Portrait frame. The road enters from the lower border, compresses into a thin opening at roughly (110, 259), about 47% across and 82% down. The visible snowy road is a small bottom fraction of the image. Trees occupy the majority of the field. The convergence of the tracks is a local road cue. A bend, slope or occlusion can move it away from the optical horizon.
- Trace the lateral boundaries of both ruts as individual curves, including where they lose definition. At the lower edge the two disturbed bands are roughly around x 85–105 and 135–158. Preserve the soft pale ridge between them. Refit these estimates against a silhouette mask. The track pair recedes slightly off center. Distribute wheel load across a plausible axle width. Give each side its own shear, slush remnants and partly refilled tread.
- Look up. The central opening is tallest and most saturated near the top. There is large irregular negative space above a quieter, narrower opening. Heavy overhead limbs enter from the upper left. A slender left trunk converges toward the road near x 75. Several taller dark trunks lean inward on the right. A dense edge branch can occlude a more distant tree without the two joining. Preserve asymmetry and age variation.
- Resolve individual tiers. Foreground bark and silhouettes, medium branches, repeated ranks of trunks, spidery twigs with caught snow, a soft blue air layer, then the last quiet intersection of snow and woodland. Dark foreground shrubs emerge through broad white banks. Keep a few visible hollows under limbs.
- The experience should feel almost silent here. Keep the view free of decorative light shafts, a bright disk, a purple horizon, amber edge light, yellow lamp pools, lens flares, dramatic mountains, invented high-visibility signs, thick game fog and a wall of conifers.
- First composition test. Reduce the render to 236 × 314. Squint at it. Can you find the correct corridor, the same ceiling of branches, the same height of the road, the soft quiet track pair and the same weight on either side? If the scene resembles a boulevard, a tunnel made from cloned trees, a blue daytime park or a snowy alpine trail, correct the underlying world.

#### B · The warning sign · 678 × 452

- Landscape frame. Approximate triangle apex (301, 144), base corners (256, 199) and (331, 208). Pole meets the plate near (295, 204) and enters the snow near (282, 338). These imply a small sign occupying about 11% of the width. Its visual weight comes from local contrast against blue. Leave it left of the image center. Preserve the tilt and the long thin slightly uneven support.
- Match the shape of the clearing behind it. Dense ragged shrub masses occupy the lower left and much of the right. A quieter opening continues behind the pole. There is a fine vertical tree rising into clear sky near x 436. Several tall soft crowns interrupt the horizon. The foreground should contain chaotic, bent, half-buried weeds, fallen stems and narrow dark compression lines. Keep broad patches of undisturbed snow between them.
- Build the triangle as a manufactured sheet with measurable thickness, rounded bent corners, rolled or sheared edge as observed, face stock, faded warm field, worn red border, correctly proportioned trefoil, mounting holes, bolts, back plate, oxide, edge paint loss and a narrow top accumulation. Inspect period photos to decide which marks are paint, abrasion, snow or rust. Separate the rear from the front. Inspect it from behind, below and close up.
- Treat the local brightness as a flash-like hypothesis. Evaluate an on-camera source and reflective sign material against the no-flash case. A few closest defocused flakes are much brighter than the dark foliage. The entire field of snow stays blue. Restrict the flash to the photographic preset if it improves the match. The warning plate remains a passive physical object. It should lose the return at oblique incidence and when the light is switched off.
- Preserve sparse distinct flakes near (365, 72), (230, 142), (373, 224), (592, 211) and (627, 272) as approximate depth and size examples. Match their count, blur range, irregular edges, fall direction and brightness distribution statistically. Keep randomness in motion and one repeatable seed for evaluation. Avoid white circular confetti on a flat transparent plane.
- Second composition test. Crop out the sign. The clearing still needs to read as a convincing snow-covered woodland boundary in blue hour. Restore the sign. If it dominates like a studio product, check its angular size, visibility of the pole, exposure and flash falloff.

#### C · The room and wheel · 335 × 597

- Portrait from just within an abandoned room, oblique to a long bank of tall windows. A dark ceiling plane and deep transverse beams close the upper left. Upper panes appear in a long band above a strong header. A substantial pier around x 80–102 divides window groups. Narrow mullions around x 149 and 218 bracket the important opening. The sill descends toward the right, roughly from y 320 into y 365. Trace the true edge network.
- The wheel is a comparatively tiny object beyond the glass. Start its center close to (178, 288), about 53% across and 48% down. Try a projected diameter of roughly 34–43 pixels and refine it after measuring the rim. Determine the wheel plane, actual stand-off distance, eye height and lens together. Keep the thin branches between it and the room. The aperture should reveal a little more of it as I shift sideways.
- A long low radiator and an uneven ledge sit below the glazing. Build segments, voids, fins, end fittings, brackets, wall offset, pipe connections, missing pieces, dust deposition and traces of old paint. Look for clues to the floor build-up, board grain, panel edges and fractured glazing before assigning materials.
- The snow field inside is interrupted. Windblown material has drifted through specific openings. Fractured pieces, long separated strips and boards lie partly over and partly under it. Model real silhouettes, splinters, shadows, layered debris, exposed dark floor and fractured edges. Some snow has settled on raised elements, while dry black recesses persist underneath.
- Find the likely building from documented sightlines, window rhythm, ceiling structure, floor height and period photos. Test the Palace of Culture as a candidate. A wheel through a window alone cannot identify a room. Record an unconfirmed match as inferred. Preserve the surveyed wheel placement even if the best-supported camera has a residual error.
- **Replace the lighting of C completely.** Through every pane use the cobalt and clear cold blue of A and B. Exterior snow carries rich blue skylight. The room is substantially darker with subtle local blue bounce and near-black neutral undersides. Readable rust and old paint survive in subdued hues. Any surviving glass reflects the same dark room. The wheel has only a trace of muted ochre. There must be no gray-lilac daylight leaking back into the final frame.
- Third composition test. Compare edges, depth, openings and proportions to C. Compare light and color exclusively to A and B. When the camera steps out of the room or turns around, retain the same time, weather and world transform.

### 03 · Measured color and exposure control

Treat these values as display-referred sRGB observations of the actual supplied PNGs, including whatever processing the original photographer applied. The small rectangles use [x0,y0,x1,y1) and the per-channel median. Recompute them from the originals if color management transforms the input. Use the observations after rendering and tone mapping. Never use these hex values as the diffuse reflectance of snow, bark, metal or concrete.

| Photo | Sample | Pixel rectangle | Median sRGB |
|---|---|---|---|
| A | upper opening | 122,3,151,32 | #2F50B2 |
| A | left wooded mass | 66,207,94,242 | #152B66 |
| A | distant corridor | 105,222,130,249 | #1E3984 |
| A | left snowbank | 42,277,81,310 | #254196 |
| A | lower left rut | 88,305,95,314 | #163276 |
| A | snow between ruts | 118,290,129,310 | #25439D |
| B | clear upper sky | 310,28,350,78 | #2880C4 |
| B | dense right vegetation | 517,201,570,260 | #091A31 |
| B | snow and stems | 393,327,425,352 | #2A5C92 |
| B | open foreground snow | 173,327,244,355 | #276CAB |
| B | inner plate, mixed paint | 285,180,308,195 | #B89C6C |

Global per-channel 5th / 50th / 95th percentiles, 8-bit, are A (4,22,62) / (22,45,105) / (47,78,166) and B (0,12,29) / (31,77,128) / (52,127,194). These are independent channel statistics. Many of B's brightest details occupy far below 5% of the frame. Do not cap highlights at the 95th percentile. Do not target C's RGB distribution.

Reproduce a tight blue family with a real separation between deeper ultramarine under canopy and clearer azure at the clearing. Keep texture inside the low end. Very dark objects can have little red without every shadow being quantized to solid blue. An object beside the lens should still have material identity. A weak warm accent belongs to aged paint illuminated by a specific source.

Build a scene-linear lighting and camera solve. Compare neutral tests, then physical sky color, then exposure, then camera white balance and the final output transform. Take matched crops in display sRGB. Convert the matched samples with a common D65 transform to Lab for a perceptual comparison. Print median ΔE00 and signed luminance differences, then look at the images. As a first-pass review flag, investigate broad sky and snow patches over ΔE00 6 and darker patches over 9. Re-mask a region if a measured twig, sign edge or flake covers the sample. Keep both original and revised masks with a reason. A numerical pass on a blurred, tinted or geometrically wrong picture fails artistic review.

Lock one world clock, a common sky orientation and a common weather state. Local canopy, open solid angle, air path length, interior occlusion and a real camera response should explain the difference. A and B may have separate documented optical settings for their photos. Free walking must make the transition continuously. Never grade individual street tiles or interpolate between invisible zones of different global time. For every later urban and plant reference, disregard its time-of-day palette unless it agrees with A and B.

### 04 · Build and interrogate the photographic archive

Read the supplied candidate register before expanding it. Its 582 records are distinct Wikimedia Commons file pages selected by category and file metadata. They are leads. They include other seasons, earlier construction states, possible duplicate viewpoints and potentially irrelevant frames. A category label does not verify the subject. Review the actual images and identify what each one can support.

Start with C0001–C0027 for snow, C0028–C0063 for signs, C0064–C0113 for vegetation and C0114–C0166 for roads. Compare C0167–C0211 for the cultural center with C0212–C0288 for the wheel and park. Use C0289–C0337 for the square and skyline, C0338–C0431 for apartments and interiors, C0432–C0475 for the pool and C0476–C0489 for lettering. Use C0490–C0540 for plant panoramas and confinement exterior, and C0541–C0582 for river context. Check the date of each file against the winter baseline.

Build a working board of at least **350 distinct, visually reviewed, real photographic references**. Expand beyond the register to cover gaps. Aim for the following unique primary assignments, with secondary tags for overlaps.

| Primary use | Minimum | What the images must resolve |
|---|---:|---|
| Woodland, snow-laden branches, canopy and roads | 60 | silhouettes, ruts, branch density, bare hardwoods, local forest succession |
| Snow mechanics, frost, weeds, frozen edges | 35 | deposition, plowed lips, cracks, track age, wet to dry transitions |
| Warning signs, posts, poles and street details | 25 | dimensions, support sections, paint failure, wires and fasteners |
| Urban exteriors and street network | 55 | façades, entrances, joints, corners, rooflines, courtyard scale |
| Palace, window room, halls, interiors and debris | 45 | bay count, sightlines, floor type, glazing, drift paths |
| Ferris wheel and the other park structures | 35 | support geometry, seats, spokes, hubs, surface history and surrounding trees |
| Plant exterior and industrial skyline | 35 | dated broad elevations, landmark proportions, atmospheric separation |
| City panoramas, river, road connections and terrain | 30 | orientation, stand-off distances, grade, water and horizon |
| Material close-ups and winter twilight optics | 30 | roughness, scale, sky gradients, flash snow, defocus and exposure |

Count one photograph once. Set aside roughly one fifth of each group for comparison after modeling. A burst, its crop, a color edit and a repost are one observation. Deduplicate by original identity, hashes, perceptual similarity and visual inspection. Seek different photographers, years, focal lengths, heights and directions. Verify captions with visible signs, facade rhythm, neighboring buildings, maps and overlapping landmarks. Distinguish date of capture from date of upload. A 2015 forest image may be excellent for snow shape and unusable for the 2019 plant skyline.

Make contact sheets with legible IDs and source links. Open the originals for close decisions. Track ID, author, file page, capture date or uncertainty, location confidence, season, subject, viewing direction if known, rights, whether reference-only or approved for redistribution, dimensions, key observation, contradictory observations, intended asset, and final use. Assign high, medium or low confidence to each geometric claim. Record rejections. Keep original assumptions visible where evidence is sparse.

Search Google Images, Google Arts & Culture, Ukrainian-language archives, Wikimedia Commons, personal photographic essays, historical city plans, museum collections, published travel photographs, institutional galleries and contemporary exterior panoramas. Use map imagery as permitted for orientation and cross-checks. Use licensed data for production geometry and distributable surfaces. Track attribution for derivative work. Only use photogrammetry when the source photographs have appropriate rights and enough actual overlap. A random collection of unrelated focal lengths and seasons will often fit better as individually solved cameras.

Search queries to run and refine around missing facts include the following.

- Прип’ять взимку сніг центральна площа Палац культури Енергетик
- Прип'ять колесо огляду вид з вікна Палацу культури взимку
- Припять зимой колесо обозрения из окна ДК Энергетик снег в зале
- Прип'ять мікрорайони фасади будинків під'їзди взимку
- Чорнобильська зона відчуження зимовий ліс синя година дорога колії сніг
- Полісся сосна звичайна береза вільха засніжений підлісок сутінки
- знак радіаційної небезпеки сніг Чорнобильська зона зима
- ЧАЕС новий безпечний конфайнмент панорама зима 2019 2020
- Pripyat winter snowstorm rooftops Lazareva Polissya Energetik wheel through broken windows
- Chernobyl winter forest track twilight snow flash radiation warning sign photographer
- Pripyat apartment panel series elevation window reveals terrazzo stairwell radiator
- Polissya Scots pine birch mixed forest December blue hour hoarfrost photographs

For a hero structure, seek a wide contextual view, front, return, oblique, opposite side, near detail and a view from it. For the room, find the reverse angle. For a post or sign, find a back view and an object of comparable size. For all three user photos keep the exact camera location unknown until triangulated. Do not infer their authors, GPS positions or dates from mood. If exact identification fails, document a best-supported reconstruction in a plausible part of the map. Keep working on the verified parts.

### 05 · Reconstruct the geography before decorating it

Establish a master geospatial project. Use a documented projected coordinate system appropriate for this site, for example WGS 84 / UTM zone 36N (EPSG:32636) after checking the dataset. Preserve the source vertical datum, local origin, projection and north convention. Account for grid convergence when using solar azimuth or comparing true-north bearings. Carry source coordinates in double precision. Author Blender tiles in meters with +X east, +Y north, +Z up. After standard glTF conversion the intended Three.js world is +X east, +Y up, −Z north. Prove this with an asymmetric labeled axis fixture, a measured one-meter object and a known azimuth. Keep one conversion and its inverse.

Use licensed street and footprint data, historical reference maps, terrain, water boundaries, panoramas and georeferenced features. Compare OpenStreetMap records against era evidence. Coarse DEM or DSM data establishes broad terrain. Resolve canopy, roof and bridge artifacts before fitting roads. Grade street edges, curbs, drainage, berms and steps from local evidence. Preserve gentle relief. Survey a few long sightlines, test the wheel from the room and square, and check the industrial silhouette from a city overlook before freezing the terrain.

Build a coverage map for all city microdistricts and the landscape between city, river and station. Preserve the actual existence and separation of places. Chornobyl town is distinct from Prypiat. The primary settlement in this commission is Prypiat. Do not splice its central square into Chornobyl town. Keep the station in its own landscape with real intervening distance. Avoid fictionalizing power lines, roads, tower silhouettes and horizons to fill a composition.

Use a single road and terrain source. Trace centerlines, widths, changing shoulders and elevation samples. Derive road mesh, sidewalks, verge, ditch and crossfall together in Blender. Generate clearance volumes beneath the surface for inspection, project snow depth to the same surface coordinates and derive collision from its traversable envelope. Test for cracks, ground punching through asphalt, tilted intersections, ramps to nothing and steps higher than the controller can take. Preserve actual erosion and depressions.

Lay out continuous travel, including the forest corridor and clearing, a documented city approach, apartment courtyards, civic square, Palace of Culture and Hotel Polissya context, park with wheel and rides, at least one enterable residential stair and apartment, a public interior looking back at the park, pool or school context, wooded outskirts, river landscape and public exterior views of the station. Walk and reverse each connection physically. A landmark bookmark is useful for long real distances. It supplements the continuous route. Distant buildings that become reachable must gain convincing returns, entrances, recesses, window depths and grounded edges as the user approaches.

Classify coverage explicitly. All mapped areas need coherent terrain, silhouette, streets, vegetation and exterior masses. Reachable streets need pedestrian-scale facades on both sides. The primary interiors need full depth, overhead, rear, side and floor detail. Give closed buildings convincing opaque or occluded interiors and plausible closure. Record which rooms are enterable, which are reconstructed shells and where evidence ends. Preserve the original full-world scope through successive releases.

### 06 · The Blender production standard

Every persistent visible physical object starts or is finished as an inspectable Blender asset. This includes the terrain, asphalt, wheel tracks, individual banks and snow caps, buildings, roof returns, windows, panes, radiators, weeds, twigs, conifers, utility poles, wire hardware, fences, sign, wheel, light fixtures, curbstones, manholes, frost formations, debris and collision proxies. Build reusable source forms for flakes, branch clusters, ground litter and wind responses. Use Blender Python and Geometry Nodes for controlled production at scale. Use hand-placed and hand-shaped geometry where a silhouette, construction detail or photographic correspondence depends on it.

The runtime loads, instances, streams, lights, deforms and simulates these assets. Let shaders handle subpixel relief, material response, weather, sky and volumetrics. Let runtime simulation deform the authored snow, move flakes and bend supported branches. Keep the authored forms, distributions, masks and physical parameters in the project. Reserve engine primitives for temporary diagnostics, collision and invisible control shapes. Inspect final beauty views with all diagnostic content disabled.

Create a linked library structure grouped by locality and asset family. For each exportable asset keep a stable ID, human-readable label, version, source references, surveyed or estimated dimensions, pivot, contact anchors, material slots, UV sets, variant seed, bounding box, collision ID, LOD chain and dependency list. Give each authored place an assembly file referencing its constituent assets. Compose large districts from tile-local files instead of one fragile multi-gigabyte scene.

Establish three authoring scales. For centimeter inspection, build the real profile of a chipped window frame, bark ridge, glass shard, sign fastener and snow edge. For pedestrian distance, protect silhouette, material transitions, openings, joint depth, contact and parallax. For the skyline, preserve actual roof contour, chimney spacing, tree line gaps and low-contrast depth. Derive the latter two from the detailed original. A physically small screw seen as one pixel may transfer to a normal map. A gap visible through a fence or a hole through a roof must survive.

Inspect all hero assets in the Blender viewport and from their target cameras in Cycles. Review under neutral overcast light, a grazing test light, the target dusk sky, flat clay shading, a normal check and a UV checker. Show front, reverse, edge, overhead, underside and eye-level views. Eliminate coincident faces, shading seams, magenta missing textures, inverted faces, detached pieces, implausibly sharp edges, accidental nonuniform scales and z-fighting. Preserve intentional open sheets and broken edges. Verify units before applying bevels. Keep procedural sources editable and export evaluated copies.

Start a real dimensional style sheet. Use millimeters for flashing and plate stock, centimeters for frames, joints and caps, meters for bays and route lengths. Seed provisional details with plausible ranges only where evidence is missing. A painted sheet edge might soften over a fraction of a millimeter, a wood edge over a few millimeters, a cast slab over centimeters. Use reference measurements and screen size to decide. A universal bevel modifier across every object produces a toy.

### 07 · Build a forest that survives walking into it

Study local plant communities and how the abandoned town has been recolonized. Verify Scots pine, birch, alder, aspen, willow and other forms against local evidence and drainage. Use low wet areas, sandy rises, disturbed pavement, open strips and courtyards as different growing environments. Keep the bare interlacing deciduous canopy of A dominant in its frame. Include dense genuine pine stands where documented. Change species ratios along boundaries over plausible distances.

Make complete Blender botanical models. Work from a trunk to a crown in stages.

1. Shape the root flare and lower collar. Include directional surface roots entering the ground, a slight lean, irregular cross-section, compression ridges, bark changes at the snow line and snow shadows on the lee side. Vary root exposure with slope, age and soil.
2. Shape the leader as a tapered, irregular spline with changing growth direction. Account for light-seeking bends, wind exposure and competition. Include a family with a broken leader and secondary succession. For a pine, study whorl history, bare lower trunk, broken dead stubs, shifting upper bark color and the actual crown habit.
3. Build primary load-bearing limbs with plausible thickness at the union, forks, collars, weight and recovery toward light. Add secondary growth with correlated directions. Allow persistent dead branches under living ones. Preserve asymmetrical missing sectors from nearby competitors. Remove exact rotational repetition.
4. Resolve terminal twigs through enough branching orders to create overlapping networks at the intended distance. Check silhouette against open sky at native resolution. Match the percentage of sky broken up by branches in several local patches. Twigs thin to the tip. A branch with identical thickness from trunk to terminal bud fails.
5. For conifers, build branchlets and fascicles, drooping fans and empty pockets. Model needles on the nearest examples. Transition into geometry clusters, then coverage-preserving cards or equivalent filtered representations at distance. Put snow where needles and woody forks can support it. Leave dark undersides and exposed tips.
6. For birch, use actual bark observations. Use pale grey areas with peeling horizontal lenticels, scars, darker broken basal plates and fine dark crowns. Keep the natural variation of stems. Avoid a regular black-and-white stripe decal. For alder and shrubs build multiple stems, low fork networks and uneven fine remnants.
7. Place frost on exposed thin twigs and the tops of suitable branch segments. Add thicker deposits near forks, small gaps where snow slipped, individual broken clumps and hanging edges. Generate support by local upward area, neighboring twig density and exposure to wind. Avoid continuous white tubing around every branch.
8. Bind wind weights by branch hierarchy and stiffness. Under winter loading, most visible motion is in the finer outer tips. Loaded boughs respond slowly and return with damping. Give several plants the same gust with a travel delay. Lock the base. Preserve snow attachments through deformation.

Author enough distinct mature, young, damaged and suppressed forms to avoid recognizable twins. Begin with at least 12 genuinely different mature hardwood silhouettes, 8 pines, 8 suppressed or dead examples and 20 sapling, shrub and weed clumps. Raise the count wherever the repeat is visible. Make the nearest landmark trees unique. Mirror or spin alone cannot create a new age structure. Record tree ID, species or family, size class, rotation, exposure, slope, snow load and seed. Keep them stable across cell boundaries and return trips.

Place the trees using persistent ecological masks for soil moisture, disturbance, stand age, shade, drainage, distance from pavement, windthrow, former plantings and succession. Apply spacing from trunk radius and crown competition. Model the difference between a planned avenue, understory invading an old courtyard and a mature forest edge. Pavement seedlings emerge from places with plausible substrate. A fallen trunk displaces snow, sometimes rests on another branch, leaves a shaded underside and disrupts younger stems. Remove floating roots and trunks crossing through horizontal barriers without cause.

Fill the lowest meter selectively. Dry grasses crushed under snow, arching seed stems, bent nettles, reeds near water, dark brambles, broken twigs, bark fragments, occasional seed heads, snow-covered logs and root wells. Vary the scale and density with available light. Place tangles at the boundary of clearing B while protecting empty snow shapes. A noisy uniform scatter field reads as digital. Look at the road from knee level to see whether individual stems enter and leave the snow properly.

At each LOD transition compare branch mass, gaps, apparent trunk thickness and color. Generate distance representations from the Blender trees. Preserve alpha coverage under minification. Check temporal shimmer and reflections. Keep cards outside the zone where side views reveal their edges. For the traced snapshot use tested cutout materials or actual geometric clusters. Avoid a forest of opaque quads in ray-traced shadows.

### 08 · Snow is a layered physical surface

Choose a coherent recent weather history. Start with an older settled base, limited traffic on the forest road, wind redistribution, a more recent light snowfall softening the tracks, and active sparse flakes in the open. Specify temperature, humidity assumptions and wind vector for the current session. Treat them as look-development parameters until verified. The same wind direction controls drift tails, streaks, deposition through windows and suspended particles.

Create a terrain support mesh and persistent signed snow-depth and compaction fields in Blender. A useful initial study uses several centimeters over exposed pavement, deeper accumulations over undisturbed ground and localized drifts of a few tens of centimeters. Validate against the photographs using curbs, tires, stems and sill height. Preserve the change in scale between a soft rolling bank, the centimeter contour cut by a tire, broken crust and granular microstructure. Use geometry for silhouette and meaningful parallax, displacement for intermediate relief and filtered normals for grains.

Compute deposition from upward orientation, visibility to snowfall along a cone of wind directions, sheltered cavities, obstacles, nearby roof or canopy interceptions, surface temperature assumptions and local transport. Relax unstable slopes and redistribute loose material downslope. Wind can scour a crest, bury a curb, create a tail behind a post and leave a darker crescent at a tree trunk. Add cornices only where an overhang can support them. Keep snow off the underside of a sill, the center of an intact room and shadowed recesses with no entry mechanism. Test both vertical and oblique snowfall.

**Tire cuts.** Build a continuous spline per vehicle trajectory and a coherent pair of wheel paths. Start with a plausible passenger or utility vehicle track width and tire contact patch, then solve against A. Compress the base under load, push part of the mass to side berms, vary slip around bends and blend older crossings. Flatten the core, smooth treads that have collected fresh snow and expose compacted blue ice or old grit only where plausible. Let the two paths meander together. Preserve slight differences from steering, rut depth and refill. Check low-angle highlights and the track profile in cross-section.

**Footprints.** Create left and right sole relief in Blender. At foot contact, stamp a depth and pressure pattern aligned to travel and slope. Drive step spacing by actual distance, gait and speed. Compress loose snow more than hard-packed snow. Displace a little material outward, darken compacted regions through optical changes, reduce the newly stamped depth where a footprint already exists and gradually refill with snowfall. Persist local edits by world coordinate across tile unloads and a return walk. Avoid a sequence of identical dark decals. Hard indoor floors produce sound without printing a snow track.

**Snow optics.** Use measured snow albedo as a material starting point. Keep clean snow a high-reflectance, nearly neutral dielectric in a neutral light test. Account for multiple scattering between grains, reduced reflectance under contamination, softer transmitted light at edges and greater absorption along deeper paths. In Cycles compare a physically informed snow shader against a close photograph under the same sky. Bake or fit a cheaper browser approximation compatible with the path tracer. Keep snow diffuse response energy bounded. Modulate specular lobe and roughness with crust, melt, grain size and compression. Use tiny filtered highlights on correctly oriented facets. No static glitter texture.

**Ice, wetness and slush.** Distinguish powder, compressed grain, refrozen rut bottoms, granular ice, a clear film, dark wet concrete and grit. Trace reflections on wet patches and puddles with a stable roughness response. Water follows local elevation. Include a meniscus and contact edge where visible. Frosted glass and frozen puddles need internal imperfections and changes in clarity. Retain a matte, heavily snowed landscape overall.

**Falling snow.** Author a small library of irregular flakes and clustered particles. Use size-dependent terminal speeds, drag, lateral wind, turbulence and subtle tumbling. As initial priors, try fine particles around 0.2–0.6 m/s and larger flakes around 0.6–1.5 m/s. Adjust to evidence and shutter. Give them a volume extending through depth, with more resolved near particles, sparse medium flakes and far extinction. Source them in world space around streamed areas with continuous density. Retire or deposit where they meet roofs, branches, terrain and sills. Test the room for leakage. Prevent particles from sticking to camera motion and from spawning as a bright wall when the player turns.

### 09 · Architecture, aging and lived scale

Model real Soviet-era Prypiat from its own facades. Use a per-building elevation drawing. Derive storey count, structural bays, stair core, entry offset, corner and end conditions, parapet, balcony rhythm, plinth depth, basements, walkway connections, rooftop equipment and signage from identified references. Solve proportions with perspective correction and at least two dimensional checks where possible. Do not assume every housing block belongs to the same panel series.

Author structural mass, load-bearing walls, cladding joints, slabs, recessed returns, corner changes, window cutouts, steps, railings, flat-roof drainage and roof silhouette as separate systems. Make wall thickness apparent at every opening. Use caps, sill slopes, drip edges, back faces, gaskets and continuous shadows. Real panel seams have both direction and intersections. A wall should remember where the floor is. Inspect corners from below. Recess a window into the actual wall and place a short room, full room or proper occluding depth behind it.

For hero windows model outer frame, rebate, separate sash, mullion, transom, putty, gaskets, hardware, hinge plates, locks, corner joints, seat of glass, sill and underside. Give each pane a condition based on the photo. Use intact, fogged, missing, shattered with remaining edge shards, cracked in place or partly obscured. A missing pane transmits direct air, sound and snow. A dirty intact pane reflects the sky at grazing incidence and excludes snowfall. Model finite thickness for close broken edges. Handle transmission, absorption and normal orientation correctly. Use a single-surface approximation only at a distance and document it.

Plan decay as a causal sequence. Water enters under a flashing, tracks down a seam, leaves mineral deposits, loosens paint, opens an edge to frost and exposes substrate. Rebar rust expands under damaged concrete. Dampness changes at the plinth. Rain shadows appear below balconies. Dirt catches where a hand would touch. Exposed south and sheltered north faces weather at different rates when evidence supports it. Some portions of a wall will remain surprisingly clean. Keep clean surfaces to establish scale.

Hand-author the Palace of Culture, square and the main hotel context. Reconstruct the proportion of solid to void and the depth of porch, stairs, fascia, parapet and structural columns. Confirm period lettering and alphabet from photos. Model missing letters only when the period supports them. Use real glyphs, letter spacing, profile thickness, standoff supports, fastening shadows and snow held on horizontal elements. Do not invent legible filler Cyrillic. Keep inscriptions in their evidenced language. Treat mosaics and artwork as specific authored works with their own sources and permissions.

Build at least one residential entrance, stairwell and apartment, plus the full connected interior leading to C. End each corridor in a physically credible way. Include vestibule thresholds, door linings, faded enamel and plaster transitions, railings, handrail fixings, tread nosings, electrical boxes, tile module changes, flooring at walls, radiator piping and the slight debris field at a doorway. Place larger collapse fragments first and smaller fragments near their source. The missing ceiling element should account for corresponding debris where appropriate. Give ripped surfaces a real cross-section.

**The window room is the hardest lighting test.** From outside, find the exact bay you used. From inside, step from the far wall to the sill. Track increasing sky visibility, the blue indirect patch on the floor, the narrow dark contact behind the radiator, and the cold upper reflection on a remaining shard. Look at the wheel through the next opening. Turn 180 degrees and inspect the wall receiving the window light. The room must still read as abandoned and deep without cheap ambient fill or a hidden plane covering the ceiling.

**The amusement park.** Reconstruct the wheel, its supports, base, visible drive housing, axle, hub plates, concentric rims, tension or truss members, hangers, cabins, safety bars, pivots and ground-level hardware. Count cabins and repeating sections from a clear dated view. Cross-check with an oblique and a ground-level view. Establish the wheel plane against nearby buildings. Preserve real support angles and leg spread. Model the way passenger baskets hang under gravity. Fit detail to the actual wheel rather than a contemporary carnival kit.

Keep faded yellow paint visible under blue light without illuminating it artificially. Rust appears at exposed edges, welds, fasteners and drainage points. Snow lands on seat surfaces, upper bars, rims and footing ledges with interruptions. The wheel remains still. Add other evidenced park equipment, bumper car shelter, low rails, scattered leaves and young trees in their actual positions. Recheck that the same wheel projects at the expected size from C. If the wheel feels too small outdoors, test the eye height and field of view before editing the asset.

### 10 · The station and the landscape around it

Treat the plant as serious industrial architecture within an atmospheric landscape. Work from public, dated exterior documentation and dimensional references. Reconstruct the visible building masses, long turbine hall rhythm, scale changes between blocks, roof contours, publicly photographed stacks, New Safe Confinement arch, industrial materials, visible skyline structures, water and intervening vegetation. Keep the work focused on external appearance and public viewpoints. Exclude speculative internal operations and invented plant-room layouts.

Check the official published dimensions of the arch against its footprint. Roughly 257 m span, 108 m height and 162 m length are starting checks for the New Safe Confinement. Confirm what each dimension measures before fitting the profile. Do not exchange length and span. Use measured end contours, base transitions and a validated cross-section to build the curved shell. Fit panel rib pitch from a known span. Use real geometry close enough to cast silhouette and shadow, then bake rib response for distant views. Verify the end and side profiles independently.

Give large surfaces real variation at construction scale. Sheet runs follow the curvature. Joints align across panels. Breaks at ends, subtle changes in finish, grime below seams, skylight broadening on dull metal and interrupted snow at edges make the shape legible. Keep the specular response broad and directional where supported. An arch that reads as white plastic, polished aluminum foil or a glowing stadium needs another pass.

Resolve conflicting epochs. Avoid duplicating the historic and replacement ventilation silhouettes, exposing an earlier shelter configuration through an opaque arch, pasting in a construction crane from the wrong year or adding cooling plumes because the scene contains a power station. Place unfinished cooling structures only at their documented positions and only in views where they belong. Cross-check skyline separations from several bearings. Retain wooded occlusion. At distance, the station can almost disappear into blue air. Resist enlarging it or putting it behind every street.

In the intervening landscape, terrain, tree masses, road edges, water level and industrial forms must create the scale. Reconstruct the river and water bodies from dated records. Distinguish open dark water, snow on shore ice and thin broken margins when supported. Direction and wind affect small ripples. The reflected sky changes with roughness and angle. Study a foreground reed against reflected cold sky. Preserve the visual hierarchy of low banks, flat water and broad sky.

### 11 · Poles, wires, street furniture and tiny construction details

Make a Blender pole library grounded in photographs of this area. Reproduce concrete or timber cross-section, taper, cast grooves, holes, splice plates, metal straps, ceramic or glass insulators, brackets, crossarms, caps, old wire remnants, broken fittings and the dirt transition at ground level. For visible wires use actual attachment points with sag approximated by a catenary from span and slack. Vary tension reasonably. Keep wires connected under LOD changes. Use filtered line coverage at distance to avoid crawling black pixels.

For fences, model posts, footings, top sections, chain or bent wire, openings, gates, hinges and failed spans. A thick snow band should rest on a rail only if the profile can support it. Give curbs a cross-section and intermittent broken tops. Reconstruct inspection covers, drain openings, settlement cracks, chipped risers, lamp housings, small rails, battered benches and fasteners where photographs place them. Keep most lamps unlit. Build the back, underside and attachment of every object a camera can approach.

Before adding any small prop, answer three questions. Where did it come from? What supports it? What trace should it leave in the surrounding snow, grime or light? Omit arbitrary dramatic props, staged gas masks, dolls, piles of pristine period newspapers, radioactive green spills and symbolic horror set dressing. Let the absence of people and the real forms of the place carry the experience.

### 12 · Measured surfaces and material transport

Acquire real, rights-cleared photographic texture sets or scans. Prioritize location-specific material evidence, then measured analogues from Poly Haven, ambientCG and comparable libraries. Bring scans into Blender, correct dimensions, clean, retopologize, project high to low, inspect and integrate. Keep every visible asset traceable to an editable source. Use procedural masks to relate real material samples to real geometry. A uniform generated noise field cannot stand in for concrete aggregate, pine bark, rust, painted plaster, timber or ice.

For each material define substrate, coating, exposed underlying layer, contamination, moisture, freeze state, local deposits, physical sample dimensions, normal strength and roughness range. Use the maps appropriate to it. Retain high-resolution masters where detail supports them. As a working target use 4K–8K source sets for hero surfaces, unique sheets for the sign and nearest window assembly, 2K–4K tileables for pedestrian surfaces and compact shared sets for distance. Determine actual runtime resolution by projected texel density and memory. Upscaling a low-detail image does not create authentic detail.

Separate lighting from reflectance. Remove baked sky coloration, large shadows, flashes and highlights from source albedo. Keep genuine pigment and small material changes. Characterize color in neutral diffuse light. Use base color and emissive textures with the correct sRGB decode. Keep normals, displacement, metalness, roughness, masks, AO and other numerical maps in data space. Verify tangent conventions using a signed test ridge. Confirm the normal map Y convention through export. Use a known linear workflow for lightmaps and HDR.

Check physical material response. Most visible painted metal is dielectric at the surface. Exposed metal is conductive. Oxides are generally dielectric. Prevent edge wear masks from turning every surface into chrome. Use measured glass behavior, starting near IOR 1.5 for common glazing, around 1.31 for compact clean ice and around 1.33 for liquid water. Snow is a porous aggregate with broad scattering. Test glazing against both dark interior and bright exterior. Thin-sheet and solid glass need consistent ray handling. Where a browser approximation changes transport, document it beside the comparison.

Keep macro, middle and micro structure separate. Broad exposure gradients and leaks belong to specific walls. Panel, board and aggregate scale should be anchored in meters. Pores, cracks, fibers and grain should remain stable while walking. Use direction-aware trims where construction repeats, unique UVs for identities and layered decals at physically defensible sites. Check a 20 m wall for tiled fingerprints, repeated stains and mirrored lettering. Inspect a 20 cm crop for plastic, overly smooth wear and relief that reverses under changing light.

### 13 · Build the blue hour in the light transport

This is the highest-priority look-development task. Return to A and B after every major lighting or material change. A visitor should know what time it feels like from a single frame of the radiator, a patch of bark or the underside of a balcony even if the sky is hidden.

**Sky.** Begin with a documented winter evening at the correct latitude, longitude and time zone. Evaluate solar depressions in the approximate range 4–8 degrees below the local horizon. The original capture times remain unknown. Use this range to search for the light. Record sun azimuth and elevation. Select a twilight-capable spectral or measured sky model, or use a calibrated high-dynamic-range blue-hour environment with an unobstructed horizon and appropriate cloud structure. Verify that the sky model remains meaningful after sunset. A daylight formula clamped to zero elevation may collapse or give a noon-like horizon. Place a test sphere, gray reference chart, vertical cards facing each cardinal direction, snow patch and dark bark under it. Compare sky and ground from the same camera.

Use a high, soft cloud field to suppress warm afterglow if needed. Evaluate a clear azure upper opening in B and a deeper, smaller one in A. Establish an azimuthal sky gradient giving surfaces a direction of light even without direct sun. Keep an unobtrusive horizon. A bright white stripe behind every tree, indigo zenith fading to violet candy, artificial star field, visible sun, warm orange slice, neon cyan fog or purple cast fails the reference.

**Directional light.** Compute the physical direct solar component and occlude it under the horizon. At the target blue hour there should be no hard direct solar illumination on the street. Retain the correct solar direction in the lighting rig. For interactive rendering, represent the brightest broad patch of sky with directional coefficients, directional lightmaps, probes or a deliberately soft shadowed directional approximation. If extracting a lobe into a directional source, subtract its contribution from the remaining irradiance to prevent double counting. Verify against the full-sky reference. Keep contrast and penumbra physically plausible. Avoid a second fake moon key.

**Global illumination.** The snow is a very large soft reflector. Test blue return into tree undersides, below a parked railing, under the sign, into window reveals, beneath the radiator and up the side of the wheel. Block that return with a dark board and confirm the expected reduction in a controlled render. Compare direct-only, first diffuse bounce and converged indirect images. Much of the room is lit by a chain from sky to snow to sill or floor to wall. Closets and deep wall cavities stay darker. Small warm local reflectance changes stay local. A constant ambient term bleaching every recess is a failure.

**Aerial perspective.** Treat air between player and distance as a medium with attenuation and in-scattering. Choose an initial visibility based on observed contrast loss across tree ranks and a believable winter landscape. For a homogeneous first fit, use T(d) = exp(−σt d), with σt approximately 3.912 divided by meteorological visibility in meters under the 2% contrast convention. Calibrate visibility separately for wooded lanes and broad open paths using density, height, water and weather. Add subtle height variation near hollows only if supported. Use the same field over cell boundaries. Preserve the horizontal silhouette of far woodland. A single opaque fog cutoff must never conceal a streaming hole.

Integrate medium color from available sky and scattering direction. Do not add saturated blue uniformly to black objects. Preserve contact contrast and detail within the first few meters. For an interactive froxel or ray-marched volume, use metric depth, stable jitter, rejection at disocclusions, depth-aware upsampling and consistent handling in reflections. Compare the path-traced air solution or a documented offline radiative transfer test. Flag the limitation if the selected web tracer cannot model the same medium. Export clear-air and atmosphere versions so the difference is visible.

**Exposure and camera response.** Establish manual exposure for the comparison cameras. Start physically, varying shutter, aperture and sensitivity to arrive at the target histograms after the output transform. Treat the original EXIF as unknown. Try plausible handheld twilight exposures and evaluate motion and grain. Lock the white balance so blue stays blue. Never let auto white balance neutralize the snow. Keep a version with the grade bypassed and a gray reference test so the origin of the blue can be inspected.

Use scene-linear floating-point lighting. For cross-renderer matching, store a known linear EXR, transform with the same OCIO configuration or measured display LUT and compare after one output encoding. If using Blender AgX and the Three.js AgX approximation, test them on identical ramps and the actual scene. Their defaults can differ. Match exposure, contrast, saturation, reference white and highlight handling. A linear buffer encoded twice will flatten the dark gradations that matter here.

In motion, prefer locked exposure or very bounded, slow adaptation with temporal smoothing. Meter a robust subset of the frame excluding the sign and near flakes. Entering a dark room may raise sensitivity modestly over a few seconds. Looking at a window must not turn the room to a black cutout or lift outside snow to white daylight. Walking out should restore the same world appearance without visible exposure steps. Keep the sky and snow as the continuity test.

**Optics.** Solve sensor crop, horizontal and vertical field of view, pose, principal point, roll, distortion and local slope. Use vanishing lines in the room, measured structure and multiple correspondences where possible. Start at a standing eye height near 1.6 m and search nearby values. A portrait crop is not evidence of a unique lens. Compare a moderately wide full-frame equivalent against a cropped normal lens. Fit using projected control points and keep plausible bounds. If one photo is ambiguous, save the competing fits and their evidence.

Prefer restrained lens behavior. A backdrop tree at 20 m can still be sharp. Actual near-lens snow can be very soft. Evaluate focus distance, focal length, aperture, exposure duration and circle of confusion together. A flash-lit flake receives a short pulse while the ambient exposure can record slower motion. Contrast sharp local kernels with faint moving edges when visible in B. Avoid tilt-shift miniatures, full-time strong depth blur, radial speed blur, broad glow, dramatic vignettes, heavy chromatic split, fixed dirt overlays and baked-in letterboxing. Apply faint sensor noise or dither only after the clean render passes. Monte Carlo noise does not count as a camera model.

### 14 · Three distinct rendering demonstrations

Maintain a shared scene specification for assets, transforms, sky, optical settings, snow state and weather time. Capture a camera matrix, projection, physical lens settings, scene revision, seed, simulation tick, loaded cells and material table for every comparison. The implementations below must depict the same place.

#### 14A · Walking renderer

Use Three.js with a verified combination of renderer, loaders, material pipeline and postprocessing. Prefer WebGPU where the required features work. Keep a tested WebGL2 walking fallback where feasible. Detect the actual rendering backend and limits. Make asynchronous initialization and missing capability paths explicit. Build a fully lit test tile before committing to a renderer ecosystem. Pin compatible versions and commit the lockfile.

Bake static multi-bounce diffuse response from the Blender source in Cycles for the fixed world hour. Choose irradiance or a clearly defined outgoing diffuse quantity. Decide explicitly which factors include base color and direct sky. A practical contract stores indirect diffuse irradiance and computes baseColor × irradiance / π for Lambertian reflection exactly once. If baking with another convention, document it and verify with white, gray and colored test patches. Provide a second non-overlapping UV layout with padding at the lowest supported mip. Audit seams, light leaks and UV density around windows.

Use directional probes or irradiance volumes for moving objects and foliage. Avoid probes interpolating through a wall. Put room probes inside the room and outdoor probes in open air. Use visibility weights near openings. Add local prefiltered specular probes with correct parallax where appropriate. Preserve sky occlusion beneath overhangs. Let active shadows respect moving geometry. Keep contact occlusion restrained and avoid multiplying pre-occluded textures, baked occlusion and screen-space occlusion together.

Implement actual triangle-ray visibility or reflection queries on supported hardware using a tested acceleration structure. A useful target is a wet rut or a remaining pane reflecting branches outside the camera frustum. Capture the off-screen caster, hit distance, hit object ID and resulting pixel. Compare a ray miss, rough reflection and a view with the off-screen object removed. Use screen-space refinements only with a stable world-space fallback. Keep the reported method accurate, including whether rays use software BVH traversal in compute shaders. A WebGPU context alone says nothing about hardware ray tracing.

#### 14B · Interactive progressive path tracing

Provide a visible, user-selectable photo mode at any loaded position, including an arbitrary point off the authored route. An implementation candidate is gkjohnson/three-gpu-pathtracer with three-mesh-bvh. Check the installed release, examples and actual API. The WebGPU branch documented during preparation uses WebGPUPathTracer from three-gpu-pathtracer/webgpu with Three.js WebGPURenderer. Its documentation warns about changing BVH APIs. Pin the tested combination. Do not mix classes, imports or assumptions from earlier WebGL releases into the WebGPU path.

Prototype an acceptance scene containing a thin window, opaque rough dielectric, painted metal, actual tree cutout, snow, room opening, environment map and one calibrated local emitter. Check support for texture transforms, normal maps, side flags, alpha shadows, instancing, transparency, transmission, IOR, lights and material graphs in the chosen version. The documented WebGPU implementation has restrictions on shader nodes and punctual lights. Enable multiple importance sampling where required. Bake graph-dependent roughness, color, displacement and density to supported representations. Evaluate animated positions and procedural vertex displacement into snapshot geometry. Verify that instanced branches really cast their own shadows.

When the user requests tracing, freeze a coherent weather and deformation state. Preserve the live camera, step, snow edits and all visible assets. Gather the renderable set in a worker-friendly representation. Include off-camera occluders and reflectors, a sufficient neighboring ring, fine foreground assets and distant proxy geometry covering the horizon. Use simplified geometry only where a tested comparison shows it has negligible influence. A camera frustum alone drops important indirect paths. Restore instancing or expand selected clusters according to tracer support. Observe memory limits before flattening the forest.

Create or refit the BVH and construct a physical material table. Set the scene in the tracer only after required textures, transforms and geometry have resolved. In versions supporting setScene, updateCamera and renderSample, follow the version's documented scene update and accumulation lifecycle. On camera movement offer a responsive preview and restart accumulation after the change. Rebuild or update geometry, material, sky and lighting data through the correct API when those inputs change. Merely zeroing a sample count will leave stale data in a cached scene. Prevent late asynchronous results from overwriting a newer camera.

Require sampled transport from the camera through actual intersections and scattering events. Use BSDF importance sampling, direct-light sampling, HDR environment importance sampling, MIS and an appropriate throughput termination scheme in a custom implementation. For supported library paths, confirm what the implementation provides. Start with a diffuse and specular path budget around 6–10 events and allow extra transmission events through glazing. Validate with a higher-depth convergence run. A single reflection and a static AO pass fail this requirement.

Provide low-sample previews, intermediate snapshots and a high-quality stationary result. Test 1, 16, 64, 256 and higher samples per pixel as resources permit. Compare independent seeds or split-sample residuals in the room, on dark snow and along bright window edges. Pick the final sample count from visible convergence. Retain raw and optionally denoised images. Reject denoisers that smear the wheel, flatten twig silhouettes, erase wire coverage, invent texture or remove subtle blue shadow detail. Record any radiance clamping and show its bias on a crop.

Show mode, actual samples, resolution and progress in an unobtrusive optional readout that disappears from captures. Provide cancel and return to walking at the same position. Dispose of resources safely. On unsupported devices keep walking available with an honest capability message. A raster image waiting behind a simulated sample counter is a failed build.

#### 14C · Light-origin transport and independent reference

Implement real light tracing, distinct from tracing a shadow ray toward a lamp. Export the same scene or validated representative cells from Blender to a renderer that supports paths originating at emitters. A concrete route is pbrt-v4 on CPU with the lightpath integrator, plus bdpt on a supported configuration for combined transport. Check the built version, its scene syntax and supported features. Use Cycles as a separate high-quality camera-path reference. Keep the implementations and images labeled.

For a light-path test, sample an emitter or environment according to emitted power, sample a position and a direction with their densities, carry flux with the correct measure, trace real intersections, sample scattering at surfaces and connect valid vertices to the finite camera or its documented sensor model. Evaluate visibility, geometry, aperture and sensor response with correct probability normalization. Accumulate on the projected pixel. In a bidirectional solution, connect feasible light and camera subpaths and use appropriate MIS weights. A contribution already included in a camera estimate must not be added again at full weight.

First validate a small diffuse room and opening with a known emitter. Compare mean linear radiance, indirect distribution and noise with an independent path trace. Then run the actual window bay with blue sky, snow outside, sill and a shaded wall, and a second real-world test on the sign or a wet track. Check measured geometry and material translation. If environment emission, a delta source, participating media or lens features have limitations in the chosen integrator, use a compatible controlled comparison and document the differences. Keep a physically supported full scene result on the appropriate path. Preserve input scenes, commands, elapsed times and raw EXRs. An offline light tracer should be labeled offline.

For every claimed transport feature provide an evidence row with method, implementation, where it runs, what it affects, how to toggle or reproduce it and known limitations. Include a still in which indirect snow bounce is isolated, one in which an off-camera reflector is proven and one illustrating the light-origin contribution. Reserve “real-time path tracing” for a measured moving path-traced renderer that actually meets the reported frame rate.

### 15 · Export, runtime and a large-world memory budget

Use reproducible GLB export from linked Blender collections. Keep source, validated raw export and optimized runtime version separate. Preserve names, pivots, useful custom properties, stable IDs, anchors, LOD membership, sockets and material assignments. Suggested names include A_Road_Birch_017_LOD0, B_Sign_Triangle_LOD0, C_Window_Bay03, COL_C_Stair and socket_cabin_07. Hide collision geometry in beauty passes. Confirm these identifiers actually survive export.

Bake unsupported Geometry Nodes output, procedural textures and high-poly relief into evaluated geometry and runtime maps. Retain instances where the target renderer supports them. Use glTF validation, geometry checks, UV/tangent tests and a real Three.js load. Consider meshoptimizer, KTX2/Basis and glTF Transform only after a visually correct uncompressed baseline. Compare the compressed version at the dark edges most likely to show blocking. Use sufficient precision for smooth normals, glass, subtle sky gradients and low-contrast snow. Keep the HDR lighting source at suitable precision.

Use a manifest per region with bounds, neighboring regions, asset hashes, transforms, LOD errors, estimated memory, collision payload, probes and spawn rules. Start with 64–128 m near-city cells and coarser forest or horizon groups, then tune from measurements. Stream by distance, walking direction and potential visibility. Keep the opening road lightweight enough for a quick first interaction. Compile critical shaders ahead of need. Load the next collision boundary before the player can arrive. Avoid a transient fall to empty world on a slow connection.

Use double-precision global location and camera-relative local rendering as necessary. When shifting origin, move render transforms, physics, snow fields, particles, audio, lights, ray queries, probes and previous-frame matrices coherently. Check a return route and one long sightline after repeated shifts. Retain determinism using world-space identifiers. Address depth precision across close glass and distant landscapes through a supported depth strategy. Validate every post effect that reconstructs depth.

Batch by material and spatial cell. Instance repeated building modules, poles, saplings, vegetation and fine debris with per-instance variation where appropriate. Keep separate culling bounds. Use projected error with hysteresis for LOD and keep decisive negative spaces in every representation. Protect thin poles, cables, distant spokes, window grids and dark twig coverage. Use stable transitions that survive camera motion, shadows and reflections. Maintain coarse neighbor proxies for path tracing and far sightlines.

Establish memory budgets using measured devices. Include GPU blocks, resident mip chains, decoded CPU buffers, duplicate textures, environment maps, shadow atlases, lightmaps, BVH buffers, render targets, browser overhead and peak allocations while switching modes. A single 8192² RGBA8 texture is 256 MiB before mips, about 341 MiB with a full uncompressed mip chain. Track decoded cost and network cost separately. Reuse textures and geometry by content identity. Dispose only after the last consumer leaves. Bound simultaneous decodes and prevent repeated photo-mode entries from accumulating ghost scenes.

Aim for stable 60 fps at 1920 × 1080 on a named capable desktop GPU, with a useful 30 fps reduced tier. These are design goals for walking. Measure the actual device, browser, backend, pixel ratio, resolution, warmup, median, p95 and p99 frame time, dropped frames, memory and stalls. Record the path tracer separately in time to first sample, samples per second and time to selected convergence. Check for software rendering such as SwiftShader, llvmpipe or Microsoft Basic Render Driver. A software-only VM gives compatibility evidence. Reserve hardware performance claims for measured hardware.

Under load, reduce far volumetric steps, distant update rate, excess shadow range, costly reflections, far foliage detail and resolution in a measured order. Protect the silhouette and negative space of the tree corridor, the sign and foreground details, glass, blue-hour exposure, street geometry, collision and the wheel. Leave detailed source assets intact. Verify every tier from the same cameras and note visual losses.

### 16 · Movement, physical interaction and sound

Start directly in the world at A. If the browser needs a gesture for pointer lock or audio, use a discreet single action. Allow WASD, mouse look, slower inspection, faster walking, crouch, Escape to unlock, photo mode, reset to stable ground and optional named location shortcuts. Offer adjustable sensitivity and a restrained field-of-view control. Preserve the reference cameras independently. Hide controls during clean captures. Keep the frame free of dashboards, crosshairs, game meters and permanent branding.

Use a fixed-step character simulation with interpolation and collision sweeps. Rapier is a practical option. Begin at 60 Hz or higher for difficult interactions. Use SI units and gravity near 9.81 m/s². Start with a capsule around 0.3 m radius, standing eye height around 1.6–1.7 m and normal walking near 1.3–1.5 m/s. Tune acceleration, braking, step height, maximum slope, crouch, overhead clearance, ground adhesion and foot placement against realistic stairs and doorways. Prevent tunneling through narrow surfaces. Correct initial overlaps, stuck corners, sudden vertical snapping and moving contact during cell swaps.

Use material-dependent traction and sound. Loose snow yields and damps a foot. Packed tracks take a firmer step. Ice carries a small amount of momentum. A chipped concrete edge has a hard contact. Test walking diagonally up stairs, backing through a doorway and crouching beneath a sill. Keep motion restrained with minimal camera bob and a reduced-motion setting. Avoid exaggerated inertia and repeated looping hand animations.

Drive a coherent local simulation. Use fixed anchors, bounded angular motion and damping for a loose hanging cable or attached metal sheet only where appropriate. Model heavy items at rest unless there is a credible force. A nudged small fragment should have plausible mass and friction, settle and sleep. Keep collision proxies slightly smoother than visually complex rubble while preserving real obstacles. A branch, post or railing should have collision at the place the eye expects. Use simplified interactions for dense brush. Do not make an impassable solid wall from every grass blade.

Make the air and sound respond to architecture. Use cleared recordings of low winter wind, sparse branch creaks, distant ambient air, powder compression, compacted footsteps, glass grit and a different room response. Spatialize the source and occlude it with geometry. Window openings admit wind and outside sound. An enclosed passage has different reflections. Preserve long quiet intervals. Avoid soundtrack, scripted scares, incessant Geiger ticking, jump effects and a fabricated industrial roar. Allow mute. The visual world must stand on its own without audio.

### 17 · Execution order and completion gates

Start work immediately. Inspect the actual workspace, available DCC, browser and graphics devices, storage and applicable project conventions. Preserve useful existing code. Keep changes focused. When a tool is absent, choose an equivalent that meets the same physical or visual requirement. Record unsupported tasks explicitly. Do not wait for approval on routine reversible craft decisions. Spend effort where measured differences remain.

**Pass 1 — spatial evidence.** Open A, B and C. Extract normalized features, masks and color observations. Begin the reference board and resolve geography. Build the terrain and landmark massing in Blender. Fit the first cameras, validate the street graph and run a browser walk on the coarse world. Save top-down evidence with roads, landmarks, cell boundaries, camera cones and uncertainty. This establishes scale. All temporary block geometry needs replacement before final review.

**Pass 2 — the first road.** Finish a walkable stretch with enough reachable woodland to move well off axis. Make the hero foreground trees, bank, tire profiles and distant canopy. Calibrate the sky in the real camera. Inspect a neutral render, Cycles, the live browser, the tracer and motion. Compare at original size and high resolution. Fix the three most visible discrepancies. Repeat until the road holds up when looking down, up and backward. Use the result as a binding calibration for the remaining world.

**Pass 3 — the clearing.** Solve B with a physically modeled triangle, support, thicket, snow and lens. Photograph the back. Compare with and without the flash hypothesis. Walk toward it from a distance and continue past it. Check that the nearby weeds and loose flakes respect depth. Transition between forest and clearing without changing the global clock or painting a new sky.

**Pass 4 — the window and wheel.** Lock the wheel, park and surrounding town geometry together. Complete the room, hall, exterior facade, snow openings and the approach to the park. Solve C in edges. Relight using A and B. Compare indirect illumination, glass transmission and reflections. Leave the room and go to the same wheel. Look back toward the same windows. If the parallax is wrong, repair the physical alignment.

**Pass 5 — complete the geographic world.** Bring each remaining district, connection, water edge, industrial exterior and intervening forest up to the established standard. Use the coverage map to identify omissions. Walk each transition. Preserve the variation between a dense housing court, open square, recovering woodland, riverbank and industrial horizon. Recheck the three anchor photographs after every change to a shared material, sky, exposure transform, animation or LOD system.

**Pass 6 — physical and rendering proof.** Validate the three rendering paths, ray diagnostics, snow edits, branch and particle behavior, indoor exclusion, streaming, memory and hardware tiers. Run the matched light-tracing tests. Profile, fix and retest. A high sample count on one camera cannot substitute for the working application.

**Pass 7 — independent visual critique.** Give actual renders and references to a fresh visual reviewer if available. Otherwise conduct separate geometry, material, lighting and interaction reviews yourself, with controls and explanatory captions hidden on the first look. For every failure name the exact region, visible symptom, likely physical cause, file or asset to change and repeatable check. Correct the scene and render again. Keep the prior version so a “fix” can be compared. Spend another pass on the weakest location after the three principal views look convincing.

Maintain a short project checkpoint with completed coverage, unverified claims, current evidence, outstanding work, next action and exact resume commands. If the environment reaches an actual execution limit, preserve a runnable build, editable source and location-specific backlog. Resume from that state. Completing the three anchor views is an intermediate milestone. The city, forest and station landscape remain required.

### 18 · Photographic acceptance protocol

Make a comparison utility that loads the actual render and reference with a consistent crop, color transform and size. Save reference, rendered image, adjustable overlay, silhouette difference, edge correspondence and ungraded comparison. Use C only in grayscale or as an edge map for alignment. Evaluate its lighting against the A/B standard with a separate exterior patch visible through an open pane.

- Render at each original size and at a high integer multiple where practical. Suitable comparison masters are A at 3068 × 4082, B at 4068 × 2712 and C at 2345 × 4179. Downsample using a known filter. Also deliver native 3840 × 2160 landscape captures from free exploration. Preserve field of view and record sensor fit when changing aspect. Never stretch a portrait into a landscape.
- In A compare the road convergence cue, distance between ruts, road fraction, canopy gap, negative space and the large trunk angles. In B compare triangle vertices, plate size, tilt, pole contact, crown height and the break between thickets. In C compare window corner reprojection, header angle, pier width, sill profile, wheel center, wheel diameter and visible floor share.
- Aim for major hard landmarks within about 1–2% of the frame dimensions and measured sign and wheel sizes within roughly 5–10% of the reference. For A's organic forms compare broad masks and branch density by depth. Prefer true geography over an impossible camera fit. Report residuals where the source and measured world disagree. Keep the raw unwarped render.
- Compare luminance in independently masked sky, snow, bark, recesses, sign, window reveals and shaded floor. Look at the darkest 5% for clipping and color banding. Check bright flakes for retained shape and localized clipping only. Preserve the correct gap between sky, reflected snow and occluded woods. Inspect a calibrated display image at both thumbnail size and 100%.
- Capture each hero camera, a half-meter sidestep, three meters left or right where physically reachable, the reverse view, an upward tilt, a knee-height inspection and a view approaching from the opposite direction. At the room window use a physically valid lateral position. Repeat on a different weather seed. A model that works only in the aligned projection fails.
- Choose at least twelve additional unscripted reachable ground-level camera positions spread across the mapped district types. Save a reproducible selection seed. Include a blank facade, rear elevation, empty stretch of road, forest interior, edge of a loaded region, view from the shore and ordinary stair landing. Show all twelve, including the weakest.
- Capture a moving sequence at ordinary walking speed. Examine fine branch shimmer, wire aliasing, specular crawl, unstable shadows, fog trails, ghosting around snowfall, abrupt exposure, microstutter, collision jitter and LOD pops. Pause on disocclusion frames. Fix issues in motion even if every still looks good.
- Where reviewers are available, mix held-out real winter photographs with synthetic frames at matching sizes without a label. Ask for the concrete cue that gave each synthetic frame away. Keep subjective evaluations separate from measured alignment. Never fabricate a reviewer or score.

### 19 · What to repair when it looks like computer graphics

| First visible failure | Inspect and change first |
|---|---|
| The scene feels like midday with a blue overlay | Measure sky distribution, horizon brightness, absence of hard sun, shadow-to-sky ratio, meter behavior and neutral materials. Return to the original A and B patches. |
| The image is purple or washed-out lavender | Remove daylight contamination from C and other references. Check white balance, sky sampling, color transforms and the red channel in snow. |
| The entire frame is flat navy | Restore sky solid-angle variation, first-bounce snow illumination, directional gradients, dark cutouts and a few correct local returns. |
| The snow looks like sculpted marshmallow | Lower uniform rounding, vary support, cut irregular crust edges, add stem penetrations and break the surface into windward and lee zones. |
| The forest resembles a repeating tunnel | Rebuild the nearest silhouettes individually, vary canopy age and edge thickness, offset negative spaces and add actual depth behind both banks. |
| The branches look like static noise | Correct tapered radii, fork hierarchy, intermediate limbs, mip coverage, distance filtering, silhouette density and motion phase. |
| The sign resembles a luminous decal | Inspect sheet thickness, bolt seating, reflectance, light angle, material response and the local exposure with the flash disabled. |
| Snowflakes resemble a dust overlay | Measure focus, apparent size by distance, speed, shutter, occlusion, near light and world-space movement. |
| Buildings read as textured boxes | Cut openings through walls, give them real reveals, repeat structural bays, model floor edges and corners, and add depth behind glazing. |
| Interiors look uniformly gray | Inspect sky visibility, bounced irradiance, glass flags, near-field occlusion, lightmap seams and camera adaptation. |
| The wheel feels enormous through the window | Re-solve distance, wheel plane, lens and rise. Inspect angular diameter against the measured exterior model. |
| The plant resembles a toy | Check scale against the official arch span, end curvature, panel pitch, roof massing, occluding trees and distance attenuation. |
| The whole image is busy | Remove evenly distributed decoration, preserve broad snow masses, reduce unmotivated contrast and let details cluster by cause. |
| A perfect hero view falls apart after a sidestep | Inspect adjacent geometry, actual depth, backside coverage, view-dependent cheats, missing occluders and streamed cells. |

Do not ship any pass that depends on hiding its weakness with denoising, motion blur, fog, film grain, darkness or grading. Inspect the ungraded, neutral-light and geometry-only diagnostics as well as the intended blue hour. Fix problems at the layer that creates them.

### 20 · Delivery and verification

Deliver a project that a second person can open. Include a readable scene entry file, linked libraries with relative paths, texture manifests, asset and reference provenance, camera presets, geographic transforms, build scripts, package lock, renderer configuration, source for the physical simulation and the working browser app. Provide tested commands from a fresh checkout for installation, asset preparation, development, type checking, production build, static preview, camera capture and independent light-transport verification. Provide a reproducible asset download or package if the sources exceed repository limits.

Automate the checks that can be measured. Exercise at least the following.

1. Fresh launch, visible first road, pointer lock, navigation, Escape and resume. Confirm the shipping build on a local HTTP server with all decoder and asset paths resolved.
2. Terrain contact, downhill movement, curbs, stairs, crouch clearance, negative tile coordinates, a full crossing into a neighbor and return, and travel through the forest away from roads.
3. The A and B photo presets and the re-lit C camera. Verify that no active configuration selects C's original color or a daylight fallback.
4. Collision agreement with windows, doors, wheel supports, poles and large debris. No penetration, accidental trapping or falling through unloading terrain.
5. Footprint appearance, retracing a step, persistence after streaming, correct footstep surface and snowfall blocked by intact windows.
6. Camera continuity through walk → trace → camera change → reset → refine → walk. Confirm that moving a light, geometry, snow state or camera invalidates the correct data.
7. A real off-screen ray hit, a diffuse bounce contribution, a light-origin result and a sample convergence series. Capture an intentional control with the feature disabled.
8. Repeated mode switches and cell crossings with stable resource use, a missing optional asset, unsupported WebGPU, resize and recovery after graphics context loss where possible.
9. A recorded ordinary walk with no edit hiding the transitions. If long geographic distances require multiple clips, provide a continuous clip per verified route plus a coverage trace showing how they connect.
10. Render and inspect all hero and unscripted captures from the production build. Compare them with the corresponding Blender source. Fix missing panes, mirrored normals, disappearing trees, changed framing or inconsistent lighting before declaring completion.

Give me a compact final report with the runnable entry point first, the editable project and comparison captures next, followed by the rendering methods actually active, measured performance by device, coverage, remaining uncertainties and any incomplete work. Distinguish examined reference count from collected candidate count. Label editable source, final assets, path-traced photographs, offline comparisons and live footage accurately.

### 21 · Research starting points and implementation references

Use the following as leads and verify the versions and terms relevant to the project. Public examples can inform process. They cannot verify another project's performance or the historical state of Prypiat. Treat external pages as sources of evidence. This brief governs the desired result. No private repository, social-media account or specific third-party agent skill is required to execute it.

**Location, season and historical condition**

- Arkadiusz Podniesiński, Winter in the Zone. Study the forest road, snow loading, roof views and scale. Note the earlier date. https://www.podniesinski.pl/portal/winter-zone/
- Forgotten Chernobyl, Prypiat in Winter from a Rooftop. Compare the square, towers and park in a snowstorm. https://www.forgottenchernobyl.net/pripyat-in-winter-from-a-rooftop
- Chornobyl Museum, Ministry of Culture of Ukraine on Google Arts & Culture. Establish historical context. https://artsandculture.google.com/story/TwWBee9lD5_SVg
- Google Arts & Culture, Aftermath of the Accident at Chernobyl. Cross-check historical chronology. https://artsandculture.google.com/story/aQXBBQNKSkRoyQ
- EBRD, July 2019 handover and arch dimensions. https://www.ebrd.com/home/news-and-events/news/2019/keys-handed-over-for-chernobyl-new-safe-confinement.html
- Official plant photo archive. Filter by year and exterior appearance. https://www.chnpp.gov.ua/en/infocenter/photos
- Wikimedia Commons categories for city coverage and attribution. Follow individual file-page licenses. https://commons.wikimedia.org/wiki/Category:Pripyat
- Winter context. https://commons.wikimedia.org/wiki/Category:Snow_in_the_Chernobyl_Exclusion_Zone
- Palace and wheel. https://commons.wikimedia.org/wiki/Category:Palace_of_culture_in_Prypyat and https://commons.wikimedia.org/wiki/Category:Ferris_wheel_in_Prypiat
- Map data terms. https://www.openstreetmap.org/copyright
- Real surface and environment source libraries. https://polyhaven.com/ and https://ambientcg.com/

**Graphics, geometry and transport**

- Blender 4.5 LTS glTF export and supported node arrangements. Check changes in your installed version. https://docs.blender.org/manual/en/4.5/addons/import_export/scene_gltf2.html
- Blender Cycles light paths. https://docs.blender.org/manual/en/latest/render/cycles/render_settings/light_paths.html
- Three.js color pipeline. https://threejs.org/manual/#en/color-management
- Three.js source and runnable examples. https://github.com/mrdoob/three.js
- Progressive tracer and version-specific WebGPU limitations. https://github.com/gkjohnson/three-gpu-pathtracer and https://github.com/gkjohnson/three-gpu-pathtracer/blob/main/src/webgpu/API.md
- Accelerated geometric queries. https://github.com/gkjohnson/three-mesh-bvh
- Light transport theory, bidirectional path construction and camera connections. https://www.pbr-book.org/3ed-2018/Light_Transport_III_Bidirectional_Methods/Bidirectional_Path_Tracing
- Independent CPU implementation of lightpath and bdpt. https://github.com/mmp/pbrt-v4/blob/master/src/pbrt/cpu/integrators.cpp
- glTF validation and offline optimization. https://github.com/KhronosGroup/glTF-Validator and https://github.com/donmccurdy/glTF-Transform
- Browser physics implementation and character controller. https://rapier.rs/docs/user_guides/javascript/character_controller/

**Agent practice and public prompt examples**

- Study photo decomposition, shot contracts and verification in https://github.com/gabros20/3d-skill
- Check release-specific lighting, material and loading guidance in https://github.com/CloudAI-X/threejs-skills
- Use the concept-to-runtime inspection checklist in https://github.com/Neonstudio28/awesome-gamedev-agent-skills/blob/main/skills/disciplines/create-game-assets/references/three-d-pipeline.md
- For depth of execution and evidence-based completion, consult https://github.com/Leonxlnx/unlazy
- Review the historical reconstruction and visual self-critique example in case 78. https://github.com/yaolifeng0629/awesome-gpt-6.3-astra-prompts#prompt-78
- Find additional public Blender reconstructions and original post links in https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/stack-blender.md and https://github.com/carpentry-liu/awesome-astra-3d
- Givros, connected snowy environment and reference comparison passes. https://x.com/givros/status/2123763298839806347 and https://x.com/givros/status/2129497763247247793
- LexnLin, forest density and close detail. https://x.com/LexnLin/status/2096263046918197609
- Garrett Johnson, WebGPU path-tracer release discussion. Verify against the actual package. https://x.com/garrettkjohnson/status/2104813951506940229

### Final instruction to Astra

Open A and B side by side now. Look at how dark the road is, how little of the sky is visible, how blue the snow remains when the clearing opens and how small the warm sign feels. Commit that relationship to the lighting tests before you build the first tree. Open C for the lines of the windows, floor and wheel. Imagine that the photographer stepped into that room on the same evening as the other two pictures.

Build the place. Let me walk away from each photograph and find another angle that feels equally real. The final frame, wherever I stop, must still belong to the winter blue hour of photographs 1 and 2.
