# Componentes de terceros incluidos en la web

La web no carga código de CDN: estas librerías van copiadas en `apps/web/static/vendor/`, con la versión fijada y su licencia junto a los ficheros. Para actualizar una, descarga la versión nueva con npm, cópiala a `vendor/<nombre>-<versión>/` y actualiza las referencias en `index.html` y `mapa.html`, y esta tabla.

| Librería | Versión | Licencia | Ficheros | Uso |
|---|---|---|---|---|
| Apache ECharts | 5.5.1 | Apache-2.0 (`LICENSE`, `NOTICE`) | `vendor/echarts-5.5.1/echarts.min.js` | Gráficas |
| CesiumJS | 1.120.0 | Apache-2.0 (`LICENSE.md`, incluye avisos de sus dependencias) | `vendor/cesium-1.120.0/` (Build/Cesium) | Globo 3D |
| MapLibre GL JS | 5.0.0 | BSD-3-Clause (`LICENSE.txt`) | `vendor/maplibre-gl-5.0.0/` (build CSP y su worker) | Mapa 2D |
| satellite.js | 5.0.0 | MIT (`LICENSE.md`) | `vendor/satellite.js-5.0.0/satellite.min.js` | Propagación SGP4 en el navegador |

**Código propio inspirado en terceros** (no copiado):
- `apps/web/static/js/wind.js` (viento animado) sigue la técnica de [mapbox/webgl-wind](https://github.com/mapbox/webgl-wind), © 2016 Mapbox, licencia ISC: el estado de las partículas en una textura que un shader avanza con la malla de viento. El código es nuevo (WebGL2, texturas float, trazos sin rastro en pantalla y proyecciones de MapLibre y Cesium). Aviso de la licencia ISC: «Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted, provided that the above copyright notice and this permission notice appear in all copies.»

**Siguen siendo externos** (datos, no código):
- El estilo vectorial 2D de OpenFreeMap (`tiles.openfreemap.org`, © OpenStreetMap). Para un 2D sin Internet hará falta PMTiles local (OG-3).
- Los 3D Tiles de Google/Cesium ion, opcionales y solo con tu token.

Las capas raster (satélite, nubes, mapas base) pasan por el proxy de teselas con caché y funcionan sin conexión con lo que ya se haya visto.

**Datos incluidos en el paquete:**
- `plugins/astro/fixtures/de421_extracto_2026_2027.bsp`: extracto (2026–2027) de la efeméride planetaria JPL DE421 de NASA/JPL, obra del Gobierno de EE. UU. y de dominio público. Se usa en los tests y en `dev-replay`. En una instalación normal el addon `astro` descarga la DE421 completa (1900–2050) de `ssd.jpl.nasa.gov`.
- `plugins/meteoalarm/web/zonas_emma_es.json`: las 233 zonas de aviso EMMA_ID de España del fichero `geocodes.json` de MeteoAlarm (EUMETNET), sin cambios en la geometría. Se tomó el 21-10-2026 de la copia que distribuye el paquete `meteoalarm` (MIT, github.com/NiklasJordan/meteoalarm), porque la API de metadatos oficial pide registro. Los [términos de MeteoAlarm](https://www.meteoalarm.org/en/live/page/terms-and-conditions) son equivalentes a CC BY 4.0. Atribución: «EUMETNET – MeteoAlarm» y, en España, AEMET.
- `plugins/city_info/fixtures/commons_valencia_480px.jpg`: miniatura de «Vue sur la ville depuis la Tour du Miguelete», de Nicolas Vollmer, en Wikimedia Commons, con licencia CC BY 2.0 (enlazada desde Wikidata Q8818). Solo se usa en los tests y en `dev-replay`.
- `infrastructure/pages/provincias.geojson`: las 52 provincias de España de Natural Earth (10m admin-1, v5.1.2), de dominio público, simplificadas con `tools/pages_cities.py`. Las usa la portada de la edición Pages.
- `apps/web/static/vendor/cesium-1.120.0/Assets/Textures/NaturalEarthII/`: imagen del mundo Natural Earth II (dominio público) que trae CesiumJS. La portada de Pages usa su nivel 1 (`pages/world/`) como fondo del modo Mundo.
- `infrastructure/pages/ciudades.yaml`: coordenadas de las capitales de provincia y de comunidad tomadas de Wikidata (CC0) con `tools/pages_cities.py`.
- `apps/web/static/pages/icons/`: iconos de la PWA generados a partir del logotipo de Otea (`v2/assets/mark.svg`).
- `apps/web/static/pages/sat/`: recortes de NASA Blue Marble (Shaded Relief + Bathymetry, vía NASA GIBS; dominio público) sobre España y Canarias, fondo satélite estático de la portada de Pages.
