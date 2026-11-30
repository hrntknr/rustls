# About this fork

This is a fork of rustls with one change: an optional
`impersonate` cargo feature that shapes the client ClientHello to
match Chrome's. The only consumer is cfscraper, which fetches
pages behind an Akamai edge that stalls or rejects ClientHellos
that do not look like a browser's.

The feature adds no dependencies. With the feature disabled, the
crate's public API and wire behavior are the same as the
upstream release it is based on. With it enabled, `ClientConfig`
gains an `impersonate_profile` field. The caller supplies a
`ClientHelloProfile`: plain data describing one browser's
ClientHello -- its signature schemes in order, the raw extensions
to inject (empty, fixed bytes, or a GREASE ECH body), where
GREASE values go, whether a renegotiation_info extension
replaces the renegotiation SCSV, an optional fixed extension
order, and optional padding of the handshake message to 512
bytes. The fork holds only the shaping
mechanism (GREASE value generation, per-connection extension
shuffling with one GREASE extension at a random position, raw
extension encoding, fixed-order encoding, hello padding);
everything that changes between browser versions is profile
data owned by the caller. The cipher suites and key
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

## Operating model

There is one main line. `main` is a sequence of release steps:
each step is one upstream release, taken in as a merge, with the
impersonate patch carried over on top. The current step is
upstream `v/0.23.46` plus the patch commits.

- A new upstream release is a deliberate, separate step. The
  fork does not chase the newest release automatically.
- Every step is tagged `impersonate-<base version>.<patch
  revision>` (for example `impersonate-0.23.46.4`). Tags are
  immutable: once a tag is cut, the commit it points at stays
  reachable and pinnable forever.
- Consumers pin tags, never `main`.
- `main` advances by merges only. Once a step is tagged, its
  history is not rewritten: no rebase, no force-push.

Taking in a new release looks like this: branch from the new
upstream release tag, re-apply the patch commits there, merge
that branch into `main`, resolve any conflicts in the merge,
then cut the next tag from the merge result.

The pre-model branch `impersonate-0.23.46` is kept as history;
its tags (`impersonate-0.23.46.1` to `.3`) remain valid pins.
