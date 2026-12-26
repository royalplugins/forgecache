<div align="center">

# ForgeCache

**A WordPress cache plugin that speeds up slow pages with page caching, script control, WebP images and CDN purging.**

[Website](https://royalplugins.com/forgecache/) · [Features](https://royalplugins.com/forgecache/features/) · [Pricing](https://royalplugins.com/forgecache/pricing/) · [Docs](https://royalplugins.com/support/forgecache/)

</div>

---

A slow WordPress site loses visitors, and Core Web Vitals warnings rarely say which plugin is to blame. ForgeCache serves saved copies of your pages before WordPress loads, slims down scripts and images, and shows which files each page loads, so you can fix the cause.

## Contents

- [Serve pages without rebuilding them for every visitor](#serve-pages-without-rebuilding-them-for-every-visitor)
- [Publish changes without clearing the cache by hand](#publish-changes-without-clearing-the-cache-by-hand)
- [Find the plugin that slows a page down](#find-the-plugin-that-slows-a-page-down)
- [Fix render-blocking CSS, JavaScript and fonts](#fix-render-blocking-css-javascript-and-fonts)
- [Make image-heavy pages lighter](#make-image-heavy-pages-lighter)
- [Take load off your server and database](#take-load-off-your-server-and-database)
- [Keep your CDN in step with your site](#keep-your-cdn-in-step-with-your-site)
- [See how fast your site is for real visitors](#see-how-fast-your-site-is-for-real-visitors)
- [Give AI agents a clean markdown copy of your pages](#give-ai-agents-a-clean-markdown-copy-of-your-pages)
- [Show clients what their care plan pays for](#show-clients-what-their-care-plan-pays-for)
- [What each plan includes](#what-each-plan-includes)
- [Works with](#works-with)
- [For developers](#for-developers)
- [Use it with an AI agent](#use-it-with-an-ai-agent)
- [Getting started](#getting-started)
- [Privacy and data](#privacy-and-data)
- [Questions](#questions)
- [Get ForgeCache](#get-forgecache)

## At a glance

| Area | What you get | On from the start |
| --- | --- | --- |
| Page cache | Saved pages, sitemap warming, automatic refresh after edits | Yes |
| Scripts and styles | Minification and deferred JavaScript | Yes |
| Delayed JavaScript, critical CSS | Extra control over what blocks a page | No, you choose |
| Page Optimizer | Per-page control of each script and stylesheet | Ready to use |
| Images | WebP copies, lazy loading, priority for the main image | Yes |
| Fonts | Google Fonts served from your own site | Yes |
| Browser cache and compression | Long-lived static files and GZIP | Yes |
| Object cache | Redis, Valkey or Memcached | No, needs a cache server |
| CDN | Cloudflare and BunnyCDN purging, custom CDN addresses | No, needs your account |
| Database cleanup | Weekly or on demand | No |
| Real-visitor metrics | LCP, INP, CLS and TTFB | No |
| Agent Tier (beta) | Markdown pages and `llms.txt` for AI agents | No |

## Serve pages without rebuilding them for every visitor

Without a cache, WordPress builds each page from scratch on every visit. ForgeCache saves the finished page and sends that copy before WordPress starts.

- **You set how long pages last.** The default is one hour. Browsers check for a fresh copy on every visit, while a CDN can keep the page for the time it has left.
- **Campaign links use the same copy.** Common tracking parameters such as `utm_source` don't create a new page each time, and you can add your own parameters to ignore.
- **Disk use stays under control.** The cache holds up to 20,000 files by default, and expired files are cleared every hour.
- **CDNs can bridge the gap.** An optional stale-while-revalidate window lets a CDN show the last copy while it collects a new one.

### Pages warmed before anyone asks for them

The first visitor after a cache clear normally gets the slow version. ForgeCache reads your sitemap and loads pages in the background every hour, up to 50 at a time. It remembers its place between runs and covers up to 5,000 pages in one pass.

### What is never cached

A cache must never show one customer's page to another, so these are left out automatically:

| Left out | Examples |
| --- | --- |
| People with their own view | Logged-in users, recent commenters, shoppers with a cart |
| Store pages | WooCommerce cart, checkout and account, including custom addresses |
| Private or temporary pages | Password-protected posts, search results, 404 pages, feeds |
| Pages that opt out | Pages that set cookies or ask not to be cached |
| Editing screens | Page builder editors and the Customizer |

You can add your own rules by page address, cookie name or browser type. If a plugin starts a PHP session that keeps pages out of the cache, ForgeCache shows a notice.

### A separate copy for phones

Most themes send the same page to every device. If yours prints different HTML on phones, turn on the [mobile cache](https://royalplugins.com/support/forgecache/mobile-cache/). Phones and tablets then get their own copy, and warming builds both. It's off by default.

## Publish changes without clearing the cache by hand

An edit that doesn't show up looks like a broken site. ForgeCache works out which pages an edit touches and refreshes those.

| When you | ForgeCache refreshes |
| --- | --- |
| Save or publish a post | The post, home page, blog page and post type archive, plus its category, tag, author and date archives |
| Unpublish, trash or move a post | The old address and the pages that listed it |
| Approve a comment | The post it belongs to |
| Edit a category or tag | Its archive and parent archives |
| Change menus, widgets, templates, synced patterns or the Customizer | The whole site |
| Switch theme, or update plugins, themes, translations or WordPress | The whole site |

To start fresh, use the Clear Cache button in the admin bar.

## Find the plugin that slows a page down

A contact form or slider often loads its files on pages that don't use it. The Page Optimizer scans any address on your site and lists each script and stylesheet with the plugin or theme it came from, its size, and the files that depend on it.

Quick scan buttons cover the home page, latest post, shop and checkout. For each file you then choose:

| File type | Choices |
| --- | --- |
| Scripts | Load normally, defer, delay until the visitor interacts, or disable |
| Stylesheets | Load normally, load without blocking the page, or disable |

Each choice can apply to a single page, to every page of one post type, or to the whole site. See the [Page Optimizer guide](https://royalplugins.com/support/forgecache/page-optimizer/).

## Fix render-blocking CSS, JavaScript and fonts

The browser waits for render-blocking files before showing anything. These settings shorten that wait across the whole site.

### JavaScript

- **Defer** lets the page appear before scripts run, and keeps scripts in the right order. jQuery, WordPress core scripts and Elementor's scripts load as usual.
- **Delay** holds scripts until the visitor scrolls, moves the mouse, taps or presses a key. Cookie consent banners and accessibility widgets keep running, and scripts held back by a consent tool stay held back. It's off by default.

### CSS and HTML

- **Minification** removes spare characters from HTML, inline CSS and inline JavaScript.
- **Critical CSS** puts the styles for the top of the page first and loads other stylesheets without blocking. You paste in the CSS, and can list stylesheets that should load normally.

### Fonts

- **Google Fonts from your own site.** ForgeCache downloads the fonts in the background, refreshes them about once a week, and clears out unused copies.
- **Visible text while fonts load.** Optional font display swap shows a fallback font first.
- **Font preloading.** List up to five font files that the browser should fetch early.

## Make image-heavy pages lighter

Images are often the heaviest part of a page.

- **WebP copies.** JPEG and PNG images get a WebP copy of every size when you upload or edit them. Your originals are kept.
- **Your existing library too.** A bulk converter on the Media tab works through older images, and you can stop it at any time.
- **Leftover cleanup.** A finder lists WebP copies whose original image is gone. Copies you remove are held for 30 days before they're deleted.
- **Lazy loading.** Images and iframes further down load as the visitor reaches them. The first three content images load right away.
- **Lighter YouTube embeds.** The player loads only when the visitor scrolls near it.
- **Priority for the main image.** The featured image is preloaded in the size the page shows, which helps Largest Contentful Paint.
- **Less layout shift.** Missing width and height values are filled in.

### Faster second clicks

When a visitor hovers over or touches a link on your site, ForgeCache starts loading that page. It skips logout, cart and download links. Browsers keep static files for up to a year, and GZIP compression shrinks what the server sends.

## Take load off your server and database

Your admin area, your shop and logged-in members still need the database.

### Object cache

An object cache keeps the results of database queries in memory. ForgeCache tests the connection to Redis, Valkey or Memcached before switching it on. If the cache server goes down, your site keeps running and you see a notice and a Site Health warning. Several sites can share one server with their data kept apart.

### Database cleanup

Run it once with a progress bar, or let it run weekly. It removes:

- old post revisions beyond the limit set in WordPress
- auto-drafts more than a week old
- trash past WordPress's own trash period
- spam comments more than 15 days old
- expired temporary data and records left behind by deleted content

It also optimizes the tables. Take a backup first.

### Unused WordPress features

Each has its own switch, and all are off until you choose them:

| Switch | Turn it on if |
| --- | --- |
| Emoji script | You're happy with the visitor's built-in emoji |
| Embeds | You don't need other sites to embed your posts |
| Dashicons for visitors | Your theme doesn't use WordPress admin icons |
| jQuery Migrate | No older plugin needs it |
| XML-RPC | You don't use Jetpack or the WordPress mobile app |
| Feed links | You don't offer RSS |

### Background requests, REST API and WooCommerce

- **Heartbeat control** slows down or stops WordPress's repeated background requests, set separately for the dashboard, editor and front end. Intervals run from 15 to 300 seconds.
- **REST API caching** saves public responses and refreshes them when content changes. Carts, checkout, orders, products, customers and users are left out.
- **WooCommerce** pages skip two extras: cart refresh requests on shop, category and tag pages, and the password strength script at checkout.

## Keep your CDN in step with your site

A CDN can keep showing yesterday's page after you edit it. Connect yours and ForgeCache clears both copies.

| CDN | What you need | Test connection | Automatic purge |
| --- | --- | --- | --- |
| [Cloudflare](https://royalplugins.com/support/forgecache/connecting-cloudflare/) | A scoped API token and zone ID | Yes | Yes |
| [BunnyCDN](https://royalplugins.com/support/forgecache/connecting-bunnycdn/) | An API key and pull zone ID | Yes | Yes |
| Another CDN, such as KeyCDN or CloudFront | Your CDN address | No | No |

With a CDN address entered, images, stylesheets, scripts and fonts load from it. Small edits purge only the pages affected, and larger changes clear the whole zone. You can also purge by hand.

## See how fast your site is for real visitors

A lab test measures one page on one connection. ForgeCache can collect Largest Contentful Paint, Interaction to Next Paint, Cumulative Layout Shift and Time to First Byte from the people who visit.

The dashboard shows an overall score for the last seven days and lists your slowest pages. It covers up to 100 pages with 100 samples each.

## Give AI agents a clean markdown copy of your pages

AI assistants have to read past menus and scripts to find your content. The Agent Tier, currently in beta, gives them a simpler version. It's off by default.

- **A separate cached copy** goes to more than 20 known AI crawlers and assistants, including those from OpenAI, Anthropic, Perplexity, Google, Meta, Amazon and Mistral.
- **Markdown pages** contain the main content without scripts, menus, sidebars or footers. Each opens with the title, author, dates, featured image, categories and tags. Agents can ask for one by adding `?format=markdown` to an address.
- **An `llms.txt` file** lists your main content, with up to 50 pages and 100 posts by default. You choose the content types and can leave out single items.
- **An optional `llms-full.txt`** includes the full text of up to 20 items by default.
- **Your SEO settings are respected.** Content set to noindex in SEObolt, Yoast SEO, Rank Math, SEOPress or All in One SEO is left out. The markdown pages and `llms.txt` switch off while your site asks search engines to stay away.
- **A 24-hour traffic view** shows what share of visits came from AI agents and how often they got a cached copy.

If Elementor or SEObolt also offers these files, you pick which one answers. To decide which AI bots reach your site at all, add our free [Royal AI Firewall](https://royalplugins.com/royal-ai-firewall/). Bots it blocks never get a cached page.

## Show clients what their care plan pays for

On the Agency plan, ForgeCache can email each client a summary every Monday or on the first of the month.

| In the report | What it shows |
| --- | --- |
| Core Web Vitals | Ratings from real visitors over the last seven days |
| Page cache | Pages cached, hit rate, data served and estimated server time saved |
| Images | Share of images with a WebP copy, and space saved |
| Database | What the cleanups removed |

Add your logo and an intro note, preview it, and send yourself a test. Up to 10 people can each get their own copy. Core Web Vitals need real-visitor metrics turned on.

**White label**, also on Agency, puts your name, description, website and menu icon on the plugin. You can hide Royal Plugins links, limit the settings to one administrator, and keep the plugin's name out of cached pages. See the [white label guide](https://royalplugins.com/support/forgecache/white-label/).

## What each plan includes

| | Pro | Business | Agency |
| --- | --- | --- | --- |
| Sites | 1 | 5 | 100 |
| Every speed feature, including object cache, CDN, real-visitor metrics and Agent Tier | Yes | Yes | Yes |
| Client reports | No | No | Yes |
| White label | No | No | Yes |
| Support | Email | Email | Priority email |

## Works with

| Category | Supported |
| --- | --- |
| Page builders | Elementor, Divi, WPBakery, Beaver Builder, Brizy, Oxygen, Thrive Architect. Optimization pauses while you edit. |
| Stores | WooCommerce, Easy Digital Downloads |
| Web servers | Apache, LiteSpeed, nginx |
| Hosts with their own page cache | Kinsta, WP Engine, Pressable, Pantheon, SiteGround, Cloudways, Flywheel, GoDaddy Managed WordPress, SpinupWP |
| Multisite | Each site has its own cache |

Where the host already caches pages, ForgeCache suggests leaving that job to the host and using everything else.

## For developers

See the full guide to [WP-CLI commands and actions](https://royalplugins.com/support/forgecache/wp-cli-commands/).

| Command | What it does |
| --- | --- |
| `wp forgecache clear` | Clears the cache. Add `--network` for every site on a network. |
| `wp forgecache purge-url <url>` | Clears one or more addresses |
| `wp forgecache purge-post <id>` | Clears one or more posts and their archives |
| `wp forgecache webp orphans` | Lists leftover WebP copies. Add `--delete` to remove them. |

<details>
<summary>Actions for clearing the cache and reacting to a clear</summary>

| Action | Use |
| --- | --- |
| `forgecache_purge_all` | Call it to clear everything |
| `forgecache_purge_url` | Call it with an address |
| `forgecache_purge_post` | Call it with a post or post ID |
| `forgecache_all_cache_cleared` | Runs after every cached page is deleted |
| `forgecache_cache_purged` | Runs after a full clear that includes the object cache |
| `forgecache_post_cache_cleared` | Runs after a post is purged |
| `forgecache_url_cache_cleared` | Runs after one address is purged |

```php
do_action( 'forgecache_purge_url', 'https://example.com/pricing/' );
```

</details>

<details>
<summary>Object cache settings for wp-config.php</summary>

| Server | Constants |
| --- | --- |
| Redis | `WP_REDIS_HOST`, `WP_REDIS_PORT`, `WP_REDIS_PASSWORD`, `WP_REDIS_DATABASE` |
| Valkey | `WP_VALKEY_HOST`, `WP_VALKEY_PORT`, `WP_VALKEY_PASSWORD`, `WP_VALKEY_DATABASE` |
| Memcached | `WP_MEMCACHED_SERVERS` |

Redis and Valkey need the PHP Redis extension. Memcached needs no PHP extension.

</details>

## Use it with an AI agent

[Royal MCP](https://royalplugins.com/royal-mcp/), our free plugin, connects assistants such as Claude and ChatGPT to your WordPress site.

| Request | Needs |
| --- | --- |
| "Which of my pages are slowest for real visitors?" | Royal MCP |
| "Clear the cached copy of the pricing page." | Royal MCP |
| "Warm the cache and tell me when it's done." | [Royal MCP Pro](https://royalplugins.com/royal-mcp-pro/) |
| "Never cache anything under /members/." | Royal MCP Pro |

Royal MCP can also read cache stats and clear the whole cache. Pro can purge a list of pages, or the whole CDN after a preview.

## Getting started

1. Upload the plugin under **Plugins → Add New Plugin → Upload Plugin** and activate it.
2. Enter your key under **ForgeCache → License**. Page caching and the other default features start working.
3. Open **ForgeCache → Settings → Media** and convert your existing images to WebP.
4. Run a quick scan of your home page under **ForgeCache → Page Optimizer** and defer or disable what it doesn't need.
5. If you use a CDN or an object cache server, connect it in **ForgeCache → Settings**.
6. Check your site in a private browser window, because logged-in users don't see cached pages.

For several sites, export your settings from the **Tools** tab and [import them on the next one](https://royalplugins.com/support/forgecache/export-import-settings/). License details, CDN credentials and report recipients are left out of the file.

## Privacy and data

Cached pages, WebP copies and downloaded fonts are stored on your own server. Real-visitor metrics stay in your WordPress database for seven days and aren't sent to a third party. Client reports go out through your site's own email.

| Outside service | When it's contacted |
| --- | --- |
| Google Fonts | To download fonts your site uses, while local fonts are on |
| Cloudflare or BunnyCDN | Only after you connect an account |
| Royal Plugins | For license checks and digitally signed updates |

The survey shown when you deactivate the plugin is optional. Deactivating frees the license for another site. Deleting ForgeCache also removes its settings, metrics, cached pages and server rules.

## Questions

**Does it generate critical CSS for me?**
No. Create it with a separate critical CSS generator and paste the result into the settings.

**Can I run it next to another cache plugin?**
No, pick one. If it finds another cache plugin, such as WP Rocket, LiteSpeed Cache, W3 Total Cache or Autoptimize, ForgeCache pauses its page caching and its HTML, CSS and JavaScript work. Image and database tools keep running. See how it compares with [WP Rocket](https://royalplugins.com/forgecache/vs-wp-rocket/) and [LiteSpeed Cache](https://royalplugins.com/forgecache/vs-litespeed-cache/).

**Does everything work on nginx?**
Mostly. nginx doesn't read the `.htaccess` rules used for WebP delivery, browser caching and compression, so those need a rule in your server settings. The [WebP guide](https://royalplugins.com/support/forgecache/webp-not-served/) has the one for images.

**What if an optimization breaks my layout?**
Switch that setting off, or set the one affected file to load normally in the Page Optimizer. Your theme and plugin files are never edited.

**What happens if my license expires?**
Your site stays online, but ForgeCache stops caching and optimizing new pages until you renew. Pages already saved are still cleared when you edit them.

**Does it create AVIF images?**
No. It creates WebP copies.

## Get ForgeCache

ForgeCache is a paid plugin. Every plan includes a year of updates, email support and a 30-day money-back guarantee.

**[See plans and pricing](https://royalplugins.com/forgecache/pricing/)**

**Requirements:** WordPress 5.8 or later, PHP 7.4 or later. Deferred JavaScript needs WordPress 6.3 or later.

## About this repository

This is the product page for ForgeCache. The plugin itself is delivered through [royalplugins.com](https://royalplugins.com), so its code isn't here. For help, see the [documentation](https://royalplugins.com/support/forgecache/).

---

More from Royal Plugins: [GuardPress](https://github.com/royalplugins/guardpress) · [SiteVault](https://github.com/royalplugins/sitevault) · [SEObolt](https://github.com/royalplugins/seobolt) · [FormForge](https://github.com/royalplugins/formforge) · [Royal Affiliates](https://github.com/royalplugins/royal-affiliates) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
