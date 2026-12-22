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
- **No cutting or tearing**, no layers of clothing, no friction on colliders.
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
