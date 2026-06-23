# Roadmap

## Phase 1: Product Definition

- Define the core promise: understand what a collection contains, what is missing, and how it should be organized.
- Define the first domain scope: art collections for a single artist or catalog source.
- Define the local-first data model for files, reference items, matches, and reports.
- Define match confidence levels and ambiguity handling.
- Define boundaries between the universal collection model and art-specific adapters.

## Phase 2: CLI Prototype

- Build commands for scanning a local art collection folder.
- Build import flow for a selected artist or source catalog.
- Build comparison output for present, missing, duplicate, and ambiguous works.
- Build a dry-run rename and organization planner.
- Test whether collectors understand the product as collection maintenance rather than simple cataloging.

## Phase 3: MVP CLI

- Implement stable local collection storage.
- Implement repeatable scan and compare workflows.
- Implement inspectable match records and confidence levels.
- Implement human-readable reports and exportable machine-readable results.
- Implement safe rename planning without destructive default behavior.

## Phase 4: Metadata And Source Integrations

- Add richer metadata import for art sources.
- Add sidecar metadata support.
- Add image fingerprinting or stronger matching heuristics where useful.
- Add source-specific adapters behind a shared catalog interface.
- Add import/export for collection snapshots.

## Phase 5: Product Interfaces

- Add desktop UI for browsing reports and reviewing ambiguous items.
- Add web or local network interface for collection dashboards.
- Add guided review flows for rename approval and missing-item tracking.
- Add saved collection profiles for different artists or domains.

## Phase 6: Universal Expansion

- Add a second domain such as books or music.
- Validate the shared collection model against multiple domain adapters.
- Add optional sync or collaboration features only after the local model is stable.
- Add commercial packaging for advanced workflows, integrations, or institutions.
