# sonar arena — backend B

This branch is the sonar arena candidate B: a Navidrome fork that must implement the frozen sonar contract (`docs/spec/contract/openapi.yaml` in the sonar repository) and pass the same conformance suite as backend A.

## Rules

- Same machine, same fixtures, same `packages/conformance` suite. No B-specific conformance test.
- Timebox: 6 weeks from 2026-11-28 (deadline 2027-01-09). At the deadline the arena stops: conformance result + measurements decide.
- No contract change without a matching change in the sonar contract and conformance suite.

## Milestones

1. **Week 1 — REST skeleton**: `/health`, `/version`, `/openapi.json`, cookie session auth (setup/login/logout/me), CSRF. Conformance checks auth + contract served.
2. **Week 2 — library**: scan/import (reuse Navidrome scanner), artists/albums/tracks/search, persisted tags schema additions, stats. Conformance library checks.
3. **Week 3 — tags engine**: facets, tags, aliases, parents, assertions with provenance, inherited precedence track > album > artist. Conformance tags.
4. **Week 4 — DSL + views**: parser and SQL evaluation, saved views. Conformance query.
5. **Week 5 — playlists**: manual/auto/hybrid, pins/exclusions, resolve, freeze. Conformance playlists.
6. **Week 6 — stream/acquisition/scrobble/import/export + polish**: Range/HEAD/304/416, transcode compatibility, acquisition requests, scrobble outbox, imports, export, Docker. Then full conformance + latency/scan measurements.

## First task

Create a `sonar/` Go package inside the fork that mounts the REST layer on a separate listener, leaving Subsonic endpoints untouched. Do not modify the existing Subsonic API: sonar clients only see `/api/v1/*`.
