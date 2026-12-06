=== Checked Lab Recall Feed ===
Contributors: checkedlab
Tags: recalls, product safety, news feed, shortcode, widget
Requires at least: 5.8
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show the latest product recall news from Checked Lab (CPSC and Health Canada notices) with a shortcode or a classic widget.

== Description ==

Checked Lab Recall Feed lists the newest recall news from [Checked Lab](https://www.checkedlab.com/recall-news/), a product-testing and recall-news site based in Winnipeg, Canada. The feed covers notices from the U.S. Consumer Product Safety Commission (CPSC) and Health Canada. Each item links to its page on checkedlab.com, which links to the official notice.

* Shortcode: `[checkedlab_recalls count="5"]`
* Classic widget: "Checked Lab Recalls" (also available in block-based widget areas through the Legacy Widget block)
* Uses WordPress's built-in `fetch_feed()` and caches the feed for one hour
* All output is escaped; item links go to checkedlab.com only
* A small "Recall news by Checked Lab" link is shown under the list
* No tracking, no ads, no affiliate links, no cookies, no settings page

Shortcode options:

* `count` – number of recalls to show, 1 to 20 (default 5)
* `show_date` – `yes` or `no` (default `yes`)

Example: `[checkedlab_recalls count="8" show_date="no"]`

== External services ==

This plugin connects to one external service: the public recall news feed of Checked Lab, operated by Checked Lab, Winnipeg.

* **What is fetched:** the RSS file at `https://www.checkedlab.com/recall-news/feed.xml` (recall headlines, dates and links to checkedlab.com).
* **When:** on your server, when a page, post or widget that shows the recall list is generated and the cached copy is older than one hour. The request is made by your web server, not by your visitors' browsers.
* **What is sent:** a normal HTTP request from your server (so your server's IP address and the WordPress user-agent are visible to checkedlab.com). No visitor data, no site content and no personal information is sent by the plugin.
* **Visitors:** when a visitor clicks a recall link they go to checkedlab.com.
* Checked Lab privacy policy: https://www.checkedlab.com/privacy/

== Installation ==

1. Upload the `checked-lab-recall-feed` folder to `/wp-content/plugins/`, or install the zip from Plugins > Add New.
2. Activate the plugin.
3. Add `[checkedlab_recalls count="5"]` to a post or page (use the Shortcode block), or add the "Checked Lab Recalls" widget under Appearance > Widgets.

== Frequently Asked Questions ==

= Does the plugin collect any data? =

No. The plugin has no tracking, no analytics and no settings stored apart from the widget options you choose.

= How often does it refresh? =

The feed is cached for one hour.

= Can I hide the "Recall news by Checked Lab" link? =

The credit link is part of the output. You can hide it with CSS using the class `checkedlab-recalls__credit` if you prefer.

= What if checkedlab.com is unreachable? =

The plugin shows a short fallback line with a link to checkedlab.com/recalls/ instead of breaking the page.

== Changelog ==

= 1.0.0 =
* First release.

== Upgrade Notice ==

= 1.0.0 =
First release.
