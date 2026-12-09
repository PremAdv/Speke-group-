# spekegroup.com — going live with the new website

**For:** the team that currently hosts and administers spekegroup.com
**From:** the team that built the new Speke Group website
**Date:** 4 December 2026

The new website is finished and running. This document says what we found about
the current hosting, why the new site cannot simply be dropped onto that server,
what we recommend instead, and the questions we need answered before we can
switch the domain over.

The new site is live now, for you to look at, at:

> **https://speke-group.shinebebright.com**

---

## 1. What we found on spekegroup.com today

Everything below was read from the public DNS records and the HTTP response
headers of the live site. Nothing was changed.

| | |
|---|---|
| Web server | nginx |
| Application | WordPress 7.1.5, theme `erios` |
| Plugins in use | Elementor, Slider Revolution, Contact Form 7, Content Views (+ Pro), erios-core, AnWP Post Grid for Elementor, WP Carousel Pro, WP Widget in Navigation, Add Search to Menu |
| DNS nameservers | `ns29.domaincontrol.com`, `ns30.domaincontrol.com` (GoDaddy) |
| `spekegroup.com` A record | `62.56.249.86` |
| `www.spekegroup.com` | CNAME to the apex |
| Mail (MX) | **Google Workspace** — `aspmx.l.google.com` plus `alt1`–`alt4` |
| SPF (TXT) | `v=spf1 +ip4:41.217.237.8 +ip4:62.56.249.86 include:_spf.google.com ~all` |
| Other TXT | a `google-site-verification` record |
| Reverse DNS of the web IP | `mail.forest-cottages.com` |
| CDN / proxy | none detected (no Cloudflare or similar headers) |
| `/wp-login.php` | returns 404 — the admin login path has been moved or hidden |

### The web server is shared with the other group properties

`62.56.249.86` serves, at minimum:

- spekegroup.com
- www.spekehotel.com
- kabiracountryclub.com
- forest-cottages.com
- dolphinsuites.co.ug
- bukotoheights.com

So this is one shared box carrying several of the group's brands, and its
reverse DNS suggests it also handles mail for at least one of them. **Anything
done on that server risks the other sites**, which is the main reason we are
not proposing to install the new site there.

---

## 2. Why the new site cannot run on the current server

The new website is not a WordPress site and does not use PHP or MySQL. It is:

