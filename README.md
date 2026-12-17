# Project area map – Ambaro Bay, Madagascar

Interactive web map of the proposed project area (IKI Medium Grants concept note), built with open-source tools (MapLibre GL JS) and published via GitHub Pages.

## Contents

| File | What it is |
|---|---|
| `index.html` | The map. Self-contained: all layers are embedded, so it works as a single page. |
| `data/project_sites_tgrn.geojson` | 7 community mangrove zones (TGRN) |
| `data/fisheries_zones_tgrh.geojson` | 8 fisheries zones (TGRH) in Ambaro Bay; 4 belong to project villages (Ambodibonara, Ampasivelona, Ankazomborona, Antenina), per WWF Madagascar Dec 2026 |
| `data/communes.geojson` | Communes of intervention (simplified) |
| `data/districts.geojson` | Districts (simplified) |
| `data/batan_management_areas.geojson` | BATAN area management plan zones |
| `data/mangroves_gmw_2025.geojson` | Mangrove cover 2025, Global Mangrove Watch v4.1.12 (Bunting et al. 2026, doi:10.5281/zenodo.21346457, CC BY 4.0), clipped to 48.45–49.20 E, 12.60–13.75 S and simplified (~22 m tolerance, patches under ~0.2 ha removed) |

All layers were converted from the KMZ files provided by WWF Madagascar. Commune and district boundaries were simplified to keep the page small; site and fisheries-zone boundaries are near original resolution.

## Basemaps

- **Map** (default): WWF light base style, adapted from the WWF KAZA base style (CARTO vector tiles; English labels, wetlands and main roads added).
- **Satellite:** Esri World Imagery – shows the mangroves.
- **Dark:** CARTO Dark Matter.

The overlay colours adapt to each basemap.

## PDF map

The "Map info" panel has a download button for `Ambaro_Bay_project_map.pdf`. Upload the PDF with exactly this file name to the repository root (next to `index.html`).

## Publish with GitHub Pages

1. Create a repository in the WWF GitHub organisation (public), e.g. `ambaro-bay-project-map`.
2. Upload `index.html`, `README.md` and the `data` folder to the main branch.
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
4. After a minute the map is live at `https://<organisation>.github.io/ambaro-bay-project-map/`.
5. Test the link in a private browser window and on a phone. Do not rename or delete the repository until the IKI evaluation is finished.

## Before publishing

- **Data permission:** confirm with WWF Madagascar and the COBAs that the site and fisheries-zone boundaries may be shown publicly.
- **WWF logo:** add the official logo from the WWF brand portal if wanted (not included).
- **Licence:** suggested MIT for the code; data licence to be agreed with WWF Madagascar.

## Credits and contact

Map: Helga Kuechly, WWF Germany, December 2026 · Contact: globil@wwf.de

## Sources

Boundaries: WWF Madagascar. Basemaps: Esri World Imagery; © OpenStreetMap contributors; © CARTO. 
Built with open-source tools (MapLibre GL JS). Web map code developed with AI assistance.
