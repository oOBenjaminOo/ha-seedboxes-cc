# Changelog

User-facing changes are listed by stable version, newest first. For test builds
and their individual notes, see [GitHub Releases](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases).
For future releases, add changes under **Unreleased**, then move them into a
versioned section when the release is published.

## Unreleased

## [2.0.4](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases/tag/v2.0.4) - 2026-12-19

- Restore browser-cookie authentication after the dashboard switched from `seedboxId` to `productId` and stopped embedding disk telemetry in its HTML. Read current disk usage from the authenticated telemetry stream while preserving billing and monthly traffic values from the dashboard.
- Recognize both identifier formats during telemetry discovery, keep existing entities and settings, and reject missing or invalid disk samples instead of reporting an empty disk.
- Add this changelog and link to it from the README.

## [2.0.3](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases/tag/v2.0.3) - 2026-11-28

- Add sensors for the monthly upload quota and the percentage used on limited plans. These values are unavailable when no quota applies.
- Report the actual monthly upload volume separately from the plan quota.
- Update the optional Mushroom dashboard example with side-by-side disk and upload quota gauges, compact volume labels, and a qBittorrent section.

## [2.0.2](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases/tag/v2.0.2) - 2026-11-09

- Add Seedboxes.cc brand icons for Home Assistant and HACS.
- Provide an optional anonymized Mushroom dashboard example with setup instructions in the README.

## [2.0.1](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases/tag/v2.0.1) - 2026-07-31

- Add sensors for the next payment date and price.
- Automatically renew an expired browser session when saved credentials and the provider's login flow allow it.
- Fix the options dialog for the update interval and remove the torrent client sensor.

## [2.0.0](https://github.com/oOBenjaminOo/ha-seedboxes-cc/releases/tag/v2.0.0) - 2026-07-31

- Update authentication and discovery for the Seedboxes.cc dashboard, with a browser session fallback when automatic login is unavailable.
- Migrate compatible existing Home Assistant configuration entries.
- Redact authentication secrets in diagnostics and mask sensitive fields in configuration forms.

