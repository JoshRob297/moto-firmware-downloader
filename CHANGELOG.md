# Changelog

All notable changes to MFD are recorded here. Versions follow semver and each entry links to the GitHub release, which carries the full notes and assets.

## v1.3.4 - 2026-10-16

- Patch release after the 1.3.x packaging work. See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.3.4).

## v1.3.3 - 2026-10-15

- Patch release on the 1.3.x line. See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.3.3).

## v1.3.2 - 2026-10-15

- Patch release on the 1.3.x line. See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.3.2).

## v1.3.1 - 2026-10-15

- Login probe reports the endpoint, verbatim response, raw body and proxy state.
- Browser launch on Windows no longer truncates OAuth URLs at the first `&`.
- `mfd --help` and `mfd --version` flags.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.3.1).

## v1.3.0 - 2026-10-15

- Distribution moves to GitHub exclusively: no npm registry in the supply chain.
- Every release ships the exact `mfd-cli.mjs` artifact next to the installers.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.3.0).

## v1.2.5 - 2026-10-15

- Connectivity doctor (`mfd doctor`): isolates DNS, TCP/TLS, proxy and HTTP layers.
- Real transport error codes instead of `fetch failed`, with automatic retry of transient faults.
- Proxy support through `HTTPS_PROXY`.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.2.5).

## v1.2.4 - 2026-09-14

- Interactive authentication retry loop and detailed backend diagnostics.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.2.4).

## v1.2.3 - 2026-09-13

- Support for 32-character LMSA session tokens and `softwarefix://` URIs.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.2.3).

## v1.2.2 - 2026-09-12

- Strict JWT validation and live backend probe.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.2.2).

## v1.2.1 - 2026-09-07

- Interactive wizard, automatic OAuth code resolution and parallel downloader.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.2.1).

## v1.1.0 - 2026-08-29

- Direct downloads and RSA bypass hardening.
- See the [release](https://github.com/JoshRob297/moto-firmware-downloader/releases/tag/v1.1.0).

## Earlier

- Versions `<= 1.2.4` remain on the npm registry as frozen artifacts. They are unmaintained and do not match the current codebase.
- Versions before v1.1.0 were not published as GitHub releases.
