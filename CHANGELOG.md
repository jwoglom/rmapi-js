# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Releases are built in CI end to end. `release.yml` now also runs when a `v*`
  tag is pushed, checks the tag against `package.json`, attaches the packed
  tarball to a GitHub release and deploys the docs. `cut.yml` calls it after
  pushing the version bump, and the release api creates the tag, since a tag
  pushed with the workflow token was rejected and stopped 12.0.2 halfway. npm
  publishing only runs when the repository variable `NPM_PUBLISH` is `true`.

## [12.0.2] - 2026-12-06

### Fixed

- The cli now writes `config.json` and the hash cache atomically, to a unique
  temporary file that is renamed over the target. A plain `writeFile` could
  leave a torn file when a write was interrupted or when several processes
  sharing one config directory persisted the cache at once; a torn cache then
  failed every command with a bare `JSON.parse` error such as
  `Bad control character in string literal`, before any request was made.
- A corrupt hash cache no longer takes the cli down. It is moved aside to
  `<cache>.corrupt` with a warning on stderr and read as empty, so the next
  invocation rebuilds it. Before, even `rmapi cache clear` failed on it.

## [12.0.1] - 2026-07-25

### Fixed

- `Uint8Array#toHex`, `#toBase64` and `Uint8Array.fromHex` are no longer used.
  They are part of the uint8array-base64/hex proposal, implemented in bun and
  node 24+ but not in node 22, which `engines` supports, so on node 22 every
  write failed with `TypeError: (intermediate value).toHex is not a function`.
  Reads never reached those call sites, so an account looked healthy until the
  first upload. Replaced by portable `toHex`/`fromHex`/`toBase64` helpers.
  `fromHex` now rejects odd-length input and non-hex digits instead of letting
  `parseInt`'s `NaN` become a zero byte.

### Added

- A `node-compat` CI job over node 22 and 24 that runs the built cli and
  `scripts/node-compat.mjs`, which imports the built entry points through node's
  ESM resolver and checks the digest, hex and crc32c-base64 paths against known
  vectors. `bun test` cannot catch either of the ways this package has broken on
  node, since bun implements both the missing resolver behavior and the missing
  methods.

## [12.0.0] - 2026-07-25

