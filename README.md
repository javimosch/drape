# drape

Cloth for agents: a banner, a curtain, a cape or a sheet from a short text file, baked into a vertex-animation texture and a static mesh that any engine can play, plus a ready Godot 4 scene.
One native binary, no GPU, no engine, no art files.

Free for noncommercial use. **Commercial use needs a licence: javi@intrane.fr** (draft terms in [COMMERCIAL.md](COMMERCIAL.md); the licence choice is not final).

    drape guide                          # the file format, as JSON
    drape bake examples/banner.cloth --out out --godot

![four cloths rendered in Godot 4: a striped silk banner blown on a pole, a gauze curtain, a wool cape on a figure, and a cotton sheet over a ball](docs/gallery.jpg)

A cloth file:

    cloth banner
      size 1.6 1.0            # metres
      grid 40 26              # particles
      material silk           # gauze silk cotton linen denim winter sheet quilt
      pin top                 # held along the top edge
      wind 5 70               # m/s, direction in degrees (0 towards +x, 90 towards +z)
      gust 0.4
      turbulence 0.3
      seconds 4

`drape guide` lists every key: pins (edges, corners, points), a flat sheet over a height, sway and bob of the frame the cloth hangs from, sphere, capsule and plane colliders, self-collision on or off,
substeps and iterations, a seed.

## What it makes

For each cloth, in `--out DIR`:

- `NAME.glb`: the cloth at its first frame, with `uv` = cloth coordinates and the vertex colour = the vertex index (red = high byte, green = low byte)
- `NAME.pos_hi.png`, `NAME.pos_lo.png`: the position of every vertex in every frame, one pixel each (x = vertex, y = frame). The high and low byte are two 8-bit textures, so any engine can read 16 bits per axis:
  `position = bounds_min + (hi * 256 + lo) / 65535 * bounds_size`
- `NAME.nrm.png`: the normals, the same layout
- `NAME.preview.png`: six frames from a three-quarter view
- a JSON report: frames, vertices, bounds, `max_stretch_pct`, `max_speed_mps`, timings

A 1000-vertex cloth of 120 frames bakes in about 3 seconds on one core.

## For engines with no vertex-texture path: `--morph`

`drape bake FILE --morph` also writes `NAME.morph.glb`: the cloth at frame 0, one glTF morph target per frame (position and normal deltas from frame 0) and an animation of the mesh's weights that steps through them at the baked fps (STEP interpolation: at frame f, weight f is 1 and the rest 0).
Any engine that imports glTF blend shapes plays it. The file is about 24 bytes x vertices x frames + 4 x frames squared (the default 32x24 cloth, 4 s at 30 fps: 2.3 MB), so it is limited to **240 frames and 400000 vertices x frames** (about 10 MB); a bigger cloth is an error (92).
Imported in Godot 4.7: 45 blend shapes, one `weights` track per blend shape, and frame N of the animation puts a vertex within 1e-4 m of the baked texture position. With a cut or a tear the mesh is unwelded and a dead triangle shrinks to its centroid in the frames where it is dead, so no shader is needed.
Godot stores the blend shapes as absolute positions (`BLEND_SHAPE_MODE_NORMALIZED`).

## Cutting and tearing

    cloth banner
      pin top
      cut 0 0.5 1 0.5 at 0.8     # a slash from the left edge to the right edge, halfway down, at 0.8 s (cloth coordinates 0..1, y down from the top)
      tear 1.3                   # a structural edge stretched past 1.3 times its rest length breaks

