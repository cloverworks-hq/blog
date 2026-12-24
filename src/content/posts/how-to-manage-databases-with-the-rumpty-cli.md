---
title: "Managing Databases from the Terminal with the Rumpty CLI"
description: "Create, inspect, query, back up, restore and resize managed Postgres, MySQL and Redis databases with the Rumpty CLI, and rotate a leaked password with one command."
publishedDate: 2026-12-10
updatedDate: 2026-12-10
author: "John Chinedu Enechukwu"
authorType: "Person"
cover: "/journal/img/cli-databases-social.jpg"
coverWidth: 1200
coverHeight: 630
card: "/journal/img/cli-databases-card.webp"
hero: "/journal/img/cli-databases-hero.webp"
coverAlt: "An orange terminal window connected by a white line to a cream database cylinder with a snapshot beside it, on a blue Journal background"
tags:
  - "CLI"
  - "Database"
  - "Postgres"
draft: false
---

RumptyCloud's managed databases usually start their life in the dashboard: pick an engine, pick a size, create. The console guide on creating a Postgres database covers that path well. But the database's whole working life happens after creation, and that is where the terminal pulls ahead. The Rumpty CLI, `rumpty`, creates, inspects, queries, resizes, backs up and rotates credentials on managed Postgres, MySQL and Redis databases without you opening a browser.

This guide walks that working life. If you have not installed the CLI yet, our [getting started guide](https://blog.rumptycloud.com/blog/how-to-use-the-rumpty-cli/) covers the one-line install and `rumpty login`.

## What you will need

- A RumptyCloud account and workspace
- The Rumpty CLI installed and signed in
- A terminal

## 1. Create a database

Creating one is a single command. You pass a name, an engine, an engine version and a plan:

```sh
rumpty db create sales-db --engine postgres --version 16 --plan <plan>
```

The engines are Postgres, MySQL and Redis. If you are standing a database up from a backup instead, point it at an existing snapshot and you do not need an engine, version or plan:

```sh
rumpty db create sales-db-restored --snapshot <snapshot-uid>
```

MySQL and Redis databases are private by default; add `--public` when you actually need a public hostname and port, and leave it off when you do not.

## 2. Get the connection details

```sh
rumpty db info sales-db
```

That prints where the database lives, its username and its status. The password and the ready-made connection strings are hidden by default; the command says so and shows how to get them:

```sh
rumpty db info sales-db --show-password
```

Feed the connection string into `psql`, a GUI client, or your app's environment:

```sh
psql "postgresql://<user>:<password>@<host>:<port>/<database>"
```

One habit worth keeping: run `db info` without the flag when you only need to check something, and add `--show-password` only when you are about to use it. Details you never printed cannot end up in a screenshot.

## 3. Run queries without leaving the terminal

For quick checks you do not need `psql` at all. `db query` runs one read-only statement against the database and prints the result as a table:

```sh
rumpty db query sales-db "SELECT count(*) FROM orders"
```

For Redis, the statement is a Redis command line, and `--redis-db` picks the logical database from 0 to 15:

```sh
rumpty db query cache-db --redis-db 1 "KEYS session:*"
```

Add `-o json` when you want machine-readable output. It also lifts the table's one quirk: long values are trimmed to keep the table readable, but JSON always carries the full value. A quick count here, a schema check there, and you never had to open a client to answer a question.

## 4. Rotate a leaked credential calmly

A credential ends up in a log, a screenshot or a repo eventually on every team. For a PostgreSQL database, the fix is one command:

```sh
rumpty db rotate-password sales-db
```

It asks you to confirm, generates a new password, prints the new one, and the old one stops working. Pass `--yes` to skip the prompt when a script is doing it. The command is PostgreSQL-only for now; it says so plainly if you point it at MySQL or Redis. The point is not just speed; it is that rotation can be routine instead of a fire drill. Rotate before an incident, not only after one.

## 5. Snapshots: back up before you break

Before a risky migration or a big delete, take a snapshot:

```sh
rumpty db snapshot create sales-db
rumpty db snapshot create sales-db --name pre-migration
```

The CLI waits until the snapshot is ready, so the next command in your script can rely on it. Without a name you get a timestamped default like `sales-db-20261209-1430`. List them any time with `rumpty db snapshot ls sales-db`.

If the migration goes wrong, restoring replaces the database's data with the snapshot's:

```sh
rumpty db snapshot restore sales-db pre-migration
```

It asks you to confirm, because it replaces what is there now. Take a fresh snapshot first if the current data has anything worth keeping.

## 6. Resize when you outgrow the plan

A database that fit in March can be cramped by December. `db resize` moves it to a bigger (or smaller) plan by name or slug:

```sh
rumpty db resize sales-db --plan Seed
```

It confirms before moving, and `--yes` skips that in scripts. Check `rumpty db ls` first to see what you are running.

## Wrapping up

The terminal path does not replace the console; it replaces the round trips. Create once, then live in the CLI: `info` to look, `query` to answer, `rotate-password` to stay safe, snapshots to stay recoverable, and `resize` when the workload grows. The full command reference lives at [docs.rumptycloud.com](https://docs.rumptycloud.com/cli/introduction).
## About the author

John Chinedu Enechukwu is a web3 builder, community leader and technical writer based in Nigeria. He is the founder of NextChain, a community that has onboarded more than 200 young Africans into emerging technology, the host of the weekly X Spaces show Encrypt*d Conversations, and the co-founder and CTO of PoulCheck, a WhatsApp-first AI screening service for Nigerian poultry farmers. He organizes tech events across Nigeria and writes about web3, AI and the tools builders actually use as [@The_Real_EJC](https://x.com/The_Real_EJC) on X.
