# Changelog

Changes by release, newest first. This file is the project's only changelog and is shipped in the plugin ZIP as `CHANGELOG.md`.

## 1.0.0 — In preparation

### Feature

- **Image presentation:** focal-point cropping, animated hover captions and per-gallery page sizes.
- **AI assistants:** optional MCP gallery tools with configurable access levels and an audit trail; requires WordPress 6.9+, disabled by default.

### Bugs

- **Access protection:** consistent media visibility and permission checks across previews, embeds and gallery changes.
- **Reliable editing:** image settings and text saved together; clearer errors for incompatible database versions.
- **Safer previews:** stricter frame isolation and secure preview tokens.

### Other topics

- **Faster rendering:** persistent gallery cache with a clear storage-backend indicator.
- **Easier use:** compact layout help, improved image labels for assistive technology and searchable guides with screenshots.
- **Release checks:** improved parallel-test isolation and browser acceptance without retries.

### Dependencies

- **Maintenance and security:** updated runtime libraries, development tools and CI actions, including translation-sanitizer fixes.

## 0.9.0 — 2026-11-17

### Feature

- Add verified signed GitHub update offers in the native plugin list when trust and release setup are configured; initial installation remains manual.
- Add Overview, Media Overview, Settings and System Status, gallery usage counts, uploads and adding a media selection to a gallery.
- Preview layout/settings in a sandboxed editor dialog; adjust editor tile size and retain unsaved state when a session expires.
- Add Justified and Masonry layouts, Media Library usage links and confirmation before deleting images used in galleries.
- Add WP-CLI commands `wp swg render` and `wp swg repair`, and layout API version 1 for `swg_register_layouts`.
- Add a signed release process (`make release`) with a reproducible release ZIP, verifier and install smoke test.

### Bugs

- Keep Grid image width/height ratios to avoid layout shifts.
- Prevent item changes on trashed galleries and show dialogs above the WordPress admin menu.

### Other topics

- Support galleries up to 10,000 images; refuse writes after a database-schema downgrade while preserving reads and rendering.
- Respect block-theme content widths for shortcode output and improve RTL/site-timezone display.
- Remove all gallery statuses on opted-in uninstall, without deleting attachments.
- Provide privacy-policy guidance, English/German documentation and reproducible release packages; strengthen input/encoding validation and dependency checks.
- Bound gallery and image settings maps (32 KB, depth 6, 200 keys per level) and hex-escape the inline admin bootstrap data. An independent security review is in [docs/security.md](https://github.com/sw-wordpress/sw-gallery/blob/main/docs/security.md); shipped npm and Composer packages are audited daily and on lockfile changes.

## 0.1.0 — 2026-11-14

### Feature

- Introduce gallery creation/editing, image relations and ordering, local text overrides, role-based access and multisite support.
- Provide the gallery administration app, Grid/Justified/Masonry layouts, lightbox, block, shortcode and PHP embedding.
- Integrate Media Library usage/deletion checks and translated English/German interfaces.
- Add the REST API `swg/v1`, the `swg_register_layouts` and `swg_register_import_providers` extension points, hooks and events, a render cache and WP-CLI commands under `wp swg`.

### Other topics

- Recorded as the first development version, explicitly **not released** in the existing history.
