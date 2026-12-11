# Connect Claude Duet to your Windows PC

This skill connects Claude Duet to Claude Code on your Windows PC, so Duet can message sessions there with your approval. It works through Claude Code Remote Control. It walks you through installing Claude Code, signing in, and starting and checking `claude remote-control`. Unofficial, not made by Anthropic.

The same setup also lets your phone or a browser reach the PC, and may work for other cloud assistants; check yours.

## How it works

Anthropic's pages describe Remote Control for claude.ai/code and the Claude phone app. They do not mention this use with a cloud assistant. What follows is reported from our own use with Claude Duet, as of December 2026. Check whether another assistant can do the same.

- Once `claude remote-control` runs, the PC shows up to Claude Duet as a connected computer. It can list your Claude Code sessions and their status, and read a session's events.
- To message a session, it tries a direct send. So far this has always needed your approval. A card shows the session and the whole message. Only your Allow sends it. The session then receives it as your own message.
- The session acts under its own permission mode on the PC. Claude Duet cannot approve its prompts or change its mode.
- Claude Duet is told when the session stops working on a message. It then reads the transcript and relays the result. The session cannot message Claude Duet first.
- Claude Duet can offer to start a new session on the PC. You pick the folder and press Start.
- Closing the window or restarting the PC ends the link. Sleep takes it offline, and it may reconnect by itself.

## You need

- A Windows PC, internet, a normal PowerShell window, and an eligible Claude account. Read the [Remote Control requirements](https://code.claude.com/docs/en/remote-control).
- Around 15 minutes if the prerequisites are ready. A phone or browser on the same account can check the connection.
- A folder you are allowed to expose, free of secrets and data you cannot share. Tools can reach beyond that folder.

## Install the skill

Download or copy this repository to your PC. Open its `skills` folder and copy the entire `connect-duet-to-pc` folder, including `references`, into `.claude/skills/` inside the project folder where you will start Claude Code. Create those folders if absent. For all projects, the [official skills guide](https://code.claude.com/docs/en/skills) also describes a personal skills location. In Claude Code, start a new session and type `/connect-duet-to-pc`. Or read `skills/connect-duet-to-pc/SKILL.md` directly and follow it yourself.

The guide includes installing Claude Code, sign-in, trust, a connection and a stop check. A person must handle sign-in, trust and permission prompts. See [safety](skills/connect-duet-to-pc/references/safety.md) first.

## What it doesn't do

It does not give a cloud assistant access automatically, bypass approvals, or keep the PC awake for you. It does not start the connection on boot. While the PC sleeps it is offline; after a short sleep it may reconnect, but check the window and restart the connection if it stopped. Closing the window or restarting the PC ends it. A relayed request is not approval to delete, spend, send, or publish.

## What has and hasn't been tested

Reported tested on one Windows 11 PC: installation, a missing-PATH issue and the full-path workaround, sign-in, folder trust, starting Remote Control, and seeing it running and online. Also once, in December 2026: Claude Duet sent a read-only question ("What folder are you in? Don't change anything.") to a session started with `claude remote-control`. The user allowed it on a card, the session answered with the right folder and changed nothing, and Claude Duet read the reply.

Not tested: approving or refusing an action through the link (the second half of step 9), starting a new session from a cloud assistant, other cloud assistants, the PATH settings steps, the switch-off steps, other Windows versions, and the skill installed and run as a skill.

[Official setup](https://code.claude.com/docs/en/setup) · [Remote Control](https://code.claude.com/docs/en/remote-control) · [Skills](https://code.claude.com/docs/en/skills)
