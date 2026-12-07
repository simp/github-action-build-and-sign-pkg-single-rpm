# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).


<!--
## [Unreleased]

### Added

### Changed

### Fixed

### Removed
-->

## [2.6.0] - 2026-12-07

### Added

- `upper_bound_recommends` input, which writes the upper bounds (`<`, `<=`)
  of a Puppet module RPM's dependencies as weak `Recommends` instead of
  `Requires`, so a newer dependency no longer blocks installing it. It defaults to `yes` and needs simp-rake-helpers 7.2.0 or
  later at `simp_core_ref_for_building_rpms`; older versions ignore it.

## [2.5.0] - 2026-12-03

### Added

- `gpg_digest_algo` input, which sets the digest algorithm for RPM
  signatures. It defaults to `sha512`; previously `rpmsign` used its own
  default, SHA-256.
- `gpg_public_key_name` input, which names the exported public key file
  (`<name>.pub.asc`). It defaults to `RPM-GPG-KEY-SIMP-UNSTABLE-2`, the name
  previously hard-coded.

### Changed

- The default build image and the signing image are now
  `ghcr.io/simp/simp-el8-build:latest`. The previous default,
  `docker.io/simpproject/simp_build_centos8`, is a retired CentOS 8 image
  last rebuilt in 2023, and the signing image could not be overridden
  through the action's inputs.
- The self-test workflow builds on the EL8, EL9 and EL10 ghcr images instead
  of the retired CentOS 7/8 images.

## [2.4.1] - 2022-11-11

### Changed

* Updated bash and project GHA from [`::set-output` to environment files][env_files]
* Updated project GHA actions to use `checkout@v3` and `ubuntu-latest`

[env_files]: https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/

## [2.4.0] - 2022-02-09

### Added

- New env var `$CONTAINER_EXE` sets container to either `docker` or `podman`
  (default: `docker`)

### Changed

- Only process/copy the top-level `dist/*.rpm` files (only those files are
  signed; this change prevents race between signed & unsigned in repos like
  pkg-r10k)

### Fixed

- Summary of built RPMs is now legible


## [2.3.0] - 2021-12-16

### Added

- RPMs are now built with verbose logging when input `verbose` is `yes`

## [2.2.0] - 2021-07-09

### Added

- RPMs are now built and signed from separate containers
- RPMs can now be built from the EL7 RPM build container


## [2.1.0] - 2021-07-07

### Fixed

- Update simp-rake-helpers to the latest version (with conservative dep
  updates) before building.


## [2.0.0] - 2021-07-01

### Added

- Support and tests for:
  - Non-module asset RPMs (e.g., repos with their own Rakefile and RPM .spec)
  - Multiple RPM files
  - .src.rpm files
  - Public GPG keys for RPM signatures
- New output variables:
  - `rpm_file_paths`
  - `rpm_gpg_files`
  - `rpm_dist_dir`
- Updated README example to reflect ~~`@v1`~~ `@v2` release

### Removed

- Output variables:
  - `rpm_file_path`
  - `rpm_file_basename`


## [1.0.0] - 2021-06-25

Initial release!

### Added

- GitHub action to build and sign an RPM using `pkg:single`
- GitHub repo project (README, Rakefile, etc)
- GHA workflow tests for the GitHub action
- This changelog

[1.0.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/releases/tag/1.0.0
[2.0.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/1.0.0...2.0.0
[2.1.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.0.0...2.1.0
[2.2.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.1.0...2.2.0
[2.3.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.2.0...2.3.0
[2.4.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.3.0...2.4.0
[2.4.1]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.4.0...2.4.1
[2.5.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.4.1...2.5.0
[2.6.0]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.5.0...2.6.0
[Unreleased]: https://github.com/simp/github-action-build-and-sign-pkg-single-rpm/compare/2.6.0...HEAD
