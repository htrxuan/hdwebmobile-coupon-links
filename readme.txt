=== HDWebmobile Coupon Links ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: coupon links, coupon url, auto apply coupon, discount link, cart conditions
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.3
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Share links that add a coupon to the cart, saved until the cart qualifies, plus per-coupon cart conditions such as minimum items or categories.

== Description ==

HDWebmobile Coupon Links adds two things to WooCommerce's own coupons:

**Cart conditions.** On any coupon's edit screen you can require the cart to contain a specific product, contain a product from a specific category, hold at least N items, or reach a minimum subtotal. If a condition is not met, the coupon is rejected at apply time with a clear message.

**Apply-by-link.** Share a URL like `https://yourstore.com/?hdcl_coupon=SUMMER10` and the coupon is added to the visitor's cart automatically. Optionally append `&hdcl_redirect=/shop/` to send them somewhere afterwards. If the cart doesn't qualify yet -- most people click a coupon link before they've added anything -- the coupon is saved for that visitor and applied automatically as soon as their cart meets its conditions.

= What makes it different =
* **A coupon link is never wasted.** When someone opens a link before their cart qualifies, the coupon is kept and applied by itself the moment the cart meets its rules, with a message telling them so. Expired or used-up coupons are still refused straight away.
* **Cart conditions that don't limit the discount.** Require a specific product or category to be in the cart, or a minimum number of items, while the coupon still discounts the whole order (for example "10% off everything when you buy a starter kit").
* **No new admin screens to learn.** Conditions live on WooCommerce's own coupon edit screen, and a link is just your store URL plus the coupon code.
* **Free, with every feature included.** There is no paid tier or upgrade.

= Technical & Security Highlights =
* **Only real coupons.** A link can only apply an existing, published coupon, and WooCommerce still checks every usage rule (expiry, limits, minimum spend, allowed emails).
* **Conditions are numbers, not free text.** Cart conditions are saved as product IDs, category IDs and amounts inside WooCommerce's own coupon screen.
* **Block and classic Checkout.** The coupon is applied to the cart through WooCommerce itself, so it shows on the block-based and the classic Cart and Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Key Features =
* Per-coupon cart conditions: required product, required category, minimum item count, minimum subtotal
* Conditions are enforced through WooCommerce's own coupon-validation hook, with clear shopper-facing messages
* Apply-by-link URLs for any published coupon, with an optional same-site redirect
* A link opened before the cart qualifies is saved and applied automatically once it does
* No settings to save and no database table -- conditions live on the coupon, the link is just a URL
* Works with WooCommerce's classic and block-based Cart and Checkout

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-coupon-links/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-coupon-links/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-coupon-links` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. See **WooCommerce > HDWebmobile > Coupon Links & Conditions** for a short how-to and the link format.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The coupon is applied to the cart through WooCommerce itself, so it shows on the block-based and the classic Cart and Checkout.

= Will it work with my theme? =
Yes. Coupon links work from any page, and the coupon shows in WooCommerce's own cart and checkout, on classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add conditions to a coupon =
Go to **Marketing > Coupons**, edit a coupon, and in the General tab find "HDWebmobile cart conditions". Set any combination of: a required product, a required category, a minimum item count, a minimum subtotal. Save the coupon.

= 2. Share an apply-by-link =
Use `https://yourstore.com/?hdcl_coupon=YOURCODE`. When a visitor opens it, the coupon is applied to their cart (subject to all of WooCommerce's usual rules).

== Screenshots ==

1. The cart-conditions panel on a coupon's edit screen.
2. A coupon link opened before the cart qualifies: the coupon is saved, with the reason shown.
3. The same cart after one more item is added: the saved coupon was applied automatically.

== Changelog ==

= 1.0.3 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.2 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.1 =
* Hardening: saving coupon conditions now checks the request nonce and the user's capability in the save handler itself.
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.0 =
* Initial release: per-coupon cart conditions (product / category / item count / subtotal) and rate-limited apply-by-link URLs that only ever apply an existing published coupon. A link opened before the cart qualifies is saved and applied automatically once it does.
