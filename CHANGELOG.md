# @commonkads/knowledge-examples

## 3.1.1

### Patch Changes

- Fix ambiguous `unknown` rule in the apple-classification matching instructions: `unknown` now applies only when no attribute was observed, so partial observations (for example only `taste: sweet`) consistently yield `match` or `no-match`.

## 3.1.0

### Minor Changes

- Add apple-classification example knowledge domain for the classification template.

## 3.0.0

### Major Changes

- 2e4c97b: Restructure all example knowledge bases to the CML three-layer layout.

  Each example now uses `knowledge-model.yml` (was `domain.yml`), with knowledge files organized into `domain/`, `inference/`, and `task/` subdirectories. The old flat `domain.yml` and `ontology/` paths no longer exist.
