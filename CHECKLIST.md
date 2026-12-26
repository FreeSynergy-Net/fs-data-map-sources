# Checklist: fs-data-map-sources

Idea: the data of the map and tile sources of FreeSynergy, kept apart from all code.

These are the open items for this repo.

- [ ] 26.12. The list of tile and map sources: one record per source of the kind `map-source` (`kinds/map-sources.toml`), each with its `source-licence` record of the observance module; the licence is the SPDX id AS STATED by the source (`unstated` when it states none); the activation needs the permission `change-repositories` and a Person stamp; a source with an unknown or conflicting licence stays inactive.
- [ ] 26.12. Rules for all source records: https only, to the host named on the record; parse limits are data; a source never learns the exact place of a person (tiles are asked by region and cached); the source repository is shown on each imported record.
- [ ] 26.12. `kinds/map-sources.toml` is read by the `parse_entries` of fs-module-repositories; the package that carries it must be signed and installed before a person can add a record of this kind (provenance Ours).
- [ ] 26.12. The format `map-source-list` has no crate yet (the name is data until it exists); tile caching and the peer-to-peer share of tiles are cards of the maps program.

Prepared with the help of an AI assistant (Claude).
