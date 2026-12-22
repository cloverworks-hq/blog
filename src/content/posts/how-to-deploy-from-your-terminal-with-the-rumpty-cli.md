---
title: "How to Deploy From Your Terminal With the Rumpty CLI"
description: "Install the Rumpty CLI, log in, deploy a folder to a live URL, then update, roll back and clean up without opening the dashboard."
publishedDate: 2026-12-20
author: "Olumide Michelle"
authorType: "Person"
cover: "/journal/img/rumpty-cli-deploy-social.jpg"
coverWidth: 1200
coverHeight: 630
card: "/journal/img/rumpty-cli-deploy-card.webp"
hero: "/journal/img/rumpty-cli-deploy-hero.webp"
coverAlt: "A cream terminal window connected by a line to an orange app square on a blue Journal background"
tags:
  - "CLI"
  - "Deployment"
  - "Node.js"
draft: false
---

Deploying from the dashboard is honestly fine the first time.

The problem is the second time. You can't quite remember which options you picked so you just end up clicking around again until it looks right.

With the Rumpty CLI you basically deploy with one command. Then next time you just run that same command again and get the same result.

In this guide we'll go from nothing to a live app in about ten minutes. After that we'll update it, roll it back and clean up after ourselves.

## What you need

A RumptyCloud account with at least one workspace.

A terminal. Any one works really.

CLI version v1.2.0 or newer since that's when folder deploys were added. You don't really need to worry about this though because the install below gets you the latest version anyway.

## Step 1. Install the CLI

On macOS or Linux run this

```bash
curl -fsSL https://get.rumptycloud.com | sh
```

On Windows open PowerShell and run this

```powershell
irm https://get.rumptycloud.com/install.ps1 | iex
```

The installer checks the download is legit before it installs anything so you're not just running some random file.

Now check it worked

```bash
rumpty --version
```

If you see a version number you're good.

If you get `command not found` don't panic. Just close your terminal and open a new one. The terminal you already had open doesn't know about the new install yet and this one gets everybody.

## Step 2. Log in

```bash
rumpty login
```

The CLI shows you a code and opens your browser.

Make sure the code in the browser matches the one in your terminal. Then click **Approve sign-in** and you're in.

Your terminal will say `Logged in as` followed by your username.

If the browser doesn't open run `rumpty login --no-browser` and open the link yourself.

### Logging in from CI

Now CI is a bit different because there's no browser and obviously nobody sitting there to click approve.

So create a personal API key in your profile and pass it in like this

```bash
printenv RUMPTY_API_KEY | rumpty login --token-stdin
```

Doing it this way keeps the key out of your shell history. Which is nice because nobody wants their API key showing up when they press the up arrow.

## Step 3. Pick your workspace

See every workspace you have access to

```bash
rumpty ws
```

Set one as your default so you don't have to type it on every command

```bash
rumpty ws use acme
```

Replace `acme` with your own workspace slug. I'm using `acme` all through this post so just swap it everywhere you see it.

To check which workspace you're in

```bash
rumpty ws current
```

It shows the workspace and why it was picked. I'd run it before you deploy just so you know you're not about to ship into the wrong one.

## Step 4. Make a small app

We need something to deploy so let's just make a tiny app real quick.

```bash
mkdir hello-rumpty
cd hello-rumpty
```

Create `server.js`

```js
const http = require("node:http");

const port = Number(process.env.PORT || 3000);
const greeting = process.env.GREETING || "Hello from the Rumpty CLI!";

http
  .createServer((req, res) => {
    res.writeHead(200, { "content-type": "text/plain; charset=utf-8" });
    res.end(`${greeting}\n`);
  })
  .listen(port, "0.0.0.0", () => {
    console.log(`listening on 0.0.0.0:${port}`);
  });
```

Create `package.json`

```json
{
  "name": "hello-rumpty",
  "private": true,
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": ">=20"
  }
}
```

That's literally two files and no dependencies so there's nothing to install.

One thing to notice here. The app listens on `0.0.0.0` and not `127.0.0.1`.

This actually matters a lot. If your app only listens on localhost the platform can't reach it. So it runs perfectly on your laptop and then just doesn't work after you deploy it and you have no idea why.

## Step 5. Do a dry run first

Before you deploy anything run this inside the folder first

```bash
rumpty deploy --dry-run
```

It lists every file that would be uploaded and the total size. Nothing actually gets uploaded so it's completely safe to run.

For our app you should only see `package.json` and `server.js`.

Now this next bit is my favourite. The CLI won't upload files that look like secrets. That means `.env` files, `.pem` files, SSH keys and an `.npmrc` with a token in it.

Pretty much all of us have a `.env` sitting in almost every project. If yours isn't ignored the CLI stops and tells you before anything leaves your laptop.

It also skips `.git` and `node_modules` and anything in your `.gitignore`.

