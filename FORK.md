# About this fork

This is a fork of rustls 0.23.46 with one change: an optional
`impersonate` cargo feature that shapes the client ClientHello to
match Chrome's. The only consumer is cfscraper, which fetches
pages behind an Akamai edge that stalls or rejects ClientHellos
that do not look like a browser's.

The feature adds no dependencies. With the feature disabled, the
crate's public API and wire behavior are the same as upstream
0.23.46. With it enabled, `ClientConfig` gains an
`impersonate_profile` field. The caller supplies a
`ClientHelloProfile`: plain data describing one browser's
ClientHello -- its signature schemes in order, the raw extensions
to inject (empty, fixed bytes, or a GREASE ECH body), where
GREASE values go, and whether a renegotiation_info extension
replaces the renegotiation SCSV. The fork holds only the shaping
mechanism (GREASE value generation, per-connection extension
shuffling bracketed by GREASE extensions, raw extension
encoding); everything that changes between browser versions is
profile data owned by the caller. The cipher suites and key
exchange groups a profile assumes must be offered by the
configured crypto provider; cfscraper supplies those, and the
Chrome profile itself, from its own configuration.

Two internal fields on `ClientExtensions` (`grease_extensions`
and `raw_extensions`) exist in both configurations. They stay
inert (empty / `None`) unless the impersonate encoding path runs.
They are not feature-gated because the macro that generates
`ClientExtensions` also generates its `Debug` implementation
from the same field list, and it cannot forward cfg attributes
to individual generated statements.

Branch layout: `impersonate-0.23.46` carries the patch on top of
the upstream `v/0.23.46` tag. Tags on that branch are named
`impersonate-<version>.<n>` and are the pins consumers should
use. To update, rebase the branch onto the new upstream release
tag and cut a new tag.
