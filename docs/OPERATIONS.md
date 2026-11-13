# Operations

Runbook for keeping the data current. For architecture, data pipeline, and render mapping see
[ARCHITECTURE.md](ARCHITECTURE.md).

---

## Updating the Data

The canonical monthly values live in `data/*.json`; the inline arrays in the HTML compositions are
generated from them and never hand-edited. Both series are refreshed together, every time:

- **Temperature:** rebuild `data/global_gistemp.json` completely from the current NASA
  `GLB.Ts+dSST.csv` and set `global_gistemp.retrieved` in `data/meta.json`. Rebuild, don't append:
  GISTEMP revises past months with every release.
- **CO₂:** `node scripts/fetch-co2.mjs --dry-run`, then `node scripts/fetch-co2.mjs`. It rebuilds
  `data/co2_lawdome_mlo.json` from NOAA and sets `co2_lawdome_mlo.retrieved` itself. Mauna Loa
  usually trails GISTEMP by about a month; the interactive version then holds the last CO₂ value
  for the newest temperature month.

Then:

1. `node scripts/sync-data.mjs --check` — confirms there is drift before touching anything.
2. `node scripts/sync-data.mjs` — regenerates the inline arrays in all HTML compositions from
   `data/*.json`. See [ARCHITECTURE.md](ARCHITECTURE.md#single-source-of-truth-scriptssync-datamjs)
   for the schema and sources.
3. `npm test` must pass before committing.

Deployment and media hosting are operator-specific and outside the scope of this repository.

## Further Documentation

- Architecture, data pipeline, render mapping: [ARCHITECTURE.md](ARCHITECTURE.md)
