# Changelog

## [0.3.4](https://github.com/deadnews/rss2tg/compare/v0.3.3...v0.3.4) - 2026-12-24

### Bug fixes

- _(command)_ mark the backlog seen before storing a sub - ([27baa79](https://github.com/deadnews/rss2tg/commit/27baa79de6aba39ae757569f02b3577781938740))

### Refactor

- _(command)_ list every `/sub` flag in one switch - ([e930df0](https://github.com/deadnews/rss2tg/commit/e930df078ed25a3806c2a17e200c3c1c396fbba3))
- _(command)_ load every `/list` scope in one place - ([f5d3e74](https://github.com/deadnews/rss2tg/commit/f5d3e74debc7e9a29e9a892b7ed351e65a609b9d))
- _(format)_ share the tag-closing loop - ([73b68fb](https://github.com/deadnews/rss2tg/commit/73b68fb51e4151c8523c13c3aba01b7e6a364277))
- _(store)_ read subscriptions through one prefix scan - ([e3d4e63](https://github.com/deadnews/rss2tg/commit/e3d4e63e70ac770d28cb8d2d6c299d2ded31eb42))

### Documentation

- correct help and comments that misstate behavior - ([cd679ca](https://github.com/deadnews/rss2tg/commit/cd679ca2b6085c764cbde162e101ab95e9fbb111))

### Testing

- assert delivery target, polling offset and config values - ([2fcfaa6](https://github.com/deadnews/rss2tg/commit/2fcfaa6a17ea694bcc3ec5f2086da46c475df1e2))

### Chores

- _(goreleaser)_ build for windows - ([b75d70a](https://github.com/deadnews/rss2tg/commit/b75d70a486090f43e6abc5bb254fff8cb2bf304f))

## [0.3.3](https://github.com/deadnews/rss2tg/compare/v0.3.2...v0.3.3) - 2026-12-16

### Chores

- _(goreleaser)_ drop the changelog from release notes - ([94b0b7d](https://github.com/deadnews/rss2tg/commit/94b0b7d79c66c4352c702409240618be9b2d65eb))
- _(make)_ run `govulncheck` after updating deps - ([20eed52](https://github.com/deadnews/rss2tg/commit/20eed52701b17f3468a3ed867cd20362910f04d8))
- set `restart: no` on dev services - ([c7e2752](https://github.com/deadnews/rss2tg/commit/c7e2752f17104d4c025476d18411991c35674f6e))

### Dependencies

- update - ([0470079](https://github.com/deadnews/rss2tg/commit/047007936f4a8b559304813377e49db852a25c2c))

## [0.3.2](https://github.com/deadnews/rss2tg/compare/v0.3.1...v0.3.2) - 2026-11-16

### Bug fixes

- _(telegram)_ treat 5xx api errors as transient - ([e1522f3](https://github.com/deadnews/rss2tg/commit/e1522f3663b0f158f3a005f6476e11adf87e68e9))

### Refactor

- _(command)_ parse `/sub` flags into `store.Sub` - ([33675f2](https://github.com/deadnews/rss2tg/commit/33675f285ab02e7711e1a4d591ce0859a5183ae6))
- _(filter)_ match and dedupe terms with `slices` - ([23690ca](https://github.com/deadnews/rss2tg/commit/23690ca2650b7bdd5313416b214068b13e08373d))
- tidy small idioms and log wording - ([58bbc62](https://github.com/deadnews/rss2tg/commit/58bbc62ff9822426c031f9451ed90af37712e54c))

### Styling

- break long lines - ([bc480fb](https://github.com/deadnews/rss2tg/commit/bc480fb65d514a179cb5c2b3a98cf33cc91a4c1c))

### Chores

- _(prek)_ build `golangci-lint` with a prek-managed go - ([f1f96c9](https://github.com/deadnews/rss2tg/commit/f1f96c90b743fd714b100681cd6db5251fe35284))

### Dependencies

- update deps - ([91ac96d](https://github.com/deadnews/rss2tg/commit/91ac96d65b2a3e8fce1d904ef8fc96854298db2b))

## [0.3.1](https://github.com/deadnews/rss2tg/compare/v0.3.0...v0.3.1) - 2026-09-29

### Bug fixes

- _(command)_ cap delivery when `/sub` updates a subscription - ([ac65081](https://github.com/deadnews/rss2tg/commit/ac65081795e8fda24ef4ab6032ed8eff2d22ab00))

### Refactor

- _(command)_ share command syntax between help and usage - ([843ce53](https://github.com/deadnews/rss2tg/commit/843ce538895d3063c14fdd0f4b19be08c8691bf6))
- _(feed)_ use `errors.AsType` for telegram rejections - ([a10539d](https://github.com/deadnews/rss2tg/commit/a10539d05cb40de0ce8c9aed04bf9ac985bde82c))

### Testing

- _(command)_ run manager commands through a helper - ([c134df1](https://github.com/deadnews/rss2tg/commit/c134df1f74707335fff9a366dc307bc796022789))

### Chores

- _(make)_ default `tag` to bumped version - ([fd9eff3](https://github.com/deadnews/rss2tg/commit/fd9eff3f87faaf779cebe002b1a13a40f1635404))

### Dependencies

- update deps - ([92c18b4](https://github.com/deadnews/rss2tg/commit/92c18b45fcbbdd4560c293c8da61a0bcaf111004))

## [0.3.0](https://github.com/deadnews/rss2tg/compare/v0.2.1...v0.3.0) - 2026-08-22

### Features

- _(github)_ add `latest` flag to send only the latest release ([#7](https://github.com/deadnews/rss2tg/issues/7)) - ([d99e827](https://github.com/deadnews/rss2tg/commit/d99e8278759097e34c2c625d328e22ab3aa50726))

### Dependencies

- update to `go:1.27` - ([a13d34c](https://github.com/deadnews/rss2tg/commit/a13d34cae3102791b6c76ab270870927aaa3b62c))

## [0.2.1](https://github.com/deadnews/rss2tg/compare/v0.2.0...v0.2.1) - 2026-08-04

### Bug fixes

- _(format)_ break `<pre>` blocks from surrounding text - ([d3d0682](https://github.com/deadnews/rss2tg/commit/d3d0682248ec5ddf3cf78e71311df19b1c81f819))
- _(format)_ fold `<pre>` into inline `<code>` in quote mode - ([46e394e](https://github.com/deadnews/rss2tg/commit/46e394e340130a41cff5db1e965bac2faed0ec90))
- _(format)_ keep indentation inside `<pre>` blocks - ([39d96ac](https://github.com/deadnews/rss2tg/commit/39d96ac79092c7cc00b9a4374a9951c3b07d1a92))
- _(format)_ close tags the excerpt line limit cuts through - ([7255df5](https://github.com/deadnews/rss2tg/commit/7255df5b6bb3f8219d7a4214b93ae39271476c5c))

### Refactor

- _(command)_ pass the command chat scope as one value - ([f5f7f1f](https://github.com/deadnews/rss2tg/commit/f5f7f1fc1703e7bf1cf2d70992567378710b4069))
- _(command)_ share `resolveFeedURL` between `/sub` and `/unsub` - ([3305889](https://github.com/deadnews/rss2tg/commit/330588922fb9d5619138b56565e57a2e41bd692c))
- _(format)_ sanitize via `x/net/html` tokenizer instead of regexes - ([939e00f](https://github.com/deadnews/rss2tg/commit/939e00f67165456eec7aafedbf49e6c63cfed111))
- _(store)_ scan chat topics with a cursor seek - ([78619cd](https://github.com/deadnews/rss2tg/commit/78619cdaf321acc7c59d025e817dc332fa56b215))

### Performance

- _(store)_ skip the write transaction when nothing to trim - ([78278eb](https://github.com/deadnews/rss2tg/commit/78278ebd650d7ff8940f7257c9e2f3b5d1578571))

### Chores

- _(docker)_ run as a numeric uid - ([9fa1046](https://github.com/deadnews/rss2tg/commit/9fa10467538f2d46e48a0e9e6c46fca78cfa9efa))
- _(make)_ add `alpha` target for pre-release tags - ([5285217](https://github.com/deadnews/rss2tg/commit/5285217a5cc5107b491c1e3f33cdb53532f6f892))

## [0.2.0](https://github.com/deadnews/rss2tg/compare/v0.1.0...v0.2.0) - 2026-07-20

### Features

- _(format)_ add `quote` message format - ([8fb8579](https://github.com/deadnews/rss2tg/commit/8fb8579d303c4baf8ceb3fc914e1ae5d1ec1704d))

### Bug fixes

- _(format)_ separate feed paragraphs with blank lines ([#4](https://github.com/deadnews/rss2tg/issues/4)) - ([cc28753](https://github.com/deadnews/rss2tg/commit/cc287531c24d1cc8e25038b6aa7485b45fae3813))

### Refactor

- _(store)_ unify chat keys to 16-byte `chatID`+`threadID` ([#5](https://github.com/deadnews/rss2tg/issues/5)) - ([4c3d0bd](https://github.com/deadnews/rss2tg/commit/4c3d0bd1d0316350aea9e6a0600100a6c25a4de8))

## [0.1.0](https://github.com/deadnews/rss2tg/commits/v0.1.0) - 2026-07-12

### Features

- postinit ([#2](https://github.com/deadnews/rss2tg/issues/2)) - ([5682ab0](https://github.com/deadnews/rss2tg/commit/5682ab0723c13c25cf64a9a82bbab49fa16cf37a))
- init - ([133d73e](https://github.com/deadnews/rss2tg/commit/133d73e45dce34c99030aef2c6eb2613477187ff))

<!-- generated by git-cliff -->