## Step 6. Deploy

Okay now for the actual deploy

```bash
rumpty deploy --plan deploy-tiny --port 3000 --yes
```

Here's what each part means

`--plan deploy-tiny` picks the plan. Yours might have a different name. Run plain `rumpty deploy` once and it lists the plans and prices your workspace can use.

`--port 3000` tells the platform which port your app listens on.

`--yes` accepts the defaults so it doesn't stop to ask questions. The app name defaults to the folder name so it will be called `hello-rumpty`.

The CLI uploads your folder, builds it and shows the build log in your terminal. Then it prints your URL.

Open it and you should see

```text
Hello from the Rumpty CLI!
```

And that's it. Your app is live on the internet and you didn't open the dashboard even once.

### The new .rumpty folder

After the first deploy you'll see a `.rumpty/project.json` file in your folder.

It links this folder to the app. There are no secrets in it. You can commit it so your teammates deploy to the same app.

Next time you run `rumpty deploy` from this folder it goes straight to the same app without asking anything.

If you ever want to start fresh just delete that file and deploy again.

## Step 7. Check on it

See all your deployments

```bash
rumpty deploy ls
```

See the details of this one

```bash
rumpty deploy get hello-rumpty
```

Now there are two kinds of logs and honestly it's really easy to mix them up.

Build logs show what happened while your app was being built

```bash
rumpty deploy logs hello-rumpty
```

App logs show what your app prints while it's running

```bash
rumpty deploy logs hello-rumpty --app
```

So if the deploy failed check the build logs. If the deploy worked but the app is acting up check the app logs instead.

Press Ctrl-C to stop watching.

## Step 8. Ship an update

There are two ways to update the app.

### Change the code

Open `server.js` and change the greeting

```js
const greeting = process.env.GREETING || "Hello from version two!";
```

Then from the same folder run

```bash
rumpty deploy
```

You don't need any flags this time because the folder already remembers which app it belongs to.

Just a heads up though. It uploads the folder exactly as it is right now. That includes changes you haven't committed and yes any `console.log` you forgot to take out.

### Change an environment variable

If you don't feel like touching the code you can set a variable instead

```bash
rumpty deploy env set hello-rumpty GREETING="Shipped from the terminal"
```

This saves the variable and redeploys the app. Wait for it to finish and refresh the page.

To see your variables

```bash
rumpty deploy env ls hello-rumpty
```

The values are hidden by default. Add `--reveal` if you want to see them. Just maybe don't do that while you're sharing your screen.

If you have a `.env` file to load use this so the values don't end up in your shell history

```bash
rumpty deploy env set hello-rumpty --from-stdin < .env
```

## Step 9. Roll back

Say version two has a bug and you need the old one back. It happens to all of us.

List your past runs

```bash
rumpty deploy runs hello-rumpty
```

Copy the ID of a run that worked and roll back to it

```bash
rumpty deploy rollback hello-rumpty --run <run-id> --yes --follow
```

Rollback doesn't rebuild anything. It just reuses the image from that run so it's really quick. Which is exactly what you want when something is broken.

## Step 10. Check what changed before you deploy

This compares your local folder with what's live right now

```bash
rumpty deploy diff
```

If you only want the file names

```bash
rumpty deploy diff --name-only
```

It's a really good habit before any deploy you're not too sure about.

## Step 11. Clean up

When you're done delete the app

```bash
rumpty deploy rm hello-rumpty
```

It asks you to confirm. Add `--yes` to skip that.

This deletes the app and everything with it and you can't undo it. So please double check the name first.

And do actually delete your test apps when you're done with them. They're very easy to forget about and they just sit there.

## When things go wrong

**`rumpty: command not found`**

Open a new terminal. On Windows reopen PowerShell.

**`choose a plan with --plan; there is no terminal to ask on`**

You're running in a script or CI without a plan. Add `--plan` with your plan slug.

**Deploy stopped because of secrets**

The CLI found a file that looks like a secret. Add it to `.rumptyignore` or `.gitignore` and put the real values in env vars with `rumpty deploy env set`.

**Deploy worked but the URL won't load**

Nine times out of ten it's the port. Your app has to listen on the port you passed with `--port` and on `0.0.0.0`. Check `rumpty deploy logs hello-rumpty` to see what happened.

**Something timed out or you closed the terminal halfway**

Check what's still running in the background

```bash
rumpty ops ls
```

## That's it

You installed the CLI, logged in, picked a workspace, deployed a folder, updated it, rolled it back and deleted it. All from your terminal.

The nice thing is every command here also works in a script or CI pipeline. So the next person on your team can run the exact same steps without guessing what you did.

If you're not sure about a flag every command has its own help

```bash
rumpty deploy --help
```

For everything else check the [Rumpty CLI docs](https://docs.rumptycloud.com/cli/introduction).
