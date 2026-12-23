---
title: "What Is a CLI and Why Use the Rumpty CLI"
description: "A plain guide to what a CLI is, how to read a command, and the Rumpty CLI features that make deploys repeatable, scriptable and harder to mess up."
publishedDate: 2026-12-20
author: "Olumide Michelle"
authorType: "Person"
cover: "/journal/img/what-is-a-cli-social.jpg"
coverWidth: 1200
coverHeight: 630
card: "/journal/img/what-is-a-cli-card.webp"
hero: "/journal/img/what-is-a-cli-hero.webp"
coverAlt: "A cream command bar split into orange, green and yellow blocks with labelled pins on a blue Journal background"
tags:
  - "CLI"
  - "Automation"
  - "Deployment"
draft: false
---

If you've ever followed a setup guide you've probably used a CLI already. You copied a command into a terminal, pressed enter and hoped for the best.

So in this post I'll explain what a CLI actually is, why developers still use it so much and what the Rumpty CLI can do for you.

## What is a CLI

CLI means Command Line Interface.

It's basically a way to control a program by typing commands instead of clicking buttons. That's really all it is.

People mix up three words here a lot so let's quickly clear that up.

The **terminal** is the window you type in.

The **shell** is the program inside that window that reads what you typed. Bash, Zsh and PowerShell are shells.

The **CLI** is the set of commands a specific tool gives you. `git` has one. `npm` has one. `rumpty` has one.

So when someone tells you to use the CLI they mean open a terminal and type that tool's commands.

## How to read a command

Commands can look pretty confusing at first but they make a lot more sense once you break them up. Here's a real one

```bash
rumpty deploy --plan deploy-tiny --port 3000 --yes
```

`rumpty` is the program.

`deploy` is what you want it to do.

`--plan deploy-tiny` is a flag with a value. It says use this plan.

`--port 3000` is another flag. It says the app listens on port 3000.

`--yes` is a flag with no value. It says don't ask me questions and use the defaults.

And honestly most commands follow that same pattern. Program, action, then flags.

There are a few more things you'll see now and then.

**Short names.** In the Rumpty CLI `ws` means `workspaces` and `lb` means `load-balancer`. Because nobody wants to type `load-balancer` fifty times a day.

**The double dash.** In `rumpty exec my-vm -- uptime` everything after `--` is the command that runs on the VM. It tells the CLI to stop reading flags and pass the rest along.

**Help.** When you're not sure what to type add `--help`. Every command explains itself

```bash
rumpty deploy --help
```

You really don't need to memorise flags. Everyone checks `--help` all the time, even people who've used a tool for years.

## Why people still use the CLI

Don't get me wrong dashboards are great for looking around and seeing what you have.

But you rarely deploy just once. You deploy from your laptop, then from CI, then a teammate needs to do it, then you need to do it again weeks later and you've forgotten how.

A dashboard is good for looking at things. A CLI is good for doing the same thing the same way every time.

### You can share the exact steps

Trying to explain which tabs and buttons to click is hard to follow and really easy to get wrong. We've all sent those long step by step messages.

A command is exact. You just send it to your teammate and they get the same result.

### It works in scripts and CI

Nobody is clicking buttons inside a CI pipeline. That's exactly what the CLI was built for.

The Rumpty CLI has what a pipeline needs.

`RUMPTY_API_KEY` and `RUMPTY_WORKSPACE` handle login and workspace without a browser.

`--yes` skips the questions so your pipeline doesn't just sit there forever waiting for an answer.

`--json` on a deploy prints one clean result at the end that a script can read.

`--detach` starts a deploy and gives you your terminal back straight away.

### It works with other tools

Most read commands can give you JSON

```bash
rumpty deploy ls -o json
```

You can pass that into `jq` or a script or pretty much anything. The output is made for machines to read as well as people.

### It's quicker

Stopping a VM in the dashboard means finding the page, finding the VM, clicking stop and confirming.

In the terminal it's just one line

```bash
rumpty vm stop my-vm
```

## The Rumpty CLI helps you avoid mistakes

Okay this is honestly the part I like most. The CLI has checks built in for the mistakes we all make all the time.

### It won't upload your secrets

