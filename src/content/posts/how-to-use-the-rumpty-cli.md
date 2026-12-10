---
title: "Getting Started with the Rumpty CLI"
description: "Install the Rumpty CLI, sign in, and manage VMs, SSH sessions, public URLs, file sync and JSON scripting from one terminal."
publishedDate: 2026-12-10
updatedDate: 2026-12-10
author: "John Chinedu Enechukwu"
authorType: "Person"
cover: "/journal/img/cli-getting-started-social.jpg"
coverWidth: 1200
coverHeight: 630
card: "/journal/img/cli-getting-started-card.webp"
hero: "/journal/img/cli-getting-started-hero.webp"
coverAlt: "A cream terminal window with command lines connected by a white line to an orange server block, on a blue Journal background"
tags:
  - "CLI"
  - "Getting Started"
  - "Terminal"
draft: false
---

RumptyCloud's dashboard is a fine place to click through your VMs, databases and deployments. But when you are doing the same thing for the fifth time this week, or you are three terminals deep in a debugging session, clicking loses to typing. The Rumpty CLI, `rumpty`, puts the whole platform in your terminal: VMs, managed databases, buckets, firewalls, volumes, deployments, load balancers, all with the same commands whether you are on a laptop, a spare VPS, or a CI runner.

In this guide we will install the CLI, sign in, get around your account, create and SSH into a VM, give a service running inside it a public URL, and see how everything doubles as scriptable JSON. Nothing here assumes more than a terminal and a RumptyCloud account.

## What you will need

- A RumptyCloud account and workspace
- A terminal on macOS, Linux or Windows
- About ten minutes

## 1. Install the CLI

One line does it:

```sh
curl -fsSL https://get.rumptycloud.com | sh
```

The script detects your OS and architecture, downloads the matching release, verifies its checksum, and installs the `rumpty` binary to `/usr/local/bin` (it falls back to `~/.local/bin` if that directory is not writable). If you have [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) installed, it also verifies the release signature. Confirm the install:

```sh
rumpty --version
```

Updates are quiet by default: once a day the CLI checks for a newer release and prints a one-line notice in a terminal only, never inside scripts or CI. `rumpty version --check` does the same check on demand. Every release also ships a signed checksum file and build provenance if you like verifying things by hand; the docs cover the full ceremony.

## 2. Sign in

```sh
rumpty login
```

This opens your browser, you approve the sign-in, and the CLI stores a session for later commands. The session, and the short-lived SSH keys `rumpty ssh` caches between runs, live in your OS keychain (macOS Keychain, Windows Credential Manager, or the Secret Service on Linux). On a server or CI runner without a keychain, they are kept in `~/.config/rumpty` readable only by you.

For scripts and CI, you do not want an interactive browser flow at all. Create an API key in the dashboard (or with `rumpty api-key create`) and either pipe it to `rumpty login --token-stdin` or set `RUMPTY_API_KEY`. Check who you are with:

```sh
rumpty whoami
```

## 3. Get around your account

```sh
rumpty workspaces
rumpty vm ls
```

`workspaces` lists every workspace you can reach; `vm ls` shows the VMs in your current one with status badges. For the full picture of one VM, add `get` and its name:

```sh
rumpty vm get web-1
```

That prints its status, spec, zone, private IP, the SSH command to reach it, its open ports and disk use. If you have ever had to guess "did my restart actually finish?", `ops ls` is the answer: it lists recent operations across your workspace, VM starts, deletes, domain changes, with status and age, so you can see what ran and when without opening the dashboard.

## 4. Create a VM and step inside

Two listings pick the ingredients:

```sh
rumpty plans
rumpty images
```

Then create the VM with a name, a plan, an image and the SSH key to log in with:

```sh
rumpty vm create web-1 --plan <plan> --image <image> --ssh-key <uid>
```

The key UID comes from `rumpty ssh-key ls`, which lists your saved public keys. Add `--zone` to pick a specific region (otherwise the platform's default zone applies) and `--wait` to hold the command until the VM is running. Once the VM is up, the obvious next move is:

```sh
rumpty ssh web-1
```

`rumpty ssh` caches short-lived SSH keys between runs, so subsequent connections start immediately; there are no long-lived keys to leak or rotate on your side. To run a single command instead of opening a shell, use `exec`:

```sh
rumpty exec web-1 -- uptime
```

## 5. Give a local service a public URL

Say you have a dev server running on port 3000 inside `web-1` and you want to show it to a teammate. One command:

```sh
rumpty expose web-1 --port 3000 --name demo
```

You get a public HTTPS URL. `rumpty vm expose ls web-1` lists every exposed URL on that VM, and `rumpty unexpose web-1 --name demo` takes one down. One thing to know: the service inside the VM must listen on `0.0.0.0:<port>`. A server bound to `127.0.0.1` only accepts connections from inside the VM itself, and that trips up more people than any other flag.

The reverse shape is just as useful: your database or admin panel listens inside the VM, and you do not want it public at all.

```sh
rumpty port-forward web-1 5433:5432
```

Now `localhost:5433` on your machine talks to port 5432 inside the VM, until you press Ctrl-C. It is the everyday way to reach a database that should never see the internet.

## 6. Files and backups without a ceremony

```sh
rumpty sync ~/sales-reports my-backups
```

The bucket is created on first run, and repeat runs transfer only what changed. Add `--watch` to keep syncing as files change, or `--daemon` to do the same in the background (`rumpty sync status` and `rumpty sync stop` manage it). For one-off copies in either direction, `rumpty cp` between your machine and a VM covers it.

## 7. Script everything

Every listing command takes `-o json`, so anything you can see interactively you can consume from a script, a cron job, or an AI agent:

```sh
rumpty vm metrics web-1 -o json
```

The same goes for `vm ls`, `billing`, `audit ls` and the rest, and `rumpty version --check -o json` reports `latest` and `update_available` so a scheduled job can tell you when it is time to update. If your shell supports it, `rumpty completion` generates the autocomplete script for bash, zsh or fish, and after ten minutes of use you will want it.

## Wrapping up

That is the whole shape of the CLI: one binary, your OS keychain for secrets, the same verbs across VMs, databases, buckets and deployments, and JSON wherever a script might be listening. Start with `login`, `vm ls` and `ssh`, and add the rest as you need them. The full command reference lives at [docs.rumptycloud.com](https://docs.rumptycloud.com/cli/introduction).
## About the author

John Chinedu Enechukwu is a web3 builder, community leader and technical writer based in Nigeria. He is the founder of NextChain, a community that has onboarded more than 200 young Africans into emerging technology, the host of the weekly X Spaces show Encrypt*d Conversations, and the co-founder and CTO of PoulCheck, a WhatsApp-first AI screening service for Nigerian poultry farmers. He organizes tech events across Nigeria and writes about web3, AI and the tools builders actually use as [@The_Real_EJC](https://x.com/The_Real_EJC) on X.