This is the first release of the fork
[jwoglom/rmapi-js](https://github.com/jwoglom/rmapi-js), published as
`@jwoglom/rmapi-js`.

### Added

- `rmapi`, a full command line client under `src/cli/` that wraps the whole
  library, including the low-level `raw` api. It's installed as both `rmapi` and
  `rmapi-js`, since `rmapi` collides with the Go client `juruen/rmapi`.
- `listItems` takes a second `includeContent` argument, defaulting to true.
  Passing false skips fetching each item's content, which saves a request per
  item but leaves `fileType` and `tags` undefined.
- `mapPool`, an internal bounded-concurrency `Promise.all(items.map(fn))`.
  `listItems` and cache pruning now fan out through a pool of 16 requests
  instead of issuing one request per entry all at once, so listing a large
  account no longer opens thousands of simultaneous connections.

### Changed

- **BREAKING**: `DocumentType.fileType` is now optional. It's read from an
  item's content, so it's undefined for entries listed without content.
- **BREAKING**: the package is now named `@jwoglom/rmapi-js`. `repository` and
  `homepage` point at the fork, and `author` still credits Erik Brinkman.
- the entry type returned by `listItems` is now discriminated on the metadata
  `type` rather than on the shape of the content, which is what makes an absent
  `fileType` unambiguous.
- building no longer requires bun. `prepare` runs `tsc -p tsconfig.build.json`,
  which is all that's needed to produce a working `dist/` (including the cli),
  so the package installs from git or a tarball with only node and npm. bun is
  still used for the tests, the linter, and the minified `unpkg` bundle.
- the release gate (lint, tests with coverage, and the bundle) moved from
  `prepack` to `prepublishOnly`, so installing the package no longer runs the
  test suite.
- `docs/connect` urls in the docs now point at
  `https://my.remarkable.com/device/apps/connect`.

### Fixed

- `crc-32` is imported as `crc-32/crc32c.js` rather than `crc-32/crc32c`. The
  extensionless subpath has no `exports` entry to map it, so node's ESM resolver
  failed to resolve it, which broke node consumers of the published package.
- `tsconfig.build.json` sets `incremental: false`. It inherited
  `incremental: true`, so a stale `tsconfig.build.tsbuildinfo` could make `tsc`
  emit nothing at all after `dist/` had been deleted.

## [11.1.2] - 2026-07-18

## [11.1.1] - 2026-07-18

## [11.1.0] - 2026-07-18

### Added

- document and expose custom zoom options for `putPdf`

## [11.0.0] - 2026-07-05

### Changed

- the package is now published as unbundled ESM behind an `exports` map. the legacy `types`, `main`, and `module` fields are gone.
- minimum node version is now 22.

## [10.2.0] - 2026-07-05

### Added

- entries returned by `listItems` now include `createdTime`.

### Changed

- `putEntries` now takes `readonly RawEntry[]`.
- `pruneCache` now clears properly.
- `constants` is now optional in template content.
- a subtle race condition with rootHash and schemaVersion.

### Removed

- the `syncHost` option, which was unused.

## [10.1.1] - 2026-06-16

### Changed

- `sizeInBytes` is now optional in document content, since the reMarkable cloud omits it for some documents, which previously made `getContent` (and therefore `listItems`) throw.

## [10.1.0] - 2026-06-12

### Changed

- the high-level api now always writes the root index as schema 4, since reMarkable rejects newly written schema 3 root indexes with a 400 "Software must be updated" error.

## [10.0.0] - 2026-05-18

### Changed

- methods now take an id or filename that's necessary for rm header validation, this is a breaking change, but also one that is broken already.

## [9.0.0] - 2025-12-07

### Added

- support for schema 4!!

## [8.5.0] - 2025-11-01

### Added

- new `auth` helper to exchange device tokens for session tokens
- `session` synchronous factory for constructing clients from cached session tokens

## [8.4.0] - 2025-08-17

### Changed

- add `raw.uploadFile` that uses the rm extension api to upload epubs and pdfs
- made `listItems` tolerant of missing `contents`
- due to switching back to the simple api, there's a small breaking change,
  here parent is no longer accepted with the upload api. I chose to break the
  api rather than silently ignore. If this does break, switch to the `put` api
  as its just more powerful, and you were still on version 3.

## [8.3.0] - 2025-06-01

### Changed

- `formatVersion` is now optional on documents and templates

## [8.2.0] - 2025-05-04

### Added

- Convenience high level apis for `pinned`, `updateDocument`, `updateCollection`, and `updateTemplate`.

## [8.1.1] - 2025-05-01

### Changed

- Updated margin fields to be optional

## [8.1.0] - 2025-02-11

### Added

- Support for template files. Thanks @developit!

### Changed

- Errors related to invalid content files will have more detail for the union
  type.

## [8.0.1] - 2025-02-02

### Added

- `main` entry in `package.json` which may help with resolution in node

## [8.0.0] - 2025-01-17

### Modified

- all of the high level api methods are now backed by the low level api methods,
  this now means that they can throw GenerationErrors

## [7.0.0] - 2025-01-09

### Added

- `.raw` namespaced apis for low level access to the remarkable file structure
- new high level apis that wrap these and expose them

### Removed

- the `verify` option as it violated typescript purity, instead users who want
  to bypass verification should either use a lower level api that doesn't verify,
  or use an `Unchecked` method if such a method exists.

### Modified

- changed `UploadEntry` to `SimpleEntry` and changed `docID` in it to just `id`
  to be more consistent with the rest of the api.
- changed `listFiles` to `listItems` to be semantically consistent.

## [6.0.0] - 2024-09-22

### Added

- new high level apis for renaming and moving entries

### Removed

- old broken apis that allowed more fine grained access

## [4.0.0] - 2024-04-03

### Added

- `verify` option to some calls to disable verifying that requests follow the
  expected format. Note that disabling verification will break typescripts
  guarantees, and so it's only recommend if you know what you're doing.

### Modified

- `lastModified` is now optional. This might break some code that replied on it
  to be present.

## [3.1.0] - 2023-12-05

### Added

- `createdTime` to `DocumentType` metadata, and permissive parsing of metadata
  going forward.

## [3.0.0] - 2023-01-03

### Added

- The ability to call `getEntries` without a hash to implicitely fetch the root
  hash.
- `getJson` and `putJson` methods that use stable hashing.

### Changed

- Caching behavior: You can no longer customize the caching behavior with a
  custom `CacheLike` object, but instead specify the maximum size of objects to
  cache. This both cleans up the caching code, and makes it easier to remove
  most redundant calls from higher level interfaces.
- Changed `FetchLike` interfaces to be promises instead of awaitable.

### Removed

- Removed deprecated versions of `create` and `move`.

## [2.3.0] - 2022-12-31

### Added

- the root hash is now cached, with the default option of using the cached
  value instead of making a request for it.

## [2.2.0] - 2022-12-30

### Added

- `create` and `move` apis added for a simple high level interface for adding
  and moving documents.

## [2.1.0] - 2022-12-30

### Added

- `putMetadata` created for adding metadata and to parallel `getMetadata`. It's
  just a thin wrapper around `putText`.
- `putCollection` add to simplify folder creation.

## [2.0.0] - 2022-12-26

### Added

- New default URLs to work with the new api.
- `syncComplete` was readded and working.
- `putPdf` added for uploading pdfs.
- `uploadPdf` and `uploadEpub` added to expose a different upload api.

## [1.1.0] - 2022-10-07

### Removed

- `syncComplete` api was removed as it seems to be no longer supported by
  reMarkable, in favor of auto syncing.

## [1.0.0] - 2022-08-07

### Added

- Initial release

[unreleased]: https://github.com/jwoglom/rmapi-js/compare/v12.0.2...HEAD
[12.0.2]: https://github.com/jwoglom/rmapi-js/compare/v11.1.2...v12.0.2
[11.1.2]: https://github.com/erikbrinkman/rmapi-js/compare/v11.1.1...v11.1.2
[11.1.1]: https://github.com/erikbrinkman/rmapi-js/compare/v11.1.0...v11.1.1
[11.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v11.0.0...v11.1.0
[11.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v10.2.0...v11.0.0
[10.2.0]: https://github.com/erikbrinkman/rmapi-js/compare/v10.1.1...v10.2.0
[10.1.1]: https://github.com/erikbrinkman/rmapi-js/compare/v10.1.0...v10.1.1
[10.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v10.0.0...v10.1.0
[10.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v9.0.0...v10.0.0
[9.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.5.0...v9.0.0
[8.5.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.4.0...v8.5.0
[8.4.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.3.0...v8.4.0
[8.3.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.2.0...v8.3.0
[8.2.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.1.1...v8.2.0
[8.1.1]: https://github.com/erikbrinkman/rmapi-js/compare/v8.1.0...v8.1.1
[8.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v8.0.1...v8.1.0
[8.0.1]: https://github.com/erikbrinkman/rmapi-js/compare/v8.0.0...v8.0.1
[8.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v7.0.0...v8.0.0
[7.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v6.0.0...v7.0.0
[6.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v4.0.0...v6.0.0
[4.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v3.1.0...v4.0.0
[3.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v2.3.0...v3.0.0
[2.3.0]: https://github.com/erikbrinkman/rmapi-js/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/erikbrinkman/rmapi-js/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/erikbrinkman/rmapi-js/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/erikbrinkman/rmapi-js/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/erikbrinkman/rmapi-js/releases/tag/v1.0.0