Folder deploys refuse to upload files that look like secrets. That includes `.env` files, `.pem` and `.key` files, SSH keys and an `.npmrc` with a token inside.

If it finds one it stops and tells you which file. Nothing leaves your machine.

So if you forgot to add your `.env` to `.gitignore` again the CLI catches it for you.

### You can preview before you change anything

See what a deploy would upload without uploading it

```bash
rumpty deploy --dry-run
```

See what changed compared to what's live

```bash
rumpty deploy diff
```

Preview a folder sync to a bucket

```bash
rumpty sync ~/photos my-backups --dry-run
```

### Dangerous commands ask first

Deleting things asks you to confirm. Deleting a VM makes you type the VM's name.

It's one extra step and yeah it can feel a bit annoying but it stops you deleting the wrong thing.

### Database queries are read only

```bash
rumpty db query prod-db "SELECT count(*) FROM users"
```

The server refuses writes from this command. So you can poke around production data without that little fear of changing something by accident.

### Rollback is one command

If a deploy goes wrong you can just go back to a run that worked

```bash
rumpty deploy rollback hello-rumpty --run <run-id> --yes
```

It reuses the old image so there's no rebuild and no waiting.

## It's not just for deploys

Once you get the hang of the pattern you can manage most of RumptyCloud from the same terminal.

SSH into a VM without managing keys

```bash
rumpty ssh my-vm
```

Run one command on a VM

```bash
rumpty exec my-vm -- uptime
```

Reach a private database on a VM from your laptop

```bash
rumpty port-forward my-vm 5432:5432
```

Copy files to a VM

```bash
rumpty cp ./app.tar.gz my-vm:/tmp/
```

List your databases and buckets

```bash
rumpty db ls
rumpty bucket ls
```

Check your bill

```bash
rumpty billing
```

See how it's the same pattern every time? Pick the thing, pick the action, add flags.

## Your AI assistant can use it too

AI coding tools like Cursor and Claude Code can manage infrastructure for you. They just need a safe way to connect to your account.

The Rumpty CLI sets that up in one line

```bash
rumpty mcp install cursor
```

It writes the config for your editor. When it connects you approve what the assistant is allowed to do in your browser.

There's a full guide on this in [How to Use Rumpty MCP](/blog/how-to-use-rumpty-mcp/).

## When the CLI is not the answer

Now to be fair the terminal isn't perfect.

It's harder to find things. A dashboard shows you what exists. A CLI expects you to know what to type.

It's also easy to paste a destructive command without reading it properly. We've all done it at least once.

It's not good for visual things. Charts and metrics are easier to read in a dashboard.

So my rule is pretty simple. Use the dashboard to look around and use the CLI for things you'll repeat or share.

RumptyCloud has both and they manage the same resources. Use whichever one fits the job.

## Learn it in 20 minutes

If you want to get comfortable with it quickly here's what I'd do.

Install it

```bash
curl -fsSL https://get.rumptycloud.com | sh
```

On Windows

```powershell
irm https://get.rumptycloud.com/install.ps1 | iex
```

Log in and pick your workspace

```bash
rumpty login
rumpty ws use acme
```

Swap `acme` for your workspace slug. Run `rumpty ws` to see yours.

Start with commands that only read things. They can't change anything so you can't break anything

```bash
rumpty deploy ls
rumpty vm ls
rumpty db ls
```

Turn on tab completion so VM names and workspaces fill in for you. It saves you from a lot of typos

```bash
rumpty completion zsh > "${fpath[1]}/_rumpty"
```

That one is for zsh. Swap in `bash` or `fish` if that's what you use.

Then deploy something small. The step by step guide is in [How to Deploy From Your Terminal With the Rumpty CLI](/blog/how-to-deploy-from-your-terminal-with-the-rumpty-cli/).

## Wrapping up

The CLI is best at the repetitive stuff like deploying, sharing steps and automating. The Rumpty CLI does all of that and quietly catches a lot of common mistakes along the way.

So go ahead and open a terminal, run `rumpty --help` and try deploying something small. That's honestly the best way to learn it.

Full docs are at [rumptycloud.com/docs/cli](https://rumptycloud.com/docs/cli/introduction).
