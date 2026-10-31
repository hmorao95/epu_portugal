# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-10-31

### Changed
- Extended the index from 2026-06 to 2026-09: updated `data/raw/num_hits.csv`,
  `data/processed/index.csv`, `data/processed/index.xlsx`, and the coverage end
  dates in `config/sources.csv`. The search query and sources are unchanged.
- `data/processed/index.csv` and `index.xlsx` hold the two standardized series
  only; the unstandardized series are no longer published.

## [1.1.0] - 2026-07-31

### Added
- `CHANGELOG.md` following the Keep a Changelog format.
- `CITATION.cff` with machine-readable citation metadata for the companion paper.
- `config/config.json` documenting the exact boolean search query, languages,
  regions, and reporting interval used to build the index.
- `data/raw/num_hits.csv` with the raw monthly article counts (matching articles
  and total articles) per source.
- `data/processed/index.csv` and `data/processed/index.xlsx` with the computed
  index (four series), now extended through 2026-06.
- `README.md` sections: Economic Intuition, Repository Structure, Reproducing the
  Index (three-stage pipeline), a per-file Data Dictionary, How to Cite, and License.

### Changed
- Reorganized the repository into a `config/` → `data/raw/` → `data/processed/`
  pipeline layout to make index construction reproducible, with `docs/` for
  presentation materials.
- Moved `epuptindex_data.xlsx` to `data/processed/` (frozen dataset published with
  the 2024 paper) and `epupt_annotated.pptx` to `docs/`.
- Updated `config/sources.csv` coverage windows through 2026-06-30.
- Restructured `README.md` to match the layout used across the index repositories
  and reformatted the citation into the standard **Reference** block.
- Relicensed the repository from Apache License 2.0 to
  Creative Commons Attribution 4.0 International (CC BY 4.0), which is the
  appropriate license for data and documentation.

### Fixed
- Typo in the Uncertainty keyword list: `inseguraça` → `insegurança`.
- Corrected the journal volume in the citation from 179 to 178.

## [1.0.0] - 2024-08-01

### Added
- Initial public release accompanying Morão (2024), *An economic policy
  uncertainty index for Portugal*, International Economics,
  https://doi.org/10.1016/j.inteco.2024.100481.
- `epuptindex_data.xlsx` — the EPU index data series.
- `epupt_annotated.pptx` — annotated presentation materials.
- `sources.csv` — media sources with coverage windows and importance weights.
- `README.md` and `LICENSE`.
