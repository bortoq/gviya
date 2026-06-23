# Architecture

## Overview

Gviya is a collection management product that starts with art collections and later expands into additional domains. It combines local scanning, item identification, reference catalog import, collection comparison, organization planning, and future UI or integration layers.

## Components

- Collection Scanner: walks local folders and records candidate files with paths, sizes, hashes, and basic media properties.
- Item Identifier: derives likely artwork identity from filenames, folder context, sidecar metadata, and known catalog data.
- Reference Catalog Layer: imports or syncs an external catalog for a chosen artist, source, or collection scope.
- Collection Store: keeps normalized records for local items, reference items, matches, unmatched files, and reports.
- Comparison Engine: compares the local collection against the selected reference catalog and marks present, missing, duplicate, or ambiguous items.
- Organization Planner: proposes filename normalization, folder structure changes, and record cleanup actions.
- Reporting Layer: produces human-readable summaries for completeness, ambiguity, missing works, and proposed file operations.
- Domain Adapter Layer: isolates art-specific logic first and later supports books, music, games, or other collection types behind the same product model.
- Future Interface Layer: exposes the same collection store and reports to desktop, web, or API-driven interfaces.

## Data Flow

1. The user points Gviya at a local collection folder.
2. The collection scanner records local files and basic file metadata.
3. The item identifier generates candidate matches for artworks.
4. The user selects or imports a reference catalog scope such as a specific artist.
5. The reference catalog layer loads normalized source records.
6. The comparison engine matches local items against reference records.
7. The reporting layer produces present, missing, duplicate, and ambiguous results.
8. The organization planner prepares rename or move suggestions for local cleanup.
9. Future interfaces reuse the same stored data rather than rebuilding the logic separately.

## Key Design Rule

The product model should remain stable across collection types even when each domain uses different metadata sources and matching heuristics.

## Trust Rule

Every inferred match, missing-work claim, or rename proposal should be inspectable. The product should prefer clear ambiguity over hidden false certainty.
