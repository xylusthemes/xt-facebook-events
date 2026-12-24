# XT Event Widget for Social Events

> Display Facebook events on your WordPress site with beautiful, auto-updating event feeds using the Live Feed Builder. No API key required.

[![Release Version](https://img.shields.io/github/v/release/xylusthemes/xt-facebook-events.svg)](https://github.com/xylusthemes/xt-facebook-events/releases/latest)
![WordPress tested up to version](https://img.shields.io/badge/WordPress-v7.2%20tested-success.svg)
[![GPLv2.0 License](https://img.shields.io/github/license/xylusthemes/xt-facebook-events.svg)](https://github.com/xylusthemes/xt-facebook-events/blob/master/LICENSE.txt)

[**🔥 Upgrade to Pro**](https://xylusthemes.com/plugins/xt-facebook-events/) | [**📖 Documentation**](https://docs.xylusthemes.com/docs/facebookevents/) | [**💬 Support**](https://developer.xylusthemes.com/)

## Description

**XT Event Widget for Social Events** is a powerful WordPress plugin for displaying Facebook events on your website. Whether you run a community page, a business, or a studio — this plugin lets you create real-time event feeds in minutes.

🚀 **No Facebook API Key Required!** Our intelligent scraping engine fetches events directly — no app creation, no tokens, no hassle.

### 🎯 Live Feed Builder

Create and manage multiple event feeds with our intuitive visual builder:

* **Event IDs Source** — Paste specific Facebook Event IDs to display selected events
* **iCal URL Source** — Import events from any Facebook iCal/ICS export link
* **Facebook Page Source** — Fetch all events from any public Facebook Page automatically [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)
* **Facebook Group Source** — Fetch all events from any public Facebook Group automatically [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)

### 🎨 Beautiful Layouts

Choose from a variety of responsive layouts:

* **Card Grid** — Modern, responsive grid cards with event images, dates, and venue info
* **List View** — Clean, classic list layout for a traditional event listing
* **Timeline** — Vertical chronological timeline with elegant date markers [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)
* **Compact List** — Maximum event details packed into a space-saving design [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)
* **Minimal Grid** — Sleek, minimalistic grid with subtle hover effects [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)
* **Ticket List** — Specialized layout highlighting ticket info and event dates [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)
* **Masonry** — Dynamic, Pinterest-style staggered grid layout [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)

### ⚙️ Powerful Features

* **Gutenberg Block** — Embed event feeds directly from the WordPress Block Editor
* **Advanced Date Filters** — Show today's, this week's, this month's, upcoming, or custom date range events
* **Hide Online Events** — Filter out virtual/online events from your feed
* **Configurable Pagination** — AJAX load-more or numbered pagination with customizable events per page
* **Smart Caching** — Set your own cache duration (minutes) to balance freshness vs. performance
* **Auto Background Sync** — Events and HQ images are fetched in the background without slowing down your page
* **High-Quality Images** — Automatically fetches full-resolution cover photos for every event
* **Location & Venue Data** — Displays venue name, address, and coordinates scraped from Facebook
* **Organizer Details** — Shows event creator/organizer name with link
* **Responsive Design** — Looks great on desktop, tablet, and mobile
* **Custom CSS** — Add your own CSS per feed for full design control
* **Timezone Selection** — Choose a custom timezone per feed (defaults to UTC) to automatically convert and display event dates and times in your local timezone
* **Shortcode Support** — Use `[xtfepro_live_feed id="FEED_ID"]` anywhere on your site
* **Legacy Widget Support** — Classic WordPress widget for sidebars and footers
* **Legacy Shortcode** — `[wpfb_events page_id="YOUR_PAGE_ID" max_events="10"]` still supported [(Pro)](https://xylusthemes.com/plugins/xt-facebook-events/)

### 🔌 Facebook Embeddable Page Widget

Two easy ways to display Facebook's official embeddable page widget:

* **Shortcode:** `[fb_event_widget page_url="https://www.facebook.com/redbull/" width="340" height="500" hide_cover="false" hide_cta="true" small_header="true"]`
* **WP Widget:** Use the "Facebook Page Event Widget" from the WordPress widget area

### 🔑 Facebook App Authentication (Optional)

For the legacy widget that uses the official Facebook Graph API:

* Connect your Facebook account with one click — no manual app creation needed
* Or create your own Facebook App for full control ([How to create a Facebook App](http://docs.xylusthemes.com/docs/import-facebook-events/creating-facebook-application/))
* Your site must use HTTPS (SSL certificate)

### ⭐ Pro Features

Unlock the full potential with [**XT Facebook Events Pro**](https://xylusthemes.com/plugins/xt-facebook-events/):

* **Facebook Page Source** — Automatically scrape all events from any public Facebook Page
* **Facebook Group Source** — Automatically scrape all events from any public Facebook Group
* **5 Additional Layouts** — Timeline, Compact List, Minimal Grid, Ticket List, and Masonry
* **Legacy Grid Shortcode** — Beautiful responsive event grid via shortcode
* **Gutenberg Block Shortcode** — Enhanced block editor support
* **Activity Logs** — Track all API calls, image fetches, and errors in a detailed log viewer
* **License & Updates** — Automatic updates and priority support
* **Background Pagination** — Silently fetches all event pages in the background for large event lists

## Our Other Plugins

* [WP Bulk Delete](https://wordpress.org/plugins/wp-bulk-delete/) — Delete posts, pages, comments, users, taxonomy terms, and meta fields in bulk using powerful filters and conditions.
* [Easy Events Calendar](https://wordpress.org/plugins/xylus-events-calendar/) — Create and manage events with ease using a simple and powerful WordPress event calendar.
* [WP Event Aggregator](https://wordpress.org/plugins/wp-event-aggregator/) — Import Facebook, Eventbrite, Meetup, iCalendar (ICS), and other event sources into your WordPress Event Calendar.
* [Import Social Events](https://wordpress.org/plugins/import-facebook-events/) — Import Facebook events into your WordPress website or event calendar with beautiful shortcode and widget displays.
* [Import Eventbrite Events](https://wordpress.org/plugins/import-eventbrite-events/) — Import Eventbrite events into your WordPress website or event calendar with shortcode and widget support.
* [Import Meetup Events](https://wordpress.org/plugins/import-meetup-events/) — Import Meetup.com events into your WordPress website effortlessly.
* [Event Schema / Structured Data](https://wordpress.org/plugins/event-schema/) — Automatically generate JSON-LD Event Schema markup for Google Rich Results and improved SEO.
* [WP Smart Import](https://wordpress.org/plugins/wp-smart-import/) — Import CSV files into WordPress posts, pages, and custom post types with advanced mapping options.
* [XT Feed for LinkedIn](https://wordpress.org/plugins/xt-feed-for-linkedin/) — Automatically share WordPress posts to LinkedIn and expand your content reach with one click.

## Changelog

### 2.0.1
* ADDED: Timezone setting per feed (defaults to UTC) to convert and display event dates and times in the selected timezone.
* FIXED: Event start time displaying in UTC instead of the configured timezone in Live Feed templates.

### 2.0.0
* ADDED: Advance Facebook Feed (Widget).
* IMPROVEMENTS: Enhanced security with PHPCS compliance and proper nonce verification.
* IMPROVEMENTS: Redesigned the admin dashboard with a modern and intuitive user interface.

A complete listing of all notable changes to "XT Event Widget for Social Events" is documented in [CHANGELOG.md](https://github.com/xylusthemes/xt-facebook-events/blob/develop/CHANGELOG.md).
