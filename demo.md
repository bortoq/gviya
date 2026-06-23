# Demo

## Scenario: Art Collection Completeness Report

A user has a local folder with several hundred image files for a single painter. Some files are named clearly, some are inconsistent, and some may be duplicates.

## First CLI Workflow

The user runs a scan command against the local folder.

Gviya then:

- records the local files;
- extracts basic metadata;
- identifies likely artwork candidates from filenames and context;
- imports a reference catalog for the selected artist;
- compares local items against the reference catalog;
- produces a report with present, missing, duplicate, and ambiguous works.

## Review Output

The report shows:

- works confidently present in the local archive;
- works missing from the archive;
- files that appear duplicated;
- files that need manual review because the match is uncertain.

## Organization Plan

The user asks for a cleanup plan.

Gviya produces a dry-run proposal such as:

- rename files to a consistent pattern;
- move items into artist-based or period-based folders;
- keep ambiguous items untouched until confirmed.

## Future Product Path

Later, the same collection data can be opened in a desktop or web interface without changing the underlying scan and comparison model.

## Demo Goal

The first demo should prove one behavior: a local art collection can be scanned and compared against a reference catalog in a way that makes completeness and cleanup immediately visible.