- **Next.js 16** (React 19) — a **Node.js** application, requiring **Node.js 20 or newer** (we currently run it on Node 24)
- **Cloudflare D1** for the database (not MySQL)
- **Cloudflare R2** for images and video (not the server's filesystem)
- Server-rendered on every request, with an authenticated admin dashboard built into the app

A WordPress/PHP shared host cannot run this. To host it on that box you would
need to install Node.js, run the app as a long-lived process under a process
manager, and configure nginx to reverse-proxy to it — on a server that is also
serving five or six other live hotel websites. We do not recommend that, and if
you want to go that route we need to agree a maintenance window and a rollback
plan first.

**The database does not need to move.** It already lives on Cloudflare
(D1 + R2) and is reached over HTTPS from wherever the app runs. Whatever we
decide about web hosting, the database and the media library stay exactly where
they are. There is no database migration to schedule.

---

## 3. What we recommend — change DNS only (lowest risk)

Leave the new site where it is (it is hosted on **Vercel**, which handles the
Node runtime, SSL certificates and global delivery automatically) and simply
point the domain at it.

**What changes:** two DNS records.
**What does not change:** mail, the mail server, the WordPress server, the
other group websites, the database.

### Option A — keep DNS at GoDaddy, change two records (our preference)

In the GoDaddy DNS zone for `spekegroup.com`:

| Type | Name | Current value | New value |
|---|---|---|---|
| A | `@` | `62.56.249.86` | *(we will send you the IP)* |
| CNAME | `www` | `spekegroup.com` | *(we will send you the target)* |

Everything else in the zone is left untouched.

> **We have deliberately not written the target values here.** Vercel issues the
> A-record IP and the `www` CNAME target per domain, and only once the domain has
> been added to the hosting project — which we will not do until you tell us you
> want this route. As soon as you confirm, we will send you the two exact values
> in writing. Please do not use values from any other source.

### Option B — move the whole zone to Vercel's nameservers

Vercel can run the DNS zone itself, which simplifies certificate renewal. We do
**not** recommend it here, because the zone also carries your Google Workspace
mail and would have to be recreated record-for-record, with mail at risk if a
record is missed. Option A is safer.

### ⚠️ The one thing that must not break: email

`spekegroup.com` email runs on **Google Workspace**. Email is completely
independent of web hosting, and it will keep working — **provided the MX records
and the SPF/TXT records are left exactly as they are.**

Please do **not**, during the switch:

- delete or alter any `MX` record
- delete or alter the `v=spf1 …` TXT record
- delete the `google-site-verification` TXT record
- use any "reset zone to defaults", "point domain to new host", or
  "parked/forwarding" button in the GoDaddy panel — these wipe MX records

Only the apex `A` record and the `www` record should change. If your panel
offers a one-click "change hosting" action, please do not use it; edit the two
records by hand.

---

## 3b. Please do this one first — a review address (one record, zero risk)

Before any decision about the apex, we need **one** record added so that you and
your colleagues can actually look at the new site. Nothing else changes: not the
live site, not mail, not the other group websites.

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `new` (i.e. `new.spekegroup.com`) | `76.76.21.21` | 300 |

That is the whole change. It creates a brand-new hostname that does not exist
today, so it cannot disturb anything that currently works. Within a few minutes
of adding it, `https://new.spekegroup.com` will show the new website, with its
SSL certificate issued automatically.

**Why we are asking for this rather than sending you a link.** The new site is
hosted on Vercel, whose default preview addresses live under `vercel.app`. That
domain does not resolve on Ugandan networks — we have confirmed it fails on both
fixed-line and mobile data, with `ERR_NAME_NOT_RESOLVED`. So a `vercel.app` link
is useless for review here. A custom hostname such as `new.spekegroup.com` is
unaffected, and so is the live site once the apex is switched: **real visitors
are never sent to a `vercel.app` address.**

---

## 4. The alternatives, if you prefer not to change the apex yet

**Launch on a subdomain first.** We point e.g. `new.spekegroup.com` at the new
site with a single CNAME. Nothing about the live site or mail changes, you can
review it on the real domain, and the apex is switched later when you are
satisfied. This is the lowest-risk way to start if tomorrow feels tight.

**Self-host on your own infrastructure.** Possible, but it needs a Node.js
20+ server (ideally a VPS of its own, not the shared WordPress box), a process
manager, an nginx reverse proxy, SSL, and a deployment process. We would need to
hand over the environment variables and agree who maintains it. This takes
longer than a day and we would not attempt it for a next-day launch.

---

## 5. What we need from you

Please answer these so we can plan the switch. The first four are the blockers.

1. **Who controls the GoDaddy account** holding `spekegroup.com`, and can they
   edit the DNS zone tomorrow? Will they make the change, or should we be given
   access to the zone?
2. **Do you approve Option A** (change the apex `A` record and the `www` record,
   leave everything else alone), or do you want us to launch on a subdomain
   first?
3. **What is the current TTL** on the apex `A` and `www` records? If it is high
   (e.g. 3600s or more), please lower it to **300 seconds now**, a few hours
   before the switch, so the change propagates quickly and can be reverted
   quickly.
4. **Confirm in writing that Google Workspace mail must be preserved** and that
   the MX and SPF records will not be touched. If there are mail aliases,
   forwarders or sending services configured on `62.56.249.86`, tell us — the
   SPF record lists that IP as a permitted sender, so something may be sending
   mail from the web server.

Then, for completeness:

5. **Should the existing WordPress site stay reachable** after the switch — for
   example at `old.spekegroup.com` or `legacy.spekegroup.com` — so you keep
   access to its admin and content? If so we need a subdomain record pointing
   at `62.56.249.86`, created **before** the apex changes.
6. **Who holds the current SSL certificate** and how is it renewed? (On Vercel,
   certificates are issued and renewed automatically once the domain is
   pointed, so nothing is needed from you — but we should know what will lapse
   on the old host.)
7. **Are there any URLs on the current site that must keep working** — printed
   on brochures, used in advertising, linked from booking partners, or ranking
   in Google? Send us the list (or the current `sitemap.xml`) and we will set up
   redirects so no link breaks.
8. **Is anything else served from spekegroup.com** that we might not have seen —
   a booking engine, a webhook endpoint, a payment callback, a tracking script,
   a scheduled job, or email templates linking to files on that server?
9. **Are any of the other group domains** (spekehotel.com, kabiracountryclub.com,
   forest-cottages.com, dolphinsuites.co.ug, bukotoheights.com) meant to move at
   the same time, or is this spekegroup.com only?

---

## 6. How the switch would run on the day

1. You lower the TTL on the two records to 300s (ideally a few hours ahead).
2. We add `spekegroup.com` and `www.spekegroup.com` to the hosting project and
   send you the exact `A` and `CNAME` values.
3. If you want the old site kept, you first create `old.spekegroup.com` →
   `62.56.249.86` and confirm it loads.
4. You change the two records. Nothing else.
5. Within a few minutes we confirm together: the new site loads on
   `https://spekegroup.com` and `https://www.spekegroup.com`, the certificate is
   valid, and **a test email to and from a `@spekegroup.com` address still
   works.**
6. Rollback, if needed, is putting `62.56.249.86` back in the apex `A` record —
   which is why the low TTL matters.

Expected visitor-facing downtime: **none**. During propagation some visitors see
the old site and some the new one; both are up throughout.

---

## 7. Contact

Please reply with the answers to section 5, or tell us which parts you would
rather discuss on a call. We can be ready to switch as soon as items 1–4 are
settled.
