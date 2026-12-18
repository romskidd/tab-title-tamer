# Tab Title Tamer - Privacy Policy

_Last updated: December 18, 2026_

Tab Title Tamer is a browser extension that lets you control how your tabs are
displayed: freeze tab titles, remove notification counts, set custom titles,
and hold or replace tab icons, through rules you define per site.

## The short version

Your rules and settings stay in your browser. The extension contacts its
license server only once you start the free trial, buy Pro, enter a code, or
sign in to a license you bought, or, in Chrome, if you bought Pro before version 2.3.0. Everything
that goes there is listed below.

## What the extension stores

All of your configuration is stored **locally in your browser** using the
extension storage API:

- your per-site rules (which sites to tame, custom titles, title conditions,
  whether to remove counts, held or custom tab icons; custom icons are kept as
  small local image data);
- your global preferences (default behaviors, theme);
- your Pro/trial status, and, once you have started the trial, bought Pro or
  signed in, a random identifier for this browser (see "The license server").

This data never leaves your device except through your own browser's sync, if
you have extension sync enabled, and as described under "The license server".
It is deleted when you uninstall the extension.

## What the extension reads on pages

To do its job, the extension reads the **title, address and icon markup** of
the pages you visit, entirely inside your browser, in order to apply the rules
you defined. None of this is transmitted anywhere, logged, or stored beyond
the rule data described above.

## The one thing the extension runs inside a page

Some sites put their title back the instant it is changed. On those sites
only, the ones listed under "Titles held inside the page" in the settings,
the extension runs a small script inside the page so the site cannot keep
overwriting the title you chose. The site then reads back its own title. The
script collects nothing and sends nothing, and you can remove any site from
that list.

## The one thing the extension fetches from a website

When you put a colored marker on a site's icon, the marker has to be drawn on
top of that site's real icon, so the extension asks the site for the icon its
own page declares, and composes the two into a single image inside your
browser. That request goes to the site you are on and to nowhere else; the
result is stored locally with your rule and is never uploaded.

This is deliberately fenced in: a page can only make the extension fetch a
private or local network address when that address is the page's **own** host,
so a website cannot use the extension to look at anything on your network.

## The license server

Pro, the free trial and signing in are handled by a server I run myself, at
license.romskidd.cc. If you only use the free plan, never start the trial
and never bought Pro, the extension never contacts it.

**What the extension sends to it, and when:**

- **A random identifier for this browser**, created the first time you start
  the trial, buy Pro or sign in. It is a random number and says nothing about
  you or your computer. Its first eight characters are shown on the Pro page
  as your "Unique ID", so you can quote it to me. It is sent when you do one
  of those three things, and afterwards about once a day to ask where your
  license or trial stands.
- **The email address you type to sign in**, when you sign in to a license on
  another browser. A six-digit code is mailed to that address to confirm it is
  yours, and the code you type back is sent too.
- **A license key or a code**, if you type one on the Pro page.
- **A name for the browser**, sent when you sign in by email. The box is
  filled in with a suggestion such as "Chrome on Windows", which you can
  change or clear. It is how you tell your browsers apart in your own list.
- **If you bought Pro before version 2.3.0, in Chrome only**: the key
  ExtensionPay gave your browser, so your license can move to the new
  server. The server asks
  ExtensionPay whether that key paid, and ExtensionPay answers with the
  email address of the purchase, which is then kept with your license like
  any other. The key itself is not kept, only a scrambled form of it. This happens
  by itself after the update. In Firefox nothing is sent: Pro simply stays on
  in that browser.

Nothing about the pages you visit, your rules or your settings is ever sent.

**What the server keeps:**

- for a license: its key, its date, the reference of the payment at Stripe,
  and **the email address of the purchase**;
- for each browser a license is used on: its random identifier, the name you
  gave it, the date it was activated and the date it last asked;
- for a trial: the browser's random identifier and the trial's two dates. A
  trial has no email address;
- for a code you entered: which code, the browser's random identifier and the
  date, so the same browser cannot use a code twice;
- to stop abuse: counts of recent requests, stored against a scrambled form
  of the IP address or of the email address typed, which cannot be turned
  back into either. They expire within a day and are deleted as later
  requests come in.

An email address typed to sign in is not kept as such, unless it is the
address of a purchase, which is already there: only its scrambled form is,
with the scrambled sign-in code, which stops working after ten minutes.

A license has no end date, so its record is kept until you ask me to delete
it. A trial's record is kept so that a trial is not offered twice to the same
browser.

**What the email address of a purchase is used for:** your license, and
nothing else. It lets you sign in on another browser, lets me find your
license when you write to me, and lets me tell you about a problem with it. It
is not used for advertising, is not added to a mailing list, and is never sold
or shared.

## Payments (Pro)

Pro is a one-time payment made on a page hosted by **Stripe**, the payment
processor, which opens in a tab. You give Stripe your email address and your
payment details directly: **the extension never sees your payment
information**, and neither does my server. Stripe tells my server that a
payment went through, for which browser, and with which email address.
Stripe's own privacy policy applies to what you give them:
https://stripe.com/privacy

If you bought Pro before version 2.3.0, you bought it through
**ExtensionPay** (extensionpay.com), which sits on top of Stripe. Your license
is still honored: the extension contacts extensionpay.com to check it, as it
always has. ExtensionPay's own privacy policy applies to the data you gave
them: https://extensionpay.com/privacy

## Who else handles this data

Three companies process data on my behalf, each for one task:

- **Stripe** takes the payment.
- **Resend** (resend.com) sends the two emails the server writes: the one
  that carries your license key, when you buy or when you ask for it from
  the Pro page, and the one that carries a sign-in code. It receives the address the message goes to and the message
  itself.
- **Cloudflare** hosts the license server and its database, and so handles
  the requests the extension makes to it.

### What I can see as the seller

I can see the list of licenses with the email address of each purchase, the
browsers each one is used on with the names their owners gave them, and the
trials. The Stripe dashboard also shows me each payment and its history. If
you have never bought anything, I have no address for you at all.

You can ask me at any time what I hold about you, to correct it, or to delete
it: write to romskidd@gmail.com. Deleting the address of a purchase means you
can no longer sign in with it; the license key you received when you bought keeps
working.

## What we do NOT do

- No analytics, no telemetry, no tracking of any kind.
- No browsing history is collected.
- No data is sold or shared with third parties, beyond the three companies
  named above doing their one task.
- No ads.
- No mailing list. The extension asks for an email address in one place only,
  to sign in to a license, and that address is not kept unless it is the
  address of a purchase.

## Changes

If this policy changes, the new version will be published at this same address
and the date above will be updated.

## Contact

Questions: romskidd@gmail.com
