# SW Gallery for WordPress

Turn photos from your WordPress Media Library into a portfolio, an event album or a travel diary. Choose from **12 responsive layouts**, drag photos into order and preview the result before you publish.

**[Explore all 12 live demos](https://wp-demo.stefanwarnat.de/sw-gallery/)** · **[Download the plugin](https://github.com/sw-wordpress/sw-gallery/releases/latest)** · **[Installation](#install-sw-gallery)** · **[User guide](https://sw-wordpress.github.io/sw-gallery/)**

Free and open source · WordPress 6.4+ · PHP 8.2+ · English and German

**Full WordPress MCP Adapter support.** On WordPress 6.9+, install [MCP Adapter from WordPress.org](https://wordpress.org/plugins/mcp-adapter/) and [choose what your AI assistant can do](pages/ai-assistants.md#access-level), from browsing photos to creating galleries and changing layouts.

| [Justified](https://wp-demo.stefanwarnat.de/sw-gallery/justified/) | [Mosaic](https://wp-demo.stefanwarnat.de/sw-gallery/mosaic/) | [Bubbles](https://wp-demo.stefanwarnat.de/sw-gallery/bubble-layout/) |
| :---: | :---: | :---: |
| [![Travel photos in even rows with widths that follow each photo’s proportions](docs/screenshots/swg-justified.jpg)](https://wp-demo.stefanwarnat.de/sw-gallery/justified/) | [![Travel photos fitted together as rectangular tiles](docs/screenshots/swg-mosaic.jpg)](https://wp-demo.stefanwarnat.de/sw-gallery/mosaic/) | [![Travel photos arranged in circles](docs/screenshots/swg-bubble-layout.jpg)](https://wp-demo.stefanwarnat.de/sw-gallery/bubble-layout/) |

## One gallery, anywhere on your site

- **Update it once.** Add a gallery to several posts or pages with the SW Gallery block or a shortcode. Add new photos in one place and they appear wherever you use that gallery.
- **Keep your originals.** Give the same photo a different caption or alt text in each gallery. Removing a photo from a gallery leaves it in your Media Library.
- **Let visitors explore.** Photos adapt to the available space. Visitors can open a larger view in the lightbox and browse long albums page by page.

![SW Gallery editor in WordPress with 24 draggable photos, gallery details and preview controls](docs/editor.jpg)

### A note from Stefan

I’d love to hear how you use SW Gallery and what would make it better for you. I welcome all feedback and am happy to look into [feature requests and bug reports](https://github.com/sw-wordpress/sw-gallery/issues/new) and review [pull requests](https://github.com/sw-wordpress/sw-gallery/pulls).

## Install SW Gallery

1. Open the [latest release](https://github.com/sw-wordpress/sw-gallery/releases/latest). Under **Assets**, download the plugin ZIP (for example, `sw-gallery-0.9.0.zip`). Skip the **Source code** archives.
2. In WordPress, go to **Plugins → Add New Plugin → Upload Plugin** and select the ZIP.
3. Click **Install Now**, then **Activate Plugin**. Look for **Galleries** in the WordPress menu.

## Publish your first gallery

1. Open **Galleries**, choose **Galleries → New gallery**, enter a title and click **Create gallery**.
2. Choose **Edit images → Add images**, select photos from your Media Library and click **Add to gallery**.
3. Drag the photos into order. Under **Layout & settings**, choose a layout. Check **Preview**, then **Save** and **Publish** the gallery.
4. Insert the **SW Gallery** block in a post or page, select your gallery and publish or update the page. Galleries appear where you embed them and have no separate public page.

Prefer a shortcode? Choose **Copy shortcode** in the gallery list and paste it into a **Shortcode** block. It includes your gallery ID, for example `[sw_gallery id="123"]`.

## Help and documentation

- [Choose a layout](pages/layouts.md) · [Manage photos and captions](pages/galleries.md) · [Embed a gallery](pages/embedding.md)
- [Visibility and passwords](pages/settings-and-access.md) · [Troubleshooting](pages/troubleshooting.md) · [Changelog](https://sw-wordpress.github.io/sw-gallery/Changelog)

The [full guide](pages/index.md) includes unreleased changes. Gallery import, export and cloud storage connections are currently unavailable.

## Technical details

*Open source by Stefan Warnat – free to use, free to change, better together.*

[![Tests](https://github.com/sw-wordpress/sw-gallery/actions/workflows/tests.yml/badge.svg)](https://github.com/sw-wordpress/sw-gallery/actions/workflows/tests.yml)
[![JavaScript](https://github.com/sw-wordpress/sw-gallery/actions/workflows/js.yml/badge.svg)](https://github.com/sw-wordpress/sw-gallery/actions/workflows/js.yml)
[![E2E](https://github.com/sw-wordpress/sw-gallery/actions/workflows/e2e.yml/badge.svg)](https://github.com/sw-wordpress/sw-gallery/actions/workflows/e2e.yml)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777bb4?style=flat-square&logo=php&logoColor=white)
![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b?style=flat-square&logo=wordpress&logoColor=white)
[![License GPL-2.0-or-later](https://img.shields.io/badge/License-GPL--2.0--or--later-blue?style=flat-square)](LICENSE)

PHP 8.2+, WordPress 6.4+, MySQL or MariaDB. Continuous integration tests PHP 8.2, 8.3 and 8.4 with WordPress 6.4, 6.9 and the latest release
(plus MariaDB and MySQL variants; WordPress trunk experimentally), see [docs/development.md](docs/development.md#supported-matrix).
The release ZIP contains the built admin app; no Composer or Node.js is needed on the server.

Installation is manual via GitHub or `wp plugin install sw-gallery-<version>.zip --activate`. The plugin is unavailable on WordPress.org.
Native update offers require a trusted public key and signed releases. See [update operations](docs/GITHUB-UPDATES-BETRIEB.md) and [building releases](docs/release.md).

Multisite stores galleries per site. The block, shortcode and PHP API (`echo swg_render_gallery( 123, array( 'columns' => 4 ) );`) share one renderer and access policy.
WP-CLI commands include `wp swg render` and `wp swg repair`.

### AI assistants via MCP

On WordPress 6.9 or newer, the [WordPress MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) exposes SW Gallery's `sw-gallery/*` abilities through its default MCP server at `/wp-json/mcp/mcp-adapter-default-server`.
An MCP client connects over HTTPS with a WordPress user name and application password. SW Gallery starts with MCP access off. Enable `read` to inspect galleries, or `write` to create and edit them within the user's WordPress permissions.
See the [MCP setup and Masonry example](pages/ai-assistants.md) for configuration and the gallery workflow.

### Extending

Custom layouts, hooks, REST API and theming (`--swg-*` custom properties): [docs/extending.md](docs/extending.md), [docs/hooks.md](docs/hooks.md),
[docs/rest-api.md](docs/rest-api.md). Structure of the code: [docs/architecture.md](docs/architecture.md).

### Development

```bash
composer install && (cd tests/wp && composer install)
composer check                        # version, style, static analysis, unit tests
```
Everything else (WordPress suite with a private database, JavaScript projects, Playwright, ZIP build): [docs/development.md](docs/development.md).
Contribution rules: [CONTRIBUTING.md](CONTRIBUTING.md). [Documentation publishing guide](pages/README.md).

## Security and privacy

Reporting: [SECURITY.md](SECURITY.md); review and threat model: [docs/security.md](docs/security.md).

- **No telemetry.** Gallery images come from your Media Library and admin fonts are bundled. The optional update process contacts GitHub.
- **Cookies:** the plugin sets none. Password protected galleries use WordPress core's password form, which sets core's `wp-postpass_*` cookie.
- **EXIF/GPS metadata stays in the served files** unless you remove it before upload.
- **Private, draft and password protected galleries hide the gallery markup, not the image files:** anybody who knows an upload URL can fetch it.
  There is no right-click, hotlink or download protection.
- **Registered layouts are trusted code.** A layout added through `swg_register_layouts` runs with full PHP rights and must escape its own output.
- **Migration limits.** WordPress export and migration tools move galleries without their images and attachment IDs change on import, so galleries
  do not survive such a migration intact. A gallery export with ID remapping is planned (decision D12 in [docs/decisions.md](docs/decisions.md)).
- Deleting the plugin keeps all data unless the plugin setting **Delete all plugin data when the plugin is deleted** (Galleries > Settings) is on; images are never deleted.
- A suggested privacy policy text is added under **Settings > Privacy > Policy Guide**.

## License

Copyright (C) 2026 Stefan Warnat. GPL-2.0-or-later, see [LICENSE](LICENSE). Bundled third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
