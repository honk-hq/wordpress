=== Honk! Honk! – Notifications for Sites, Shops and Forms ===
Contributors: honkhonk, honkme
Tags: notifications, woocommerce, security, contact form, monitoring
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.3.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Get orders, failed payments, form entries, suspicious sign-ins and site errors in Honk! Honk!, on your iPhone, Apple Watch and the web.

== Description ==

Honk! Honk! (honk-honk.app) is a calm notification inbox, and this is its official WordPress plugin. It tells Honk! Honk! what happens on your WordPress site or WooCommerce store, so you hear about it on your iPhone, your Apple Watch and in the web app.

Honk! Honk! groups repeats instead of sending each one: the first failed payment is a push, the tenth in a row just adds to a counter.

You decide what you hear about. Every event has its own on/off switch, a priority, and a level: Info (Light), Success (Beep), Warning (Loud), Error (Long) or Critical (Blast).

You also decide what each notification says, without code. Open Details under an event to see what it can include, from the order total, the payment method and the products to the customer's name, phone and billing city, and tick what you want. A preview next to the choices shows how the notification will read in Honk! Honk!

Notifications can also carry buttons, so you can act on them right away: Email customer and Call customer on orders, Approve and Reply by email on comments and reviews awaiting moderation, Reply by email and Call back on form entries. Pick them in the same Details.

= WooCommerce =

* New orders, once they're paid or on hold (classic and block checkout, plus orders created in the admin or through the REST API)
* Order status changes (Completed, Cancelled, On hold…)
* Failed payments
* Refunds, full or partial
* Low stock and out of stock, with an all-clear when the product is back in stock
* New customer accounts
* New product reviews
* Failed subscription renewals (WooCommerce Subscriptions)
* A daily sales summary (optional)

Works with High-Performance Order Storage (HPOS) and the block checkout.

= Security =

* An administrator signs in from a new device or network
* Many failed sign-ins in a short time, with an all-clear when they stop
* A new administrator, or a changed user role
* The administration email address or the site address changed
* Plugins and themes installed, activated, deactivated, deleted or updated
* Theme or plugin files edited in the dashboard

= Site health =

