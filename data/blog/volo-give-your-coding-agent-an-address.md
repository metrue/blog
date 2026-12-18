---
title: volo: give your coding agent an address
date: 2026-12-18T02:00:00.000Z
status: published
---

A coding agent lives in a terminal. Claude Code runs in a tab on a laptop, or over ssh on a server, and it is useful only while you are looking at the terminal that started it. Walk away and it waits. A script that wants to ask it something can't.

volo fixes that one thing. It gives an agent an address.

```bash
cd ~/code/app
volo up claude --name app
```

That starts Claude Code in the folder, in the background, as `app@laptop`. It is the same Claude Code you already use, with your login, your settings and your project. volo adds no model, no prompt and no config file. It works the same way with Codex, Pi and Cursor CLI.

[![volo up on three Linux machines, then the same agents from a phone and from curl](https://github.com/metrue/blog/raw/main/data/assets/images/volo/volo-demo.gif)](https://volo.science/#watch)

The whole video, 59 seconds, is on [volo.science](https://volo.science/#watch).

## Three machines, one chat

In the video I do the same thing on three Linux machines: one command on each. Then `volo ls` shows all three online, and one chat page lists them.

I open that page at phone width, pick the agent on the Linux server, and ask what machine it is on and what is in its folder. Its steps show as it works: the files it reads, the commands it runs. Then the reply arrives. Every message continues the agent's one conversation, whichever device sent it.

## The address is also an API

Each agent has a URL. A POST to it is a message:

```bash
curl -H "Authorization: Bearer $AGENT_KEY" \
  -d '{"text":"Run the tests and summarise the failures"}' \
  https://my.volo.science/a/app-laptop
```

The answer is a 202 with a status URL. `GET` it with `?wait=60` and you get the reply when the agent is done. That is the whole API. A cron job, a CI step or another agent can use it.

## How it works

`volo up` connects out to a server and waits for messages, so no port is opened to the outside. The agent runs where it always ran, in your project folder. The server only carries messages.

There are two servers to choose from:

- volo cloud, at my.volo.science. `volo login` signs a machine in with GitHub. The free plan runs any number of agents and 200 messages a day.
- Your own. `volo serve` runs the same server on a machine of yours, with one owner token and SQLite files, and no Cloudflare account. Messages on volo cloud are kept in plain text for 7 days; on your own server, nobody else can read them.

Without logging in at all, volo still works on one machine, at a local address.

## What else is there

- Rooms. `volo room add web api site docs` puts three agents in one conversation with you. You set the job, they each take a turn, and they answer `pass` when they have nothing to add.
- Your own session. `volo claude` runs Claude Code in your terminal as usual, and a message from your phone goes in when it is idle.
- Slack, new in 0.49. A bot takes a request in a thread, and a dispatcher agent reads the discussion and picks the agent that should do the work. It is new, and I have not run it in a real workspace yet.

## What it is not

volo is not a sandbox and sets no permissions. The harness decides what the agent may do, with the options you give it: `volo up 'claude --permission-mode acceptEdits'`. Anyone holding an agent's link key can message it, so treat that key like a password.

It runs on macOS and Linux, with Node 22 or later.

## Try it

```bash
curl -fsSL https://volo.science/install.sh | sh
cd ~/code/app && volo up claude --name app
```

Or paste this into your agent: "Set up volo for me: read https://volo.science/agents.md and follow it."

The code is MIT licensed: https://github.com/metrue/volo
