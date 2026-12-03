# Aotearoa terrain

Terrain Builder source for the 25.6 km Aotearoa map. Designed by Keybro, [Keybrogaming.com](https://keybrogaming.com). Ideas and brainstorming by sirvival.

The heightmap sits above the engine sea. The water plane stays at height 0. The deepest cell is 2 m and the highest is about 587 m. The old shoreline is about 55 m. Black in `source/heightmap_4096.png` is 2 m and white is 588 m (`source/heightmap.json`).

```
pip install -r tools/requirements.txt
python tools/png_to_asc.py
```

That writes `source/heightmap_4096.asc` (about 120 MB, not committed). The script prints the range. It should read **2.0 .. 587.3 m**.

In Terrain Builder, **File → Import → Terrain** and choose that file. The header is easting 200000, northing 0, cell size 6.25. Save, close the 3D view, and open it again.

To drop this into an existing `P:\maps\aotearoa` checkout, replace `source\heightmap_4096.png`, `source\heightmap.json` and `source\objects`, then run the script again. Lake levels and the other absolute heights in `source/objects` are raised with the ground.

The full checklist, from the heightmap through object import, layers and (with the map repo) packing a test server, is [docs/TERRAIN_BUILDER_GUIDE.md](docs/TERRAIN_BUILDER_GUIDE.md).

Split out of [aotearoa-dayz-map](https://github.com/KeybroAU/aotearoa-dayz-map).
