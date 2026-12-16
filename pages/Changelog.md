# Changelog

Changes by release, newest first. Entries under **Unreleased** are not yet published. This file is the project's only changelog and is shipped in the plugin ZIP as `CHANGELOG.md`.

## Unreleased

### Feature

- Set the focal point in image details to keep the subject visible in cropping layouts.
- Show image titles/captions on hover or focus with four animations; set defaults site-wide or per gallery.
- Set **Images per page** per gallery, with a shortcode override when needed.
- Let AI assistants read and edit galleries through the MCP Adapter plugin on WordPress 6.9+, with access off by default and an audit trail for changes. The [MCP guide](ai-assistants.md) covers installing the adapter from WordPress.org and creating a Masonry gallery from the Media Library.
- MCP integration is optional; the plugin keeps supporting WordPress 6.4+ without it.
- Choose the MCP access level in Gallery Settings. Additional levels allow permanent removal with a strict JSON boolean confirmation and administration of display settings and diagnostics.

### Bugs

- Respect media visibility in gallery previews and public embeds, including after attachment or parent changes.
- Bind REST operations to the URL path and save image settings and text changes together.
- Cache public gallery HTML across requests with WordPress transients. System Status shows the storage backend in a single label.
- Prevent native WordPress editing, bulk-edit and lifecycle actions from bypassing the gallery service's permission and revision checks.
- Overview and System Status warn when the database schema is newer than the plugin, and saving gives an actionable error.
- Enforce gallery passwords when reading or copying galleries through the management interfaces.

### Other topics

- The README now shows three live layouts and the editor, highlights full WordPress MCP Adapter support and links to feedback channels.
- Share MCP input schemas and permission checks across gallery tools to keep their behavior consistent.
- Make the browser test suite safe for parallel runs: use unique upload names, isolate site-wide settings and recreate gallery fixtures after cleanup when a worker is reused. The conflict test waits for saving to become available again. PR checks run without retries.
- Add searchable user documentation covering installation, editing, layouts, embedding, permissions, privacy and troubleshooting, with a navigable changelog and genuine demo screenshots of the overview, gallery list and Bubbles frontend.
- The editor preview accepts height reports only from its sandboxed frame, and preview tokens require the browser's secure random generator.
- Update the bundled vue-i18n to 11.5.1 for published translation-sanitizer advisories.
- The changelog lives only in this page; the README links to it and the plugin ZIP ships it as `CHANGELOG.md`.
- Group dependency update proposals by tool family and run them weekly to keep the number of pull requests small.
- Layout-setting explanations are available behind **?** help buttons to keep the sidebar shorter.
- Update npm, Composer and GitHub Actions dependencies in one batch; the item number in image tiles no longer counts as visible text for assistive technology (axe 4.14). TypeScript stays on 5.9 and the admin app's jsdom on 24 until their major upgrades are handled separately.
- The Tests workflow can be started manually, for example to refresh the SonarQube Cloud analysis of `main`.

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
