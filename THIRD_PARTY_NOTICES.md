# Third-party data and libraries

## Natural Earth

The included `public/data/natural-earth.geojson` and derived `src/world.json` use Natural Earth Admin 0 Countries, 1:110m. Natural Earth data is in the public domain and may be used, modified, and redistributed.

Source: https://github.com/nvkelso/natural-earth-vector

Terms: https://www.naturalearthdata.com/about/terms-of-use/

Strategic subdivisions, faction assignments, terrain, resources, and sea routes are game-specific transformations. They do not reproduce a historical political map.

## Libraries

Package versions are pinned in `package-lock.json`; dependency license texts are distributed in their installed package directories. The project uses Vite (MIT), TypeScript (Apache-2.0), tsx (MIT), and polygon-clipping (MIT). Additional development type packages and their dependencies retain their respective licenses.

## Typeface

Noto Sans TC is optionally requested from Google Fonts under the SIL Open Font License. The game falls back to system fonts when it is unavailable.
