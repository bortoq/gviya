# Gviya

Gviya is a universal collection manager for people who want to catalog, verify, complete, and maintain collections across different content types. It starts with art collections first and expands later into books, music, games, demo scene archives, and other collectible domains.

## Simple Description

This is a product for collectors who want more than a list of owned items. Gviya helps the user understand what is already in a local collection, compare it against a chosen reference catalog, find missing works, and organize files consistently.

The first MVP is a CLI for art collections. Future versions can add desktop, web, and integration-based workflows on top of the same collection model.

## Full Description

Most collection tools focus on cataloging what the user already has. They store titles, images, authors, or notes, but they usually stop there. File-focused tools exist too, but they are narrow: one tool for books, another for music, another for TV, another for tagging. Collectors who care about completeness, local files, and repeatable organization often end up stitching several tools together by hand.

Gviya treats collection management as an active process rather than a passive catalog. The product should help a collector scan local files, identify what those files represent, compare the current collection with an external reference source, detect missing pieces, and prepare the collection for long-term maintenance.

The product starts with art collections because the niche is concrete and underserved. A user may want to maintain a complete collection for a painter, movement, museum source, or period. Gviya can help them discover what is missing, keep naming rules consistent, and prepare the collection for later growth into a broader multi-domain manager.

## Product Principle

Collectors should not have to build custom workflows just to keep a collection complete, understandable, and locally organized.

## Market Context

Existing catalog products such as CLZ, Libib, Airtable, Notion, or spreadsheets are useful for inventory, but they do not manage local collection workflows end to end. Domain-specific tools such as Calibre, Sonarr, Radarr, or MusicBrainz Picard can automate parts of file handling, but they are limited to a narrow content type and do not provide a universal model for collections.

Gviya sits between catalog software and file automation: a collector-first product that can understand what the user has, what is missing, and how the collection should be organized.

## Main Use Cases

- A user scans a local folder of artwork images and identifies which works belong to a chosen artist.
- A user compares a local art collection against a reference catalog and gets a report of missing works.
- A user standardizes filenames and folder structure for an artist or movement archive.
- A user imports metadata from a museum or catalog source and enriches local collection records.
- A user prepares a collection report that can later be used by a desktop or web interface.
- A user expands from art into another domain while keeping the same collection model.

## MVP

- CLI commands for scanning local art collection folders.
- Artwork identification from filenames and available metadata.
- Reference catalog import for a selected artist or source.
- Comparison between local items and reference catalog items.
- Missing works report.
- Suggested rename and organization plan for local files.
- Local-first storage for collection data and reports.

## Similar Projects And Difference

- CLZ and Libib provide polished cataloging, but not local file-oriented completeness workflows.
- Notion, Airtable, and spreadsheets are flexible, but they require manual structure and manual checking.
- Calibre, Sonarr, Radarr, and Picard automate parts of domain-specific workflows, but each solves a narrow slice.
- Museum sites and public catalogs expose useful metadata, but they are not collection maintenance tools.

The main difference is that Gviya is designed to help a collector understand collection completeness and maintain local files using one product model that can later span multiple domains.

## Risks

- Artwork metadata may be incomplete, inconsistent, or difficult to match across sources.
- Reference catalogs may change structure or access rules over time.
- False matches can reduce trust if identification is too aggressive.
- A universal product can become vague unless each supported domain has a strong first-class workflow.
- Download or source integration features may introduce legal or policy constraints depending on the source.

## Monetization

- Free local-first CLI for individual collectors.
- Paid desktop or web features for richer browsing, sync, and batch workflows.
- Subscription for advanced metadata enrichment, source integrations, and automation.
- Institutional plans for museums, archives, researchers, or private collection teams.

## Documents

See [roadmap.md](roadmap.md), [architecture.md](architecture.md), [use-cases.md](use-cases.md), and [demo.md](demo.md).
