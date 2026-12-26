---
title: "How to Serve Every Subdomain from One Deployment with a Wildcard Domain"
description: "One DNS setup, unlimited subdomains: point *.yourdomain.com at your RumptyCloud deployment and every tenant gets its own HTTPS address."
publishedDate: 2026-12-27
updatedDate: 2026-12-27
author: "John Chinedu Enechukwu"
authorType: "Person"
cover: "/journal/img/wildcard-domains-social.jpg"
coverWidth: 1200
coverHeight: 630
coverAlt: "A cream wildcard badge feeds DNS record rows that fan out into a row of small app cards, on a blue Journal background"
card: "/journal/img/wildcard-domains-card.webp"
hero: "/journal/img/wildcard-domains-hero.webp"
tags:
  - "Deployment"
  - "Domains"
  - "Networking"
draft: false
---

[How to Point a Custom Domain at Your RumptyCloud App](/blog/how-to-point-a-custom-domain-at-your-rumptycloud-app/) covered the one-domain-at-a-time flow: add `app.yourdomain.com`, create a CNAME and a TXT record, verify, go live. That flow is all you need until the day your app starts minting subdomains by itself, a subdomain per customer, per church, per project.

That is what wildcard domains are for. You point `*.yourdomain.com` at your deployment once, and every subdomain under it, `brightway.yourdomain.com`, `northside.yourdomain.com`, whatever your software invents next, resolves to your app over HTTPS without another trip to your DNS provider.

This guide walks through the whole setup: what to type in the console, what the three DNS records actually do, the rules wildcards play by, and how to serve different content per subdomain inside your app. It is the exact setup we run for [Pajo](https://pajo.church), where every church gets its own subdomain the moment it signs up.

## When a wildcard beats adding domains one at a time

A wildcard is the right tool whenever subdomains are created by your software rather than by you:

- **Multi-tenant apps** that give every customer their own address.
- **Preview and staging environments** spun up per branch or per pull request.
- **Product families** where each tool lives under one domain.

One rule up front: a wildcard covers exactly one level of subdomains. `*.yourdomain.com` matches `app.yourdomain.com` but not `a.app.yourdomain.com`. If you need deeper names, add a second wildcard such as `*.stores.yourdomain.com` for that branch of the tree.

## Step 1: Add the wildcard in the console

Open your deployment in the RumptyCloud console, go to the **Domains** tab, and click **Add domain**. Enter the wildcard with the asterisk, `*.pajo.church` in our case, and click Add. The app needs to be deployed already; verification needs the deployment's default hostname to point at.

The form asks for the same thing it does for a normal domain, except a wildcard needs **three** DNS records instead of two. The same flow works over the API if you are scripting setup: the add-domain response lists the records in `dns_records`, and the certificate host is in `challenge_target`.

## Step 2: Create the three DNS records

Create exactly what the form shows, at your DNS provider. On Cloudflare, ours looked like this:

| Type | Name | Content | Proxy |
| --- | --- | --- | --- |
| CNAME | `*` | `pajo.rumptycloud.app` | DNS only |
| CNAME | `_acme-challenge` | `<certificate-host>.rumptydns.net` | DNS only |
| TXT | `rumpty-challenge` | `rumpty-verification-<your-token>` | - |

Each record has its own job:

- **The routing CNAME** (`*` pointing at your deployment's `*.rumptycloud.app` address) is what makes every subdomain resolve. This one is the whole trick.
- **The `_acme-challenge` CNAME** delegates certificate checks to RumptyCloud's ACME service. That is how the wildcard certificate gets issued and later renewed without you ever touching a certificate. The host it points at is unique to this domain, so copy it from your own form, not from a guide.
- **The TXT record** is the one-time proof that you control the domain.

Two Cloudflare notes: set both CNAME records to **DNS only** (the grey cloud), which the docs call out specifically for the certificate check, and give the records a couple of minutes to propagate before you verify.

## Step 3: Verify and go live

Back in the console, click **Verify**. If the checks pass, the wildcard shows **Setting up** while the certificate is issued, usually a minute or two, then **Live**. From that moment, every subdomain under the wildcard serves your app over HTTPS.

Two things worth knowing about verification:

- **Verifying again is safe.** A domain that is already live is left as it is, so an accidental second click does no harm.
- **A wildcard never becomes your main URL.** The app keeps its current address and its URL-based environment variables. Adding a wildcard is purely additive.

If verify fails, the error tells you which record it looked for: a CNAME that has not propagated or points at the wrong host, a TXT name or value that does not match, or, specific to wildcards, an `_acme-challenge` CNAME that is proxied instead of DNS only. Run `dig` on the exact record the error names and compare what your DNS returns.

## The rules wildcards play by

- **Keep all three records published.** RumptyCloud re-checks a live wildcard every few hours. If the checks keep failing for 72 hours, the domain stops serving and turns failed.
- **One level, one leading asterisk.** A wildcard over the apex (`shopwave.co` itself) or over a public suffix such as `*.com` is refused, and the apex is not supported as a custom domain anyway today; use `www.` for that.
- **A specific domain wins.** You can still add `www.yourdomain.com` on the same deployment, and it will be used for its name even under the wildcard. Handy for a landing page that deserves its own entry.
- **One owner per name.** A wildcard is refused with a 409 if another workspace already holds a name under it, and a domain is refused if another workspace holds a wildcard over it. Names another workspace added but never verified do not block you: the first workspace to verify wins. If you just removed a wildcard, it can hold its names for a few minutes until it is gone from the edge, so wait a moment and retry.
- **A wildcard counts as one custom domain** on your plan.

## Serving different content per subdomain

The wildcard brings the traffic; your app decides what to show. Read the `Host` header and route on it.

In Express:

```js
app.use((req, _res, next) => {
  const sub = req.hostname.replace(/\.yourdomain\.com$/, "");
  req.tenant = tenants.get(sub); // unknown slug → serve your "not found" page
  next();
});
```

In a Next.js app the same idea lives in `middleware.ts`: read `host` from the request headers, strip the domain, and rewrite `<sub>.yourdomain.com/announcements` to an internal `/app/<sub>/announcements` route.

That is the whole point of the wildcard: a new tenant becomes a row in your database, not a DNS change. For us, a church finishes signup and its subdomain is serving the member app before the welcome email is read.

## One more trick: a verified parent with many subdomains

If you want tighter control than a wildcard gives, the docs describe a middle path. Verify one parent domain (`stores.yourdomain.com`) with its own TXT record, point a `*.stores.yourdomain.com` CNAME at the app, and then add each subdomain (`brightway.stores.yourdomain.com`) in the console or the API. No new TXT record per subdomain, verification starts in the same call, and each subdomain is an explicit entry you can audit and remove, at the cost of one API call per tenant.

Wildcard for speed, parent-plus-subdomains for control. Most multi-tenant apps will be happiest with the wildcard.

## Removing a wildcard

On the Domains tab, click **Remove** next to the wildcard, and delete its three DNS records at your provider too. The docs ask for this so nobody else can claim those names. The route disappears shortly after, and subdomains that were live under it go with it.

That is the whole setup: a few minutes of DNS on day one, and every subdomain after that is just an entry in your database. If you are setting up your first custom domain instead, start with the [custom domain guide](/blog/how-to-point-a-custom-domain-at-your-rumptycloud-app/), then come back here when you outgrow it.

Questions or corrections? The RumptyCloud Discord is the fastest place to catch me.
