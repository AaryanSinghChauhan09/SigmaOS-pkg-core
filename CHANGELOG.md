# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `3ba75fa`)
- Add SECURITY.md (2026-12-02, `445f884`)
- Add docs directory (2026-12-02, `2f3eb62`)
- Add CHANGELOG.md (2026-12-02, `0401f3f`)
- Add optional files field to Package for file-ownership checks (2026-11-29, `b53adfd`)
- add info command to pkg-core CLI (2026-11-29, `bd43241`)
- sigma-pkg whatprovides-installed variant (2026-11-28, `ddc0296`)
- sigma-pkg whatprovides (apt-cache whatprovides analogue) (2026-11-28, `194c9f4`)
- sigma-pkg stats command + PackageDb::stats (2026-11-28, `35693ca`)
- sigma-pkg check + rdepends CLI commands (2026-11-28, `cd66127`)
- PackageDb::check — apt-get check analogue (2026-11-28, `82f5e17`)
- PackageDb::rdepends reverse-dependency query (2026-11-28, `5875537`)
- enforce package conflicts during resolve(), add 4 AAA tests (16 total) (2026-11-27, `bc22ba3`)
- add structured logging (log crate) (2026-11-27, `2bc580f`)
- Add orphans query (pacman -Qtd equivalent) (2026-11-26, `fbda655`)

### Fixed

- add shebang and exec bit to tools-sigmaos.sh (2026-11-29, `e3abb13`)
- sigma-pkg search is now case-insensitive (2026-11-28, `728ad7e`)
- clippy manual_contains + fmt in PackageDb::check (2026-11-28, `41ed9c6`)
- install()/remove() keep Package.installed flag in sync (2026-11-28, `9c77b4c`)
- Fix topo_order to emit dependencies before dependents (2026-11-27, `17d9f4d`)

### Changed

- add sigmaos-screenshot recipe pinned to main tip (2026-12-06, `008d0f6`)
- Update COMPONENT.toml with detailed metadata (2026-11-29, `960d5ce`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `b5b2473`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `32e366d`)
- Initial SigmaOS component scaffold: pkg-core (2026-11-22, `a69f511`)
