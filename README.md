# FlyPredictome cluster structures — part 2

Overflow host for the FlyPredictome higher-order complex bundles. GitHub Pages advises keeping a published
site under ~1 GB; the catalogue outgrew that, so the collection is split across two repositories.

- **The manifest lives in part 1** and is the single entry point:
  https://flyark.github.io/FlyPredictome-cluster-structures/cluster_available.json
  Every entry carries an absolute `url`, so which repository holds a bundle is transparent to any consumer.
- This repository holds the bundles added on 2026-07-25 (the full-database sweep and the FPR-5% relaxation).
  Bundles published earlier stayed in part 1 so that existing links keep working.
- Bundle format is identical to part 1: `<label>.zip` = 5 AF3 models (plain `.cif`), one PAE image per model,
  a scrubbed `lis.csv` of per-pair interface scores, and `manifest.json`.

Served with CORS `*`, so LIVIA fetches bundles directly with no proxy.
