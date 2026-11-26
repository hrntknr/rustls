# About this fork

This is a fork of rustls 0.23.46 with one change: an optional
`impersonate` cargo feature that shapes the client ClientHello to
match Chrome's. The only consumer is cfscraper, which fetches
pages behind an Akamai edge that stalls or rejects ClientHellos
that do not look like a browser's.

The feature adds no dependencies. With the feature disabled, the
crate's public API and wire behavior are the same as upstream
0.23.46. With it enabled, `ClientConfig` gains a public
`impersonate_chrome_hello` flag. When the flag is set, the
ClientHello carries GREASE values in the cipher suite list,
supported versions, named groups and key shares, a GREASE
extension at both ends of the extension list with the remaining
extensions shuffled, Chrome's signature schemes in Chrome's
order, raw SCT, ALPS and GREASE ECH extensions, and a
renegotiation_info extension in place of the renegotiation SCSV.
The shaping takes effect only when the configured crypto provider
offers Chrome's cipher suites and key exchange groups;
cfscraper supplies those from its own provider configuration.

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
