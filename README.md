Run generating MBTiles from `osm-data/`:
```powershell
docker run -it --rm -v "D:\osm-data:/data" ghcr.io/systemed/tilemaker:master --input /data/source/germany-latest.osm.pbf --output /data/generated/my-map.mbtiles --config /data/config-openmaptiles.json --process /data/process-openmaptiles.lua
```

Run serving MBTiles from `osm-data/`:
```powershell
docker run --rm -it -v "D:\osm-data:/data" -p 8080:8080 maptiler/tileserver-gl --config /data/config.json
```