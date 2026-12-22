# GeoBIM Soil Zoning

Web app that puts a campus and its subsoil in one 3D view, to support soil zoning at Universidad de Sucre.

- 3D building footprints over satellite imagery (MapLibre)
- Borehole records with a soil profile per study
- Color by bearing capacity, settlement, plasticity or depth
- Inverse distance weighting (IDW) estimates between boreholes, faded by distance
- Section A-B drawn directly on the campus
- Add new soil studies

The initial records are **synthetic demo data**.

## Run

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. An internet connection is needed for the map and the libraries.

## Team

Eng. Rodrigo Hernández (director), Sebastian Martinez (database and app development), Tony Florez (drone and point cloud), Eyleen Mancilla (data analysis and geostatistics).

The user interface is in Spanish.
