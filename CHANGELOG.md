# Changelog

## Unreleased

## v0.2.10 - 2026-12-05

- Rebuild and re-audit all 347 optional QOBLIB / ToQUBO Original QUBO archives
  (`qoblib_toqubo`, `qoblib_toqubo_large`, and `qoblib_toqubo_domain_restricted`)
  from the released `ToQUBO 0.9.0` (canonical reformulation metadata
  `schema_version = 2`), `QUBOPreprocessing 0.2.2`, and
  `PseudoBooleanOptimization 0.3.2` cohort on Julia `1.13.4` (`v0.2.10-data+13-qoblib-toqubo`).
- All 347 Original binary QUBO polynomials remain bit-for-bit identical to
  `v0.2.9-data+12-qoblib-toqubo`, with updated `ToQUBO 0.9.0` producer provenance
  and schema-v2 reformulation-metadata checksums; all three partitions built,
  packed, and passed independent extracted-archive audits without recovery.
- Retain the canonical `v0.2.7-data+10` artifact (9,294 models) for fresh
  default installations.
  [Generated dataset DOI](https://doi.org/10.5281/zenodo.24867474)

## v0.2.9 - 2026-11-21

- Import independently audited QOBLIB / ToQUBO Original QUBOs with exact
  polynomial and source provenance. Give generated continuous-to-integer
  variants distinct opt-in collection identities.
- Stream large Original QUBOs into compact 32-bit coordinate storage and
  verify their canonical polynomial fingerprints on reopening the archive.
- Export audited Originals in QOBLIB QS format and retain the signed objective
  transformation and source provenance.
- Publish 347 audited Original objectives in three lazy, opt-in artifacts.
  The release contains 305 regular integer-domain models, 20 large
  integer-domain models and 22 explicit continuous-to-integer variants.
  [Generated dataset DOI](https://doi.org/10.5281/zenodo.24417375)

## v0.2.8 - 2026-11-11

- Select the uniform `v0.2.7-data+10` corpus: 9,294 unchanged original QUBOs, 620 exact captures and 62 repairs. Preserve the separate historical data+9 snapshot and document its additional histories, proofs, feasible points and annotations.
- Bind all nine release files and the exact native archive to the existing dataset concept and version identifier `10.5281/zenodo.24142757`.
- Provide a verified historical working-copy recipe and complete upstream MQLib license notice. Existing local libraries are preserved on package upgrade.

- Route future preprocessing enrichment through QUBOPreprocessing.jl 0.2.1's
  recorded budgeted schedule with exact integerization and a five-second soft
  preparation target. Retain native Bool/Spin models and append policy settings,
  clocks, stop reasons and certificate/perturbation diagnostics. Published data
  versions retain their original metadata and producing source pins.

## v0.2.7 - 2026-11-05

- Select the published `v0.2.6-data+9` artifact for normal package installs: a
  preserved parent plus 19,052 capture histories, 1,435 capture proof records
  (622 distinct stored QUBOs), and six separately feasible points.
- Bind the five provenance sidecars and distinguish append reproducibility from
  the historical parent's mixed build provenance. Preserve all six selected
  release files at dataset DOI `10.5281/zenodo.23972765` under the existing
  concept `10.5281/zenodo.23027943`.
- Correct the pinned MQLib license evidence link to `LICENSE`.

- Build preprocessing enrichment against QUBOPreprocessing.jl 0.2.0, whose
  integerization is exact by default and whose certificates record any
  perturbation. `index.db` records report `0.2.0` from the next data build;
  the historical flat fields retained in `v0.2.6-data+9` still describe its
  `v0.2.4-data+8` parent (`0.1.5`), separately from the appended measurements.
- Make preprocessing enrichment certify what it records (#99, #100):
  - build workspaces with lossless `integerize_scale = false`;
  - set `strong_certified` / `weak_certified` from `verify_certificate`, or
    from an exact identity check when nothing was reduced;
  - add zero-residual `proven_optimal` records and repairs only for
    certified results;
  - run connected block elimination (introduced with QUBOPreprocessing.jl
    0.1.5; the next builder uses 0.2.0);
  - apply weak submodular cuts in `:weak` mode.

  The next data build will report different census counts.
- Record build provenance in each instance's `metadata.preprocessing.provenance`
  during preprocessing enrichment:
  - QUBOLib commit and dirty flag;
  - pipeline source SHA-256;
  - QUBOPreprocessing.jl version and tree hash;
  - input TSV hashes;
  - per-instance result and coercive-field sources.

  Enrichment now fails on a QUBOPreprocessing.jl version mismatch or on a
  pipeline source that changed after loading (#101).
- Mark `v0.2.4-data+8`'s `build_commit` as not reproducible in `DATASET.toml`,
  check `build_commit` in the release preflight, and require future data
  releases to target the clean commit that built them (#101).

## v0.2.6 - 2026-10-31

- Publish data release `v0.2.4-data+8` (Zenodo `10.5281/zenodo.23839797` under
  concept DOI `10.5281/zenodo.23027943`), expanding the `mqlib` benchmark
  collection to **3,002 instances** across all 18 source families (`100%` of
  `data/standard.csv` `231 / 231` including all `21` `Palubeckis` instances
  `p3000_1`–`p7000_3` plus `2,771` Tier 2 instances across `SteinLib`, `Rudy`,
  `Color02`, `BiqMac`, `ImageSegmentation`, `NetworkX`, `TSP`, `CrossGrid`,
  `Culberson`, `MarketSplit`, `MaxCut`, `Pardalos`, `Fortran`, `SpinGlass`,
  `GlasgowIsomorphism`, and `Dharwadker`), with 246 heuristic
  bitstring solutions and 2,825 value-only heuristic benchmark records across 38
  heuristic solver submissions from `MQLib/MQLib` commit
  `585496274af5abb0849d0d47e135496b4688680b`, and enabling chunked HDF5
  `deflate` compression (`level = 3`) in `src/library/qubotools.jl` (#93, #94, #95, #96).
- Enrich all 9,294 instances across all 7 collections with
  `QUBOPreprocessing.jl` `v0.1.5` reduction metadata (`n_strong`, `m_strong`,
  `n_weak`, `m_weak`) and coercive local-field diagnostics (`coercive_fields`,
  `field_alignment`), solving 343 instances completely to zero residual
  variables (`333` on `mqlib`, `6` on `qoblib`, `3` on `minlplib`, and `1` on
  `qplib`, plus `6` additional strong-mode zero-residual ground states on
  `mqlib` and `QPLIB_5721.qplib` on `qplib`) and certifying 51 repaired solution
  records (`32` on `qoblib`, `16` on `mqlib` across `14` instances, and `3` on
  `minlplib`).
- Add `Format(:mqlib_maxcut)`, `Format(:mqlib_qubo_maxcut)`,
  `Format(:mqlib_qubo)`, `load_mqlib!`, `build_mqlib!`, and `deploy_mqlib!` in
  `scripts/build/sources/mqlib.jl`.

## v0.2.5 - 2026-10-29

- Publish data release `v0.2.4-data+6` (Zenodo `10.5281/zenodo.23757887` under
  concept DOI `10.5281/zenodo.23027943`), applying the `0.5` quadratic scaling
  specification fix and cross-referenced `MINLPLib`/`BiqMac` optimality bounds
  to the 23 `QPLIB` instances (#88, #89), adding the `minlplib` collection of
  29 pure binary unconstrained QUBO instances (`42` solution records) (#88,
  #89), and enriching all 6,292 instances across all 6 collections with
  `QUBOPreprocessing.jl` `v0.1.2` (`integerize_scale = true`) reduction
  metadata (`n_strong`, `m_strong`, `n_weak`, `m_weak`), coercive local-field
  diagnostics (`coercive_fields`, `field_alignment`), 7 exact zero-residual
  ground states, and 31 repaired solution records (#86, #87, #90, #91).
- Publish data release `v0.2.4-data+5` (Zenodo `10.5281/zenodo.23745448` under
  concept DOI `10.5281/zenodo.23027943`), enriching all 6,263 instances with
  certified `QUBOPreprocessing.jl` `v0.1.2` reduction metadata (`n_strong`,
  `m_strong`, `n_weak`, `m_weak`) and adding 5 exact zero-residual ground
  states plus 33 repaired solution records (#85).
- Fix `DBInterface.execute` queries in `src/library/solvers.jl`.
- Pin the data importer to QOBLIB `16a166ee67c24c112551c803aab5394743b815b5`,
  including the merged Parallel ILS submission and later benchmark updates.
- Map canonical portfolio positions to the published QUBO ordering and match
  scientific-notation filenames to the upstream metrics table.
- Stage the next data artifact separately from the selected download for human
  review, and apply the documented Zenodo designated-owner exception.
- Run importer regression tests in CI.

## v0.2.4 - 2026-06-26

### Maintenance

- Expanded `QUBOTools` compatibility to include `0.16`.

## v0.2.3 - 2026-06-24

### Added

- Added schema-backed metadata validation for synthesized Wishart,
  Sherrington-Kirkpatrick, and NAE3SAT instances.

### Maintenance

- Expanded `PseudoBooleanOptimization` compatibility to include `0.3`.
- Expanded `QUBOTools` compatibility to include `0.15`.

## v0.2.2 - 2026-06-23

### Maintenance

- Expanded `QUBOTools` compatibility to include `0.14`.

## v0.2.1 - 2026-06-22

### Fixed

- Fixed mirror data release publishing.

### Maintenance

- Hardened TagBot workflow permissions for package release automation.
- Added release process guardrails, including a static package-release
  preflight script and Registrator release-note template.

## v0.2.0 - 2026-06-18

### Breaking changes

- No intentional API-breaking changes are documented. This is a pre-1.0 minor
  release because QOBLIB provenance, source-model metadata, and solution-record
  schema behavior changed.

### Added / Changed / Maintenance

- Added QOBLIB source-model provenance and source-objective evaluation support.
- Added nullable `source_objective`, `dual_bound`, and `source_feasible`
  fields to solution records, with migration support for existing artifacts.
- Updated QOBLIB documentation for canonical QS/QUBO ingestion and LP-only
  source-class provenance.

## v0.1.3 - 2026-06-03

- Added package and data release maintenance documentation.
- Documented the TagBot SSH deploy-key setup and safe manual recovery path for historical releases.
- Updated README installation and maintenance links for the registered package.
- Added public action/path API entries to the generated documentation.
- Wrapped callback-style `QUBOLib.access` calls in a SQLite savepoint so callback errors roll back transient database changes.

## v0.1.2 - 2026-06-03

- Registered QUBOLib `0.1.2` in General.
- Added dependency maintenance automation through Dependabot.
- Added TagBot automation for Julia package tags and releases.
- Updated GitHub Actions dependencies.
- Expanded compatibility for `JSON` and `QUBOTools`, including JSON-safe planted metadata for synthesized Wishart instances.

## v0.1.1 - 2026-06-03

- Registered QUBOLib `0.1.1` in General.
- Prepared package metadata and tests for the registered release flow.

## v0.1.0 - 2024-10-03

- Initial registered package release.
- Provided the QUBOLib SQLite/HDF5 access layer and artifact-backed benchmark library.
