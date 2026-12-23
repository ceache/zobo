# Zobo Changelog

`zobo` tracks release notes here so `CHANGES.md` remains upstream-bound for
`python-zk/kazoo` merges.

## 3.0.0.dev0 (unreleased)

Preview distribution bootstrapped from `ceache/kazoo` (`next` at `dedf72b`,
ahead of `python-zk/kazoo:master` at `96f0741`).

### Highlights

- Packaged with `hatchling>=1.30.1`, PEP 639 SPDX license expression, and
  PEP 794 `import-names = ["kazoo"]`.
- Includes the sans-I/O dataclass state machine, bounded `FrameDecoder`,
  slotted wire packet dataclasses, transport-agnostic session managers,
  typed `SASLConfig`/`TLSConfig`, unified `KazooTimeoutError`, and immutable
  default ACL tuple constants.
- Includes `kazoo`'s `CHANGES.md` entries for full upstream change history.

### Breaking Changes

- Moved the internal pytest integration harness from `kazoo.testing` and all
  tests from `kazoo/tests` out of `kazoo/` to top-level `tests/` (pytest-only;
  not shipped in the wheel).
