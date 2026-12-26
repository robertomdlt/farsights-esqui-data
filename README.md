# farsights-esqui-data

Estaciones de esquí para la vista en 3D de la app [FarSights](https://robertomdlt.github.io/farsights-legal/). Se sirven a la
app a través de GitHub Pages, desde `https://robertomdlt.github.io/farsights-esqui-data/`.

| Zona | Estaciones | Datos de OpenStreetMap |
|---|---|---|
| España | 37 | 21/12/2026 |
| Andorra | 3 | 21/12/2026 |
| Pirineo francés | 34 | 21/12/2026 |
| Alpes franceses | 119 | 25/12/2026 |
| Suiza, con el Jura | 279 | 25/12/2026 |
| Austria | 261 | 25/12/2026 |
| Alpes italianos | 139 | 25/12/2026 |
| Alpes de Baviera | 64 | 25/12/2026 |
| Eslovenia | 18 | 25/12/2026 |
| Liechtenstein | 2 | 25/12/2026 |

Hasta el 26/12/2026 estaban en [farsights-datos](https://github.com/robertomdlt/farsights-datos), carpeta `ski/v1/`. Allí queda
una copia, sin los Alpes, para las versiones de la app que aún la leen.

## `ski/v1/`

- `index-2.json`: todas las estaciones, con sus cotas, recuentos, web, zona y créditos.
- `index.json`: solo las 193 primeras (España, Andorra y Francia), para las versiones de la app que no están preparadas para
  tantas. No se cambia.
- `<id>.json` (tipo y número de OpenStreetMap, `r2946764`): pistas, remontes, cumbres y servicios. Puntos en metros enteros
  respecto al centro (`x` al este, `y` al norte); las líneas, como diferencias.
- `<id>.png`: relieve cuadrado, de los puntos por lado que dice `relief.size`. R y G, la altura en medios metros; B, qué cubre
  el suelo (1 bosque, 2 agua, 3 edificio, 4 carretera). La primera fila es el sur.
- `<id>.jpg`: imagen de la estación para la lista.

El formato completo y cómo se genera: `docs/pistas-esqui/datos.md` del repositorio de la app.

## Licencias

- Pistas, remontes y servicios: © colaboradores de OpenStreetMap, [ODbL](https://opendatacommons.org/licenses/odbl/). Ver
  https://www.openstreetmap.org/copyright.
- Relieve, reunido por [Mapterhorn](https://mapterhorn.com/attribution): MDT del Instituto Geográfico Nacional (CC BY 4.0
  scne.es) en España, RGE ALTI / LiDAR HD del IGN de Francia (Licence Ouverte 2.0), Copernicus DEM GLO-30 (© DLR, Airbus ·
  UE/ESA) en Andorra y Liechtenstein, swissALTI3D (© swisstopo) en Suiza, DGM (© BEV y Länder, CC BY 4.0) en Austria, TINITALY
  (© INGV y regiones, CC BY 4.0) en Italia, DGM1 (© Bayerische Vermessungsverwaltung, CC BY 4.0) en Baviera y DMR (© ARSO,
  CC BY 4.0) en Eslovenia. Cada estación lleva el suyo en `reliefCredit`, con el del país vecino si asoma a él.
