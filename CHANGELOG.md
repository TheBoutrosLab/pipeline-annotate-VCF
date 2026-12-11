# Changelog

All notable changes to the annotate-VCF pipeline.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.0] - 2026-12-11

### Added

- Add VEP VCF output and options to toggle custom GTF annotation, output restrictions and extra VEP options

## [2.1.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [2.1.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [2.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [1.1.2] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [1.1.1] - 2026-10-05

### Changed

- Update module submodule with compatible CRAM validation

## [1.1.0] - 2026-09-18

### Changed

- Call SnpEff and SnpSift JARs directly rather than with wrapper

## [1.0.0] - 2026-09-16

### Added

- Add `Funcotator`
- Add `SnpEff`
- Add `VEP`

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/releases/tag/v1.0.0
[1.1.0]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v1.0.0...v1.1.0
[1.1.1]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v1.1.0...v1.1.1
[1.1.2]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v1.1.1...v1.1.2
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v1.1.2...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v2.0.0...v2.1.0
[2.1.1]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v2.1.0...v2.1.1
[2.2.0]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v2.1.1...v2.2.0
[unreleased]: https://github.com/TheBoutrosLab/pipeline-annotate-VCF/compare/v2.2.0...HEAD
