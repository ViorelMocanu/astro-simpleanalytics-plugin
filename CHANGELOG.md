# Astro Simple Analytics Plugin: Changelog

## [Unreleased]

### Added

- `hashMode` prop on `SimpleAnalytics` (`data-mode="hash"`) to track hash-based routing page views.

### Changed

- **BREAKING:** `astro` is now a peer dependency (`^7.0.0`) instead of an exact dependency, so your site uses its own Astro and no longer gets a second, older copy from the plugin. Sites need Astro 7; on Astro 6 or older, npm stops the install with a peer dependency error.
- Documented that `detect404` needs the component on a custom 404 page, and that `autoEvents` only covers links present on a full page load (not after client-side navigation with `<ClientRouter />`).

### Security

- `getSimpleAnalyticsStats()` and `buildSimpleAnalyticsStatsUrl()` now throw an error when `path` contains a `.` or `..` segment. Before, a path like `/../other-site.com` sent the request, with your API key, for the stats of another website.
- Sites no longer get the plugin's pinned `astro` `7.4.10`, which three moderate Astro advisories affect (fixed in `7.4.14`); with the peer dependency, the Astro version is your site's own.
- Updated the development dependencies and moved the `pnpm` overrides to `pnpm-workspace.yaml`; `pnpm audit` reports no known vulnerabilities in this repository. The plugin no longer brings any dependency of its own into your site.

## [0.5.0] - 2026-11-10

### Added

- Options of the Simple Analytics [embed script v12](https://docs.simpleanalytics.com/script/v12) on `SimpleAnalytics`: `detect404`, `pings` and `referrer`.
- Automated events (outbound links, emails, downloads and phone numbers) on `SimpleAnalytics` with `autoEvents`, `autoEventsCollect`, `autoEventsExtensions`, `autoEventsUseTitle` and `autoEventsFullUrls`.
- `getSimpleAnalyticsStats()` and `buildSimpleAnalyticsStatsUrl()`, server-side helpers for version 6 of the [Stats API](https://docs.simpleanalytics.com/api/stats).
- Documentation for inline events and the `querykeys` metric.

### Changed

- **BREAKING:** Upgraded the `astro` dependency from `7.0.2` to `7.4.10` and raised the minimum supported Node.js version to `>=22.23.4` (the current Astro 7 baseline).

### Security

- Updated all dependencies and replaced the `pnpm` overrides; `pnpm audit` reports no known vulnerabilities.

## [0.4.0] - 2026-06-24

### Changed

- **BREAKING:** Upgraded the `astro` dependency from `5.18.0` to `7.0.2` and raised the minimum supported Node.js version to `>=22.12.0` (the Astro 7 baseline). Node 18 and 20 are no longer supported.

### Fixed

- `SimpleAnalyticsChart` now types its `id`, `style`, and `loadingText` props as optional to match their built-in defaults, so `<SimpleAnalyticsChart />` with no props type-checks cleanly under `astro check`.
- Switched the internal Zod import from `astro:content` to `astro/zod`, as required by Astro 6+ (the `z` re-export from `astro:content` was removed).

### Security

- Added `pnpm` overrides pinning patched versions of transitive dependencies; `pnpm audit` now reports no known vulnerabilities.

## [0.3.22] - 2026-03-09 - 2026-03-09

### Added

## [0.3.21] - 2026-03-08

## [0.3.20] - 2025-06-03

## [0.3.19] - 2025-06-03

## [0.3.18] - 2024-11-15

## [0.3.17] - 2024-09-14

## [0.3.16] - 2024-09-12

## [0.3.15] - 2024-07-15

## [0.3.14] - 2024-07-15

## [0.3.13] - 2024-02-24

## [0.3.12] - 2024-02-13

## [0.3.11] - 2024-01-23

## [0.3.10] - 2024-01-22

## [0.3.9] - 2024-01-22

## [0.3.8] - 2024-01-01

## [0.3.7] - 2023-11-14

## [0.3.6] - 2023-11-14

## [0.3.5] - 2023-11-08

## [0.3.4] - 2023-11-02

## [0.3.3] - 2023-10-30

## [0.3.2] - 2023-10-30

## [0.3.1] - 2023-10-30

## [0.3.0] - 2023-10-30

## [0.2.0] - 2023-10-28

## [0.1.4] - 2023-10-25

## [0.1.3] - 2023-10-25

## [0.1.2] - 2023-10-25

## [0.1.1] - 2023-10-25

## [0.1.0] - 2023-10-25

## [0.0.1] - 2023-10-25

### Added

[0.0.1]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/commit/5c55c637d837f31694d4da7fdcf32fe8d53224c6
[0.1.0]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.1.0
[0.1.1]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.1.1
[0.1.2]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.1.2
[0.1.3]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.1.3
[0.1.4]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.1.4
[0.2.0]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.2.0
[0.3.0]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.0
[0.3.1]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.1
[0.3.2]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.2
[0.3.3]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.3
[0.3.4]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.4
[0.3.5]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.5
[0.3.6]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.6
[0.3.7]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.7
[0.3.8]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.8
[0.3.9]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.9
[0.3.10]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.10
[0.3.11]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.11
[0.3.12]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.12
[0.3.13]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.13
[0.3.14]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.14
[0.3.15]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.15
[0.3.16]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.16
[0.3.17]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.17
[0.3.18]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.18
[0.3.19]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.19
[0.3.20]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.20
[0.5.0]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/compare/v0.3.22...v0.4.0
[0.3.22]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/compare/v0.3.21...v0.3.22
[0.3.21]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/releases/tag/v0.3.21
[Unreleased]: https://github.com/ViorelMocanu/astro-simpleanalytics-plugin/compare/v0.5.0...main
