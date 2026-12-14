# CHANGELOG


## v1.2.2 (2026-12-14)

### Bug Fixes

- **deps**: Migrated to huggingface-hub 2 and httpx2
  ([`4feec81`](https://github.com/bauer-group/XPD-AIModelManagement/commit/4feec81ab4c106b317ecc1c61399395d6be09194))

### Chores

- **ci**: Removed issue AI summary workflow
  ([`80e2ca7`](https://github.com/bauer-group/XPD-AIModelManagement/commit/80e2ca7f2c75bac8b67bad04053cd01f7a72b33b))

### Continuous Integration

- **dependabot**: Moved the update schedule to Sunday afternoon
  ([`55a1966`](https://github.com/bauer-group/XPD-AIModelManagement/commit/55a1966700b4293c2ea8c7128c28d1d77d08afb0))

### Documentation

- Update README.MD [automated]
  ([`c020924`](https://github.com/bauer-group/XPD-AIModelManagement/commit/c0209249f44153f4bb4002e781ca9d2751839235))


## v1.2.1 (2026-07-27)

### Bug Fixes

- **modelscope**: Fixed a deleted repo reported as a missing file
  ([`fd8ad96`](https://github.com/bauer-group/XPD-AIModelManagement/commit/fd8ad96187f9a2c843617536fb74d5dbe54e4ca9))

### Documentation

- Update README.MD [automated]
  ([`31aeff8`](https://github.com/bauer-group/XPD-AIModelManagement/commit/31aeff8b453919ffcbfbd05ccf11a97f853fa58d))


## v1.2.0 (2026-07-27)

### Documentation

- Update README.MD [automated]
  ([`aefba3c`](https://github.com/bauer-group/XPD-AIModelManagement/commit/aefba3c7b8a5650c52b8d74099592f1fbac25925))

### Features

- **sync**: Added a stale multipart upload sweep
  ([`5489ca0`](https://github.com/bauer-group/XPD-AIModelManagement/commit/5489ca00ccf86ae7b7ded553bc47aae9d5be0aff))


## v1.1.1 (2026-07-27)

### Bug Fixes

- **config**: Fixed MODELSCOPE_API_TOKEN being ignored
  ([`419b222`](https://github.com/bauer-group/XPD-AIModelManagement/commit/419b22243d104bc721fca30ac7e6a40c2119ae44))

### Documentation

- Update README.MD [automated]
  ([`34c35a2`](https://github.com/bauer-group/XPD-AIModelManagement/commit/34c35a2463cb48be988a3091e1c45b43044df064))


## v1.1.0 (2026-07-27)

### Chores

- **ci**: Removed redundant teams notification
  ([`be4c40d`](https://github.com/bauer-group/XPD-AIModelManagement/commit/be4c40d6013157894576270f1654f5e94cfce64c))

### Documentation

- Update README.MD [automated]
  ([`f8471d8`](https://github.com/bauer-group/XPD-AIModelManagement/commit/f8471d8255d3200006e20ab94561191cab5cf6d3))

### Features

- **shutdown**: Added cooperative SIGTERM handling
  ([`7d71ac2`](https://github.com/bauer-group/XPD-AIModelManagement/commit/7d71ac232e719a6e853cd7a8aa2db92f97ca4982))

- **source**: Added ModelScope as a second upstream hub
  ([`b3208c8`](https://github.com/bauer-group/XPD-AIModelManagement/commit/b3208c801a86f0828540815caea86e26e4ca4de0))


## v1.0.3 (2026-07-21)

### Bug Fixes

- **build**: Corrected the interpreter in Make.cmd render-docs
  ([`f9e5510`](https://github.com/bauer-group/XPD-AIModelManagement/commit/f9e5510dbc5bda2e81d26434989d267e9da8a371))

### Chores

- **ci**: Bump actions/setup-python from 6 to 7
  ([`d8cce80`](https://github.com/bauer-group/XPD-AIModelManagement/commit/d8cce8048a8a365c6f1f451f957da69261a2e75e))

### Documentation

- Added the README template the release renders
  ([`55258c0`](https://github.com/bauer-group/XPD-AIModelManagement/commit/55258c069c4a6cf81bccd2e1bbdc2156f893c5ac))

- Rendered SECURITY.MD from a template
  ([`ad899f7`](https://github.com/bauer-group/XPD-AIModelManagement/commit/ad899f7ea42e964328a333d27ba31a2269181097))


## v1.0.2 (2026-07-21)

### Bug Fixes

- **tests**: Stripped ANSI before matching help output
  ([`6dc4520`](https://github.com/bauer-group/XPD-AIModelManagement/commit/6dc452000c42babd6408376daf727abf232a396b))


## v1.0.1 (2026-07-20)

### Bug Fixes

- **tests**: Pinned typer help width via TERMINAL_WIDTH
  ([`9c97555`](https://github.com/bauer-group/XPD-AIModelManagement/commit/9c975557de0b888bfe04655697486ea308ffa215))


## v1.0.0 (2026-07-20)

### Bug Fixes

- **tests**: Pinned console width for CLI assertions
  ([`63eb242`](https://github.com/bauer-group/XPD-AIModelManagement/commit/63eb24271b944e7e5e46c9427cb2a59b7514c730))

### Build System

- **packaging**: Added project skeleton and uv lockfile
  ([`6b1eba6`](https://github.com/bauer-group/XPD-AIModelManagement/commit/6b1eba6a407f2a053ed43015ca114deaa76efd2a))

### Chores

- **ci**: Workflows & config
  ([`0eb65ad`](https://github.com/bauer-group/XPD-AIModelManagement/commit/0eb65ad1e448c8f252e7131bfafff2c78765816e))

### Features

- Added aimm toolkit with hf-backup tool
  ([`fcf6189`](https://github.com/bauer-group/XPD-AIModelManagement/commit/fcf618965df921c1d43251ec19afced68004eacc))


## v0.0.0 (2026-07-20)

- Initial Release
