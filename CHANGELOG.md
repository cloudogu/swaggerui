# Swagger UI Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- [#186] Let Renovate update the download checksum in the Dockerfile together with the Swagger UI version
- [#186] Update Makefiles to v11.5.0

## [v5.36.0-1] - 2026-12-01
### Changed
- [#188] Update Swagger UI to v5.36.0

## [v5.35.0-1] - 2026-11-18
### Changed
- [#183] Update Swagger UI to v5.35.0
- [#183] Update base image to v3.24.4-1

## [v5.34.0-1] - 2026-10-28
### Changed
- [#179] Update Swagger UI to v5.34.0
- [#179] Update base image to v3.24.3-1

## [v5.33.1-1] - 2026-10-05
### Changed
- [#175] Update Swagger UI to v5.33.1

## [v5.33.0-1] - 2026-09-25
### Changed
- [#172] Update Swagger UI to v5.33.0
- [#172] Update base image to v3.24.2-1

## [v5.32.15-1] - 2026-09-10
### Changed
- [#168] Update Swagger UI to v5.32.15
- [#168] Bump base image to v3.24.1-3

## [v5.32.14-1] - 2026-08-31
### Changed
- [#164] Update Swagger UI to v5.32.14

## [v5.32.12-1] - 2026-08-12
### Changed
- [#160] Upgrade Swagger UI to v5.32.12

## [v5.32.11-1] - 2026-08-05
### Changed
- [#158] Upgrade Swagger UI to v5.32.11
- [#158] Update base image to v3.24.1-2

## [v5.32.9-1] - 2026-07-28
### Changed
- [#152] Upgrade Swagger UI to v5.32.9
- [#152] Update base image to v3.24.1-2

## [v5.32.7-1] - 2026-06-23
### Changed
- [#142] Upgrade Swagger UI to v5.32.7
- [#142] Update base image to v3.24.0-1

## [v5.32.6-1] - 2026-06-08
### Changed
- [#136] Upgrade Swagger UI to v5.32.6
- [#136] Update base image to v3.23.4-2

## [v5.32.4-1] - 2026-04-29
### Changed
- [#120] Upgrade Swagger UI to 5.32.4
- [#121] Update base image to 3.23.4-1

### Security
- [#121] Fix [CVE-2026-31789](https://nvd.nist.gov/vuln/detail/CVE-2026-31789)

## [v5.32.2-1] - 2026-04-08
### Changed
- [#90] Upgrade Swagger UI to 5.32.2
- [#90] Update base image to 3.23.3-6

## [v5.31.0-4] - 2026-02-18
### Fixed
- [#88] Upgrade base-image to 3.22.0-7
    - This fixes a bug in doguctl, to not check the local config if volume is not mounted.

## [v5.31.0-3] - 2026-02-13
### Security
- [#86] CVE fixed: [cve-2025-15467](https://avd.aquasec.com/nvd/2025/cve-2025-15467/)

## [v5.31.0-2] - 2026-01-29
### Security
- [#84] fixed [cve-2025-15467](https://avd.aquasec.com/nvd/2025/cve-2025-15467/)

## [v5.31.0-1] - 2026-01-22
### Changed
- [#80] Upgrade Swagger UI to 5.31.0
- [#80] Update base image to 3.22.0-5

## [v5.29.5-1] - 2025-10-20
### Changed
- [#77] Update Swagger UI to 5.29.5

## [v5.29.4-1] - 2025-10-14
### Changed
- [#75] Update Swagger UI to 5.29.4

## [v5.29.1-1] - 2025-09-30
### Changed
- [#73] Update Swagger UI to 5.29.1

## [v5.29.0-1] - 2025-09-10
### Changed
- [#71] Update Swagger UI to 5.29.0

## [v5.28.1-1] - 2025-09-03
### Changed
- [#66] Update Swagger UI to 5.28.1

## [v5.27.1-1] - 2025-08-04
### Changed
- [#64] Update Swagger UI to 5.27.1
- [#64] Update base image to 3.22.0-4

## [v5.26.2-1] - 2025-07-08
### Changed
- [#60] Update Swagger UI to 5.26.2

## [v5.26.0-1] - 2025-07-03
### Changed
- [#58] Update Swagger UI to 5.26.0

## [v5.25.2-1] - 2025-06-18
### Changed
- [#56] Update Swagger UI to 5.25.2
- [#56] Update cypress to 13.17.0
- [#56] Update Base Image to v3.22.0-2
 
## [v5.24.1-1] - 2025-06-16
### Changed
- [#54] Update Swagger UI to 5.24.1

## [v5.22.0-1] - 2025-05-28
### Changed
- [#52] Update Swagger UI to 5.22.0

## [v5.21.0-2] - 2025-04-29
- [#50] Set sensible resource requests and limits

## [v5.21.0-1] - 2025-04-14
- [#48] Update Swagger UI to 5.21.0

## [v5.20.8-1] - 2025-04-11
### Changed
- [#46] Update Makefiles to 9.9.1
- [#46] Update Swagger UI to 5.20.8
- [#46] Update dogu-build-lib to 3.2.0 and ces-build-lib to 4.2.0

## [v5.19.0-1] - 2025-02-26
### Changed
- [#44] Update Makefiles to 9.5.3
- [#44] Update Swagger UI to 5.19.0
- [#44] Update dogu-build-lib to 3.1.0 and ces-build-lib to 4.1.0

## [v5.18.2-4] - 2025-02-12
### Added
- Add missing container config keys to dogu.json

## [v5.18.2-3] - 2025-01-22
### Fixed
- Add Pre-Release Build-Stage

## [v5.18.2-2] - 2025-01-22
### Changed
- [#33] Update Makefiles to 9.5.2
- [#35] Update base image to 3.21.0-1
- [#37] use new Trivy-Class from ces-build-lib instead of dogu-build-lib

## [v5.18.2-1] - 2024-11-19
- Update cypress/included:13.15.2
- Update github.com/cloudogu/ces-build-lib@3.0.0
- Update base image to version 3.20.3-3
- Update Swagger UI to 5.18.2 

## [v5.17.14-1] - 2024-10-18
- dismiss special fork from Swagger UI (#31)
- Update Swagger UI to 5.17.14 (#31)

### Changed
- Update base image to alpine 3.20.3 (#31)

## [v4.9.0-5] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only (#29)

## [v4.9.0-4] - 2024-08-07
### Changed
- Update base image to version 3.20.2-1 (#27)

## [v4.9.0-3] - 2024-06-27
### Changed
- Update base image to Version 3.20.1-2 (#24)

## [v4.9.0-2] - 2023-04-21
### Changed
- Update base image to Version 3.15.8-1 (#22)

### Removed
- curl, wget (#22)

## [v4.9.0-1] - 2022-04-13
### Fixed
- Upgrade zlib to fix [CVE-2018-25032](https://security.alpinelinux.org/vuln/CVE-2018-25032); #13
- Upgrade ssl libraries to 1.1.1n-r0 and fix [CVE-2022-0778](https://security.alpinelinux.org/vuln/CVE-2022-0778)

### Changed
- Update Swagger UI to 4.9.0-1 (#12)
  - This also includes the change that the google fonts are added to repository (#12) 
- Add update-test to jenkinsfile (#12)
- Upgrade base image to 3.15.3-1
- Changes in the CI process
   - Update dogu-build-lib to `v1.6.0`
   - Update zalenium-build-lib to `v2.1.0`
   - Upgrade ces-build-lib to v1.52.0
   - toggle video recording with build parameter (#4)

### Added
- make targets
- configurable swap and memory

## [v3.25.0-2] - 2020-05-26
### Added
- added template for the index page
- added etcd key to set the SwaggerValidator

## [v3.25.0-1] - 2020-04-08
### Added
* add Swagger UI in version 3.25.0
