---
title: "Custom Domains from the Terminal with the Rumpty CLI"
description: "Attach your own domain to a RumptyCloud VM from the terminal: add the domain, create the DNS records, verify them and go live."
publishedDate: 2026-12-10
updatedDate: 2026-12-10
author: "John Chinedu Enechukwu"
authorType: "Person"
cover: "/journal/img/cli-domains-social.jpg"
coverWidth: 1200
coverHeight: 630
card: "/journal/img/cli-domains-card.webp"
hero: "/journal/img/cli-domains-hero.webp"
coverAlt: "A cream globe and address bar connected by a white line to an orange server block, on a blue Journal background"
tags:
  - "CLI"
  - "Domains"
  - "Networking"
draft: false
---

For a demo, the public URL `rumpty expose` gives your VM is all you need. The moment real users arrive, your product should live on its own name. You can wire a custom domain up in the dashboard, and our guide on [pointing a custom domain at your app](https://blog.rumptycloud.com/blog/how-to-point-a-custom-domain-at-your-rumptycloud-app/) covers that. But domains are a terminal-shaped problem: you add the domain, the CLI tells you exactly which DNS records to create, you create them at your registrar, and one command verifies them and puts the domain live. This guide walks that loop with the `rumpty` CLI.

If you have not installed the CLI yet, the [getting started guide](https://blog.rumptycloud.com/blog/how-to-use-the-rumpty-cli/) covers the one-line install and `rumpty login`.

## What you will need

- A VM running on RumptyCloud
- A domain you control, at any registrar or DNS provider
- The Rumpty CLI installed and signed in

## 1. Add the domain to your VM

```sh
rumpty vm domain add web-1 app.example.com
```

The CLI registers the domain against the VM and prints the DNS records you need to create. Nothing is live yet; the domain sits in a pending state until its records exist and verify.

You can attach more than one domain to the same VM, which is how an app and its API end up on one machine: `app.example.com` and `api.example.com` both pointing at `web-1`.

## 2. Create the DNS records

Take the records the command printed and create them wherever the domain's DNS lives: your registrar, Cloudflare, or a hosted zone. Do not round values or guess types; copy them as printed, since a wrong record is the most common reason a domain sits pending.

DNS propagation is the one part no command can rush. Records often show up in minutes, but some providers take longer.

## 3. Verify and go live

```sh
rumpty vm domain verify web-1 app.example.com
```

One command checks the DNS and, when everything resolves, puts the domain live. If a record is missing or has not propagated yet, the command tells you which one, so you fix exactly that and run it again. You are not debugging a mystery; you are clearing a checklist the CLI reads to you.

## 4. Keep an eye on the list

```sh
rumpty vm domain ls web-1
```

This lists every domain attached to the VM with its verification status, and `-o json` gives you the same list for scripts or CI. When a domain is no longer needed:

```sh
rumpty vm domain rm web-1 old.example.com
```

It asks you to confirm before removing; `--yes` skips the prompt in scripts.

## Wrapping up

The whole loop is four commands: `add` to register and get your records, create the DNS, `verify` to go live, `ls` to keep the picture straight. Between the CLI's explicit record list and its verify step, the usual custom-domain mystery shrinks to a checklist. The full command reference lives at [docs.rumptycloud.com](https://docs.rumptycloud.com/cli/introduction).
## About the author

John Chinedu Enechukwu is a web3 builder, community leader and technical writer based in Nigeria. He is the founder of NextChain, a community that has onboarded more than 200 young Africans into emerging technology, the host of the weekly X Spaces show Encrypt*d Conversations, and the co-founder and CTO of PoulCheck, a WhatsApp-first AI screening service for Nigerian poultry farmers. He organizes tech events across Nigeria and writes about web3, AI and the tools builders actually use as [@The_Real_EJC](https://x.com/The_Real_EJC) on X.
