# Imagens de satélite do Monitor de Florestas de Aimorés (MG)

Repositório de imagens do site do Monitor de Florestas, servido pelo GitHub Pages (ARQ-12 da arquitetura do projeto).

- `landsat/<modo>/<ano>.webp`: mosaico Landsat sem nuvens da estação seca (maio a setembro) de cada ano, de 1985 a 2026, recortado pelo limite do IBGE de Aimorés, em Web Mercator (EPSG:3857), com transparência fora do município. `modo` é `natural` (vermelho, verde, azul) ou `falsa` (SWIR1, NIR, vermelho).
- Os limites e os satélites de cada ano ficam no site, em `site/data/satelite/landsat.json`.
- Gerado pelo `etl/s2b_satelite_anual.py` e conferido pelo `etl/s2b_satelite_site.py` do repositório do site.

Landsat 5, 7, 8 e 9 (Coleção 2, nível 2) courtesy of the U.S. Geological Survey. Os dados do Landsat são de domínio público.
