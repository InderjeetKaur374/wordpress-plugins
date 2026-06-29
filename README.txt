=== Ace Maintenance Page ===
Contributors: yourname
Tags: maintenance, coming soon, site offline, under construction
Requires at least: 5.9
Tested up to: 6.9
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Put your site in maintenance mode with a branded page, admin preview, and SEO‑safe 503 response.

== Description ==

Ace Maintenance Page is a lightweight and professional plugin that lets you put your WordPress site into maintenance mode with ease. While visitors see a branded maintenance page, administrators can continue working on the site normally. The plugin is designed with SEO best practices in mind, returning a proper 503 status code to search engines during downtime.

**Key highlights:**
- Toggle maintenance mode on/off instantly
- Secure preview mode for admins
- Custom title and description
- Upload a logo with adjustable size and shape
- Background image or background color support (with remove option)
- Exclude specific page slugs from maintenance mode
- Default fallback logo and background included
- Proper CSS/JS loading on both public and admin sides

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/ace-maintenance-page` directory, or install via the WordPress Plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Navigate to **Settings → Ace Maintenance Page** to configure options.
4. Toggle maintenance mode on when you want to display the maintenance page.

== Features ==

* **Enable/Disable Toggle** – Simple switch to turn maintenance mode on or off.
* **Admin Preview** – Preview the maintenance page securely without affecting visitors or SEO.
* **Custom Branding** – Add your own logo, set width/height, and choose circle or square shape.
* **Background Options** – Upload a background image or set a background color. Remove image option included.
* **Exclude Pages** – Keep specific pages accessible by entering their slugs (e.g., `about-us, contact`).
* **SEO Friendly** – Returns HTTP 503 during maintenance, signaling search engines to return later.
* **Asset Loading** – Ensures public and admin CSS/JS load correctly even when maintenance mode is active.
* **Fallback Defaults** – Bundled default logo and background image if none are set.

== Usage ==

- **Enable Maintenance Mode:** Flip the toggle in settings.
- **Preview:** When enabled, a “Preview Maintenance Page” button appears. Click to view the page as visitors would see it.
- **Exclude Pages:** Enter comma-separated slugs of pages you want to remain visible.
- **Branding:** Upload a logo and background image, or set a background color. If both are set, the image takes priority unless removed.

== Frequently Asked Questions ==

= Will search engines index the maintenance page? =
No. The plugin returns a 503 Service Unavailable response, which tells crawlers the site is temporarily down.

= Can I exclude the homepage? =
If your homepage is a static page, add its slug. If it’s a posts index, exclusion may not apply.

= Can I use both background image and color? =
Yes. The image is used if present; otherwise, the color is applied.

== Screenshots ==

1. Settings page with toggle and preview button
2. Maintenance page with custom logo and background
3. Background color option with image removed

== Changelog ==

= 1.0.0 =
* Initial release with toggle, preview, excludes, branding, and reliable asset loading.

== Upgrade Notice ==

= 1.0.0 =
First stable release. Safe to upgrade.

== License ==

This plugin is licensed under the GPLv2 or later.
