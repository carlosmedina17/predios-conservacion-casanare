# Visor de predios de conservación de Casanare

## Qué hay en esta carpeta

- `index.html`: el mapa completo en un solo archivo. Ábrelo con doble clic.
- `descargas/`: los Shapefile (.zip) y el GeoPackage, que son los archivos que bajan los botones del mapa.

## Datos

- **Predios:** 382 predios del catastro rural IGAC (`Capas SIG/Predial_Rural`).
  - Gobernación: 62 predios, 2.790 ha.
  - Alcaldías: 270 predios, 15.462 ha (Aguazul, Chámeza, Maní, Monterrey, Orocué, Sabanalarga, Tauramena y Yopal).
  - Corporinoquia: 50 predios, 3.244 ha.
- **Origen:** son los 325 predios de `Predios_Adquiridos_Identificados` (Informe 11) más 57 de Aguazul. Esos 57 se procesaron con el mismo método: predio del catastro cubierto en 50 % o más por los polígonos de `PREDIOS_AGUAZUL` (CPSP 0340-2025).
- **Pendiente:** Las Brisas y El Cerrito (Aguazul) aparecen en la capa de la Alcaldía y en la de Corporinoquia. Quedaron como Corporinoquia, con una nota, hasta definir la entidad propietaria.
- **Vereda:** se asignó con `Capas SIG/Veredas_Casanare`. Límites: `Capas SIG/Municipios_Casanare`.
- **Capas de referencia en el mapa:** catastro rural IGAC (54.497 predios, viene apagada y se ve al acercarse), veredas y límites municipales. Se prenden y apagan desde el panel.
- **Sistema de referencia:** el SHP y el GPKG vienen en EPSG:9377; el GeoJSON y el KML, en WGS84.

## Cómo publicarlo gratis (GitHub Pages)

1. Crea una cuenta en https://github.com.
2. Pulsa **+** → **New repository**, ponle de nombre `predios-conservacion-casanare`, marca **Public** y pulsa **Create repository**.
3. Pulsa **uploading an existing file** y arrastra `index.html`, `LEEME.md` y la carpeta `descargas`. Luego pulsa **Commit changes**.
4. Ve a **Settings** → **Pages**, elige *Branch* `main` y pulsa **Save**.
5. Espera 1 o 2 minutos y recarga. El link queda así: `https://tuusuario.github.io/predios-conservacion-casanare/`.
