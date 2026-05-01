# Vector Map Generation Setup

> **Note:** The instructions and Docker commands below assume that your project is located at `D:\osm-data`. If you use a different path, make sure to update the volume mounts (`-v "D:\osm-data:/data"`) in the Docker commands accordingly.

## Directory Structure and Required Data
To set up this project from scratch, you need to create the following directories and place the corresponding files in them:

* **`source/`**
  * Place the raw OpenStreetMap data in `.osm.pbf` format here.
  * **Where to download:** [Geofabrik](https://download.geofabrik.de/)
  * *Example: `germany-latest.osm.pbf`*

* **`coastline/`**
  * Place the world ocean shapefiles here (to render water and seas on the map).
  * **Where to download:** [OSMData Water Polygons (WGS84)](https://osmdata.openstreetmap.de/download/water-polygons-split-4326.zip)
  * *Important:* Extract the archive so that `water_polygons.shp`, `.shx`, `.dbf`, and `.prj` files are located directly in this folder.

* **`landcover/`** *(Optional)*
  * Natural Earth shapefiles for rendering urban areas, glaciers, and ice shelves.
  * Referenced in the config, paths: `ne_10m_urban_areas`, `ne_10m_antarctic_ice_shelves_polys`, `ne_10m_glaciated_areas`.

* **`generated/`**
  * `tilemaker` will save the generated map files (`.mbtiles`) into this folder.

---

## 1. Generating MBTiles (Maps)
Run the generation from the `osm-data/` folder. If you need to render multiple regions, simply add extra `--input` parameters (e.g., `--input /data/source/france-latest.osm.pbf`).

> **Zoom Levels:** By default, the configuration is set to render zoom levels **1-11** for faster generation and smaller file size. If you need maximum street-level detail (zoom levels **1-14**), open `config-openmaptiles.json` and change the `maxzoom`, `basezoom`, and `combine_below` values to `14` in the `"settings"` block at the bottom of the file before running the command.

```powershell
docker run -it --rm -v "D:\osm-data:/data" ghcr.io/systemed/tilemaker:master --input /data/source/germany-latest.osm.pbf --output /data/generated/my-map.mbtiles --config /data/config-openmaptiles.json --process /data/process-openmaptiles.lua
```

## 2. Running the Server (tileserver-gl)
To view the generated map in your browser:

```powershell
docker run --rm -it -v "D:\osm-data:/data" -p 8080:8080 maptiler/tileserver-gl --config /data/config.json
```
After starting the server, open `http://localhost:8080/` in your browser and select the **Vector** viewing mode.