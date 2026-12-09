# Hi, I'm Dikshant 👋

**Technical Artist & Pipeline Developer** · Pune, India

I build the tools that sit between 3D art and the engine: procedural geometry, CAD import, DCC automation and runtime systems in **Unity** and **Unreal Engine 5**. Nearly 4 years across 3D production and engine-side technical art.

- 🔭 Currently **3D Designer & Technical Artist** at Global Info Cloud
- 💼 Open to **Unity Technical Artist / Unity Developer** roles (remote, hybrid or on-site)
- 📫 solospecter404@gmail.com

---

## 🏠 Home Designer: Unity HDRP (Global Info Cloud)

A runtime home and interior design application built in Unity HDRP. Users draw a floor plan in 2D and get a fully furnished, walkable 3D home. My work on it:

- **Procedural architecture**: walls with shared partitions and room snapping, wall openings and niches (Clipper-based 2D booleans), door and window reveals, multi-shape staircase generator (straight / L / U, auto-fit to storey height, floor-hole cut), ceiling pattern generator
- **Procedural furniture and lighting**: sofa generator with several sofa types, surface-mounted LED profile lights with procedural meshes and tube area lights, IES Lighting Toolkit that generates photometric `.ies` files checked against real manufacturer spec sheets
- **CAD import**: DXF/DWG floor plans brought in as a layered underlay, with a layer panel and a measurement tool
- **Runtime tools**: 3D transform gizmo with snapping and increments, SketchUp-style orbit and zoom camera, viewport view modes (custom HDRP shader plus AO overlay pass), UI Toolkit (UXML) interface
- **Content pipeline**: 1,200+ item furniture catalog driven by JSON, AssetBundle download queue and caching served from Cloudflare R2, live floor-plan sharing between host and viewers over WebSocket

---

## 🛠️ Personal projects

| Project | What it is | Stack |
|---|---|---|
| **[HEARTLOOM: The Fractured Kingdom](https://github.com/solospecter-dev/heartloom-showcase)** | Top-down dark-fantasy action roguelite with a story campaign: 4 regions, 5 bosses, seeded roguelite runs, all UI built from code (in development; formerly Pixel Myth). [Code showcase →](https://github.com/solospecter-dev/heartloom-showcase) | Unity · C# · Python |
| **DWG Direct** | Native DWG reader for Unity that works at runtime and in the editor, built for CAD-to-3D workflows | C# · Unity |
| **TreeForge** | Procedural tree generator for Maya: 9 tree types, seed-driven variation, solved UVs and optimized geometry | Python · OpenMaya 2.0 |

## ⚙️ Pipeline scripts

- **Maya asset-hierarchy builder**: renames meshes, groups them under a root and adds socket locators for the catalog pipeline (`maya.cmds`)
- **Thumbnail generator**: reads product data from Excel and composites product images with titles into named PNGs (pandas, Pillow)
- **Bulk texture → HDRP material converter**: Unity Editor tool
- **JSON catalog maker**: turns product lists into catalog JSON

---

## 🧰 Toolkit

- **Engines:** Unity (HDRP, URP) · Unreal Engine 5
- **Languages:** C# · Python · HLSL
- **DCC:** Maya · Blender · 3ds Max · ZBrush · Houdini · Substance Painter · SpeedTree · Gaea
- **Visualization:** Lumion · D5 Render · V-Ray
