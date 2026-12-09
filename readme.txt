=== Paid Memberships Pro - Member RSS Add On ===
Contributors: strangerstudios
Tags: rss, feed, blubrry, powerpress, podcasts, podcasting, paid memberships pro, secure, protect, lock
Requires at least: 3.5
Tested up to: 7.2
Stable tag: 1.0.3

Create Member-Specific RSS Feeds for Paid Memberships Pro

== Description ==

RSS feeds, including those created by plugins like Blubrry PowerPress,
are filtered to hide member content. Enclosures, like mp3 URLs, are hidden as well.

All members are given a "memberkey" that can be attached to the end of a feed URL
that will allow access to the full member RSS feed.

E.g. of a feed URL with a member key:
http://www.yoursite.com/feed/podcast/?memberkey=58efacdc83d88e3edf8e31f4b4f5806e

There are no protections currently to keep users from sharing their feed URLs,
but future improvements could include monitoring use of the memberkeys and
deactivating ones that show signs of abuse.

Features:
* Create Member-Specific RSS Feeds for Paid Memberships Pro.
* View your RSS feeds on the Membership Account page.
* Add or remove as many RSS feed links as you want.

When the plugin is active, a link will be created under the Member Links section of every members' Membership Account page with the memberkey attached.
This special RSS feed includes your unprotected posts plus the membership restricted content that member has access to. Restricted content the member can't access is still hidden.

Additional RSS feeds can be added with the pmpromrss_feeds filter. See example here: https://gist.github.com/messica/960b6365905a91a2a68b

== Installation ==

1. Upload the `pmpro-member-rss` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the issues section of GitHub and we'll fix it as soon as we can. Thanks for helping. https://github.com/strangerstudios/pmpro-member-rss/issues

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at http://www.paidmembershipspro.com for more documentation and our support forums.

== Changelog ==
= 1.0.3 - 2026-12-09 =
* BUG FIX: Fixed the Docs and plugin site links on the Plugins page. #27 (@kimcoleman)
* BUG FIX: The "Recent Posts Feed" label on the Membership Account page is now translatable. #28 (@kimcoleman)
* BUG FIX: Added missing spaces between sentences in the RSS key hint text. #29 (@dparker1005)

= 1.0.2 - 2026-12-07 =
* SECURITY: The `pmpromrss_key` user meta is now marked as protected so it is hidden from tools that list or edit user meta. #26 (@dparker1005)

= 1.0.1 - 2026-09-30 =
* SECURITY: Application passwords are now only accepted on member feed requests when the Basic Authentication setting is enabled. #25 (@dparker1005)
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #24 (@dparker1005)

= 1.0 - 2026-04-08 =
* FEATURE: Added "Allow Memberkey as Basic Auth Password" setting. Members can use their memberkey as the password field in Basic Authentication, allowing RSS readers without application password support to authenticate securely.
* FEATURE: Added "Disable Memberkey in URL" setting. When enabled, feed authentication via the memberkey URL parameter is blocked and members must use Basic Authentication instead.
* FEATURE: Added `[pmpro_member_rss]` shortcode and "Member RSS Feeds" PMPro page setting. Provides a dedicated member-facing page for feed management, key display, regeneration, and authentication guidance.
* ENHANCEMENT: When the feeds page is configured, the Membership Account page "Member RSS Feed" links to the dedicated page instead of inline feed URLs.
* ENHANCEMENT: Updated the regenerate key confirmation to mention that RSS readers will need to be updated.
* ENHANCEMENT: Improved messaging/hint around the Feed Authentication settings to clarify how to authenticate RSS feeds, including both Edit Member Panel and Frontend instructions.

= 0.4 - 2026-02-12 =
* FEATURE: Added in logic that you may pass basic header authentication to access the feed. Please use Application Passwords for authentication and not your main password. This is a more secure way to allow access to the feed without sharing your memberkey.
* ENHANCEMENT: Ensure the Add On is translation ready and added to translate.strangerstudios.com server.
* ENHANCEMENT: Added better support for Paid Memberships Pro 3.0+, includes adding the option to the Edit Member Profile Page as well as the Edit Member Panel.
* BUG FIX: Fixed an issue where feed filtering wasn't correctly working due to the timing of calling `is_feed`. 

= 0.3 - 2022-10-21
* FEATURE: You can now regenerate a user's RSS key from the edit user page of the WP dashboard.
* BUG FIX/ENHANCEMENT: Now using the pmpro_has_membership_access() function to account for all methods of protecting content.
* BUG FIX/ENHANCEMENT: Now also generating a member RSS key (if needed) on level change in case that happens outside of checkout.
* BUG FIX/ENHANCEMENT: Updating search queries so protected content is still visible in feeds when a member RSS key is used. 

= .2. =
* Now removing enclosures from member posts.
* Filtering the RSS content filter to show a link to the post.

= .1.1 =
* Added readme.txt

= .1 =
* Initial release.