* Critical errors that crash a page or put WordPress into recovery mode (WordPress's own email is still sent)
* Site Health critical issues, checked daily
* Failed automatic updates
* Available updates, in one daily message
* Scheduled tasks (WP-Cron) running late
* Disk almost full, if your host lets WordPress check

= Content and users =

* New user registrations
* Comments awaiting moderation
* Posts pending review
* Published posts (off by default)

= Forms =

Contact Form 7, WPForms, Gravity Forms, Elementor Pro Forms, Fluent Forms and Ninja Forms are found automatically. Each notification is titled with the form's name, and what people entered is included only if you allow personal data. With Contact Form 7, WPForms and Gravity Forms, you can also leave out single fields of each form.

= Private by default =

Out of the box, notifications contain no personal data: a new order reads "Order #1234 · €84.00 · 2 items". Turn on "Include customer names and emails" to also see names, email addresses, comments and form entries, and use each event's Details to leave out what you don't need. Phone numbers, billing cities and customers' notes are only sent if you tick them. While the switch is off, nothing personal is sent, whatever is ticked.

= Never slows your site down =

Notifications go out in the background (through Action Scheduler when WooCommerce is installed, otherwise WP-Cron) and are retried automatically. A slow or unreachable Honk! Honk! server never holds up a page or a checkout, and a retry never notifies you twice.

= Languages =

Honk! Honk! is translated on translate.wordpress.org, and WordPress installs the translations for your site's languages by itself. Notifications use your site's language, or another installed language you pick for them.

== External services ==

This plugin connects to the Honk! Honk! API to deliver your notifications. Honk! Honk! is a notification service at [honk-honk.app](https://honk-honk.app), run by the plugin's authors; you can also use your own Honk! Honk! server. **Nothing is sent until you add an API key** in Settings → Honk! Honk!

What is sent, and when:

* **When an event you turned on happens** (for example a new order, a failed payment, many failed sign-ins or a form entry), one message is sent to `POST /v1/messages` on the Honk! Honk! server. It contains a title and a text, the Honk-scale level and the priority, a group key, the event type, your site's address as the source, the environment (production, staging or development), a link to the related screen in your dashboard, and a few technical details (for example the order number, total and status, or the file name of a plugin that changed). If you choose buttons in an event's Details, it also contains them: a title and a link, such as a link to approve a comment in your dashboard, or an email address or phone number to write to or call, which is sent only when the notification already includes it.
* **Personal data is not sent by default.** If you turn on "Include customer names and emails," messages can also contain the name and email address of a customer, user or commenter, the text of a comment or review, the fields of a submitted form, the usernames tried during failed sign-ins, the username of an administrator who signs in or makes a change, and the full IP address of a new administrator sign-in (otherwise only its network, such as 203.0.113.0/24). A customer's phone number, billing city and country and order note are sent only if you also tick them in an event's Details, and Details let you leave out any of the others.
* **When you click "Send test notification"**, one test message is sent.
* **The settings screen** reads the server's public configuration (`GET /v1/config`) at most every 12 hours, and again when you save the settings or send a test, to know which features the server supports. While the heartbeat is on, it reads it in the background too: every 12 hours, or every 15 minutes while the server can't be reached. This request contains no data about your site.
* **The heartbeat**, only if you turn it on, checks in every 5 minutes (`POST /v1/heartbeats/check-in`). A check-in contains your site's address, written as a short name such as `wp-shop-example-com`. The first one also sends the address as it is, to name the heartbeat in Honk! Honk!, and how often to expect a check-in.

Honk! Honk! privacy policy: [https://honk-honk.app/privacy](https://honk-honk.app/privacy). Terms and support: [https://honk-honk.app/support](https://honk-honk.app/support).

The plugin doesn't track you or your visitors, and it loads no external scripts, styles or fonts.

== Installation ==

1. In your dashboard, go to Plugins → Add Plugin, search for "Honk! Honk!" and click Install Now. Or upload the `honk-me` folder to `/wp-content/plugins/`.
2. Activate the plugin.
3. In Honk! Honk! (https://honk-honk.app), open your project, go to Keys and create a new key. Copy it.
4. In WordPress, go to Settings → Honk! Honk!, paste the key into "API key" and click "Send test notification". The test should reach your Honk! Honk! inbox within seconds.
5. Choose your events, their levels and priorities. Open Details under an event to choose what its notification says, then click Save Changes.

WooCommerce stores also get a Honk! Honk! tab under WooCommerce → Settings that links to the same page.

== Frequently Asked Questions ==

= Do I need a Honk! Honk! account? =

Yes. Honk! Honk! is where your notifications arrive. Create a project in Honk! Honk!, add a key under Keys, and paste it into Settings → Honk! Honk!

= Is anything sent before I add a key? =

No. Until a key is saved, the plugin doesn't listen to any events and sends nothing.

= Will it slow down my checkout? =

No. Notifications are queued and sent in the background, with Action Scheduler when WooCommerce is installed and with WP-Cron otherwise. At checkout, the plugin only saves one small queue entry.

= What if Honk! Honk! is down or slow? =

The plugin tries again with longer and longer pauses, for up to about two hours, and waits longer whenever the server asks it to. Each notification has its own ID, so a retry never notifies you twice. Errors that trying again can't fix, such as a revoked key, aren't retried; you'll find them under Settings → Honk! Honk! → Delivery log.

= What personal data is sent? =

None by default. Orders are described by their number, total and number of items, and form entries only by the form's name. If you turn on "Include customer names and emails," names, email addresses, comments, reviews and form entries are included, and each event's Details let you leave out what you don't need or add a customer's phone number, billing city or note. While the switch is off, none of these are sent, whatever is ticked, and the delivery log hides titles that might contain personal data.

= Which form plugins are supported? =

Contact Form 7, WPForms, Gravity Forms, Elementor Pro Forms, Fluent Forms and Ninja Forms. Active ones are found automatically and get their own switch.

= Can I run my own Honk! Honk! server? =

Yes. Enter its address as the server URL. It must use https. A server on a local or private address (for development, or on your own network) also needs `define( 'HONK_ALLOW_LOCAL_SERVER', true );` in wp-config.php; http works only there. On a multisite network, only a network administrator can change the server.

= Why do some events come with an all-clear? =

Things that start and stop, such as many failed sign-ins, a product out of stock, scheduled tasks running late or a Site Health issue, are sent twice: once as a problem when they start, and once as an all-clear (a recovery, as Honk! Honk! calls it) when they're over. Honk! Honk! shows both as one episode that closes when the all-clear arrives.

= How does it know a sign-in is from a new device? =

For administrators, the plugin remembers the browser, operating system and IP network of recent sign-ins (up to 20, for 180 days), stored only as hashes, never as readable details. A sign-in that matches none of them is reported. The very first sign-in after you install the plugin is only remembered.

= Can I choose what a notification says? =

Yes. In Settings → Honk! Honk!, open Details under an event. It lists what that notification always includes, such as the order number and a link to the order, what you can add or leave out, and the buttons it can carry (such as Email customer or Approve), with a preview of how Honk! Honk! will show it. Your choices apply to every notification of that event from then on. Buttons are off until you pick them.

= Can I change a message before it's sent? =

Most changes don't need code: use an event's Details. Developers can also use the `honk_message` filter. It receives the message fields and the event ID; return an empty array to drop the message.

= What does the heartbeat do? =

Turn on "Tell me when this site stops checking in" under Heartbeat in Settings → Honk! Honk!, and your site checks in with Honk! Honk! every 5 minutes. When no check-in arrives for 15 minutes, because the site is down or too broken to send anything, Honk! Honk! lets you know, and sends an all-clear once the site checks in again.

The heartbeat shows up in your Honk! Honk! project under your site's address, where you can rename it, give it more time or pause it. If you turn the option off or deactivate the plugin, also pause or delete the heartbeat in Honk! Honk!, or it will tell you the site went quiet.

WordPress runs its scheduled tasks when someone visits the site, so on a site with few visitors check-ins can be late. Run WP-Cron from a real cron job on your server, or give the heartbeat more time in Honk! Honk!

The option appears once your API key is saved, if your Honk! Honk! server supports heartbeats. Until then it says "Coming soon".

== Screenshots ==

1. Settings → Honk! Honk!: connection, test button, privacy and language.
2. Events grouped into Security, Site health, Content & users, Forms and WooCommerce, each with its own level and priority.
3. An event's Details: choose what the notification says, with a preview of how it will read in Honk! Honk!
4. The result of "Send test notification".
5. The delivery log: the last 50 notifications and their status.
6. A new administrator, low stock and a failed payment in the Honk! Honk! inbox.
7. Many failed sign-ins as one episode in Honk! Honk!, closed by its all-clear.

== Changelog ==

= 0.3.1 =
* Tested with WordPress 7.2 and PHP 8.6.
* No PHP warning on PHP 8.5 and later when a notification's extra data has a number that isn't valid (NAN).

= 0.3.0 =
* Honk Me is now Honk! Honk!: same plugin, same settings, new name.
* The delivery log shows what Honk! Honk! corrected in a message, and why a refused message was refused.
* Security: the server URL can no longer point at a local or private address unless wp-config.php allows it (HONK_ALLOW_LOCAL_SERVER); on a multisite network only a network administrator can change it.
* Privacy: an administrator's username is now personal data: without "Include customer names and emails", notifications say "an administrator".
* A fatal error is sent while the site is down, not after it recovers.
* Contact Form 7 and other form plugins: captcha tokens are never sent as form fields.
* The heartbeat and waiting retries start again after the plugin is deactivated and reactivated.
* A restock closes the out-of-stock alert even when low stock notifications are off.

= 0.1.0 =
* First release: WooCommerce, security, site health, content and form notifications, plus a test button; for each event, a choice of what the notification says, with a preview, and optional buttons (email or call the customer, reply, approve); background sending with automatic retries; notifications in your site's language; an optional heartbeat that tells you when the site stops checking in.

== Upgrade Notice ==

= 0.3.0 =
Security and privacy fixes. If your Honk! Honk! server runs on a local or private address, add HONK_ALLOW_LOCAL_SERVER to wp-config.php before updating.

= 0.1.0 =
First release.