A slash removes every structural, shear and bend constraint it crosses, so the two pieces move on their own (the lower half of a pinned banner falls). A torn edge also removes the shear constraints beside it and the bends over it.
The topology stays fixed, so the cut-away triangles are switched off per frame: **a triangle is dead when one of its three edges (two structural and the anti-diagonal shear) is removed.** With a cut or a tear:
- the glb is unwelded (three vertices per triangle; triangles already dead at frame 0 are left out), `COLOR_0` red/green = the particle, blue/alpha = the triangle's owner particle;
- the alpha of `nrm.png` (255 otherwise) holds the dead bits at the owner particle (the cell's top-left corner): `255 - 1 * (first triangle dead) - 2 * (second triangle dead)`;
- the Godot shader (`--godot`) reads them and `discard`s dead triangles, so nothing is stretched across the cut. An engine that does not read the alpha shows the stretched triangles: implement the same discard;
- the report adds `connections_start`, `connections_end` (structural constraints), `cut_constraints`, `torn` and `triangles_dead`. Frames before a cut are identical to the same cloth without it. Without `cut` and `tear` every output byte is unchanged.

## Layers: a cloth over another

    cloth under
      size 1.2 1.2
      flat 0.6
      pin corners
      material denim
    cloth over
      size 0.8 0.8
      flat 1.0
      pin none
      over under             # held up by `under`

`over OTHER` makes a cloth lie on another cloth of the same file (a sheet over a sheet, a cape over a shirt). The cloths are baked one after the other, not together: OTHER first, its frames (the settle too) kept in memory, then the upper cloth, which at each of its own substeps sees OTHER's surface (linear between two frames) and is kept off it.
**OTHER is not affected by the cloth over it** (a cape does not push the shirt), which is enough when the lower cloth is held by pins or colliders. Each particle of the upper cloth is kept a gap (both fabric thicknesses plus `margin`) from OTHER's triangles, on the side it was on in the substep before (so start it on the side where it should stay), with `friction MU` against OTHER's own motion.
Both cloths need the same `fps` and `settle` (92 otherwise), OTHER cannot be cut or torn, a cycle or an unknown name is 92. `--only upper` still bakes OTHER and writes its files, and the report of the upper cloth gains `"over"`.
Checked: `examples/layers.cloth`, a cotton sheet dropped 0.4 m on a pinned denim one: over 75 frames the smallest signed distance of the upper particles along the lower triangles' normals is 0.022 m (the gap), against particles several metres through it without `over`.
It is particle against triangle, not triangle against triangle, so an edge of the upper cloth can still cut through a very coarse lower grid. It costs about as much as one more self-collision pass.

## In Godot 4

`--godot` also writes `NAME.gdshader`, `NAME.gd` and `NAME.tscn`. Copy them with the PNGs and the `.glb` into your project (`--godot-path res://fx` says where), import the three PNGs with
**Lossless**, no mipmaps and no sRGB, and instance `NAME.tscn` (it turns off mesh LOD for the cloth: a simplified LOD deformed by the texture would tear): it loads the mesh, applies the vertex-animation shader and steps the frame at the baked rate.
Loaded in Godot 4.7 and rendered; the cloth moves and is lit correctly.

## The model

Position-based dynamics: stretch, shear and bend constraints with the stiffness, damping and weight of the chosen material (values are game approximations I chose, not measurements);
strain limiting at 4% per edge; wind that blows on every triangle through its velocity relative to the air, so a cloth that is already moving feels less of it and a lighter material flutters more;
pins that can sway; spheres, capsules and planes as colliders; a spatial hash over the particles pushes apart parts of the cloth that touch. Same file and seed, same frames.

## Limits

- **Self-collision is particle against particle** (`selfcollision on|off`, on by default): particles that are not within 2 grid cells of each other are kept about half a grid spacing apart (at least twice the fabric thickness), so a folded cloth stacks instead of passing through itself. It is not triangle against triangle: a fold cannot be thinner than that distance, and on a very sparse grid a fold can still slip between two particles. It costs 10 to 30% more bake time.
- **Cutting and tearing** (`cut X0 Y0 X1 Y1 at T`, `tear FACTOR`) work at the grid's resolution: the hole's edge follows the cells, so a diagonal slash leaves a stair-stepped edge, and a cut starts at the first frame at or after T. A torn cloth usually lets go at the pins first, where the stress is. The strain limit holds an edge to about 4% after each step, so `tear` needs a load that stretches the cloth (strong wind, a heavy cloth on few pins). Dead triangles are discarded by the Godot shader; in another engine you must do the same (see below).
- **Layers** (`over OTHER`): the lower cloth does not react to the upper one (see below), only the particles of the upper one are tested against the lower one's triangles, and a particle that goes round the lower cloth's edge to its far side stays there.
- Stretch depends on the wind and the substeps; the report says how much (`max_stretch_pct`). Raise `substeps` to bring it down (a 1.6 m silk banner in a 5 m/s gusty wind: 11.7% at 4 substeps, 4.4% at 8, the default).
- One cloth is at most 9216 particles and 4096 frames.
- Linux x86-64.

## Where it comes from

The idea of a cloth that agents can bake from text, with materials, relative wind and a frame that sways, was inspired by [ThreadFit](https://github.com/ycwdjb599-hub/ThreadFit) (MIT).
No code and none of its sample assets are used; the solver, the materials and the file format are written here.

## Telemetry

drape sends anonymous usage counts after `bake`: tool, version, install/run/error, verb, OS, architecture, exit class and time. No identity, arguments, file names, paths or your data.
It says so on stderr the first time. `drape telemetry` prints the exact payload. Turn it off with `DRAPE_TELEMETRY=0`, `DO_NOT_TRACK=1` or `drape telemetry --off`; it is off in CI.

More from [Machin Technologies](https://machin-technologies.intrane.fr).
