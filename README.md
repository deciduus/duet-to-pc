# Connect a planner to a PC

A small Claude Code skill that walks a Windows user through starting and checking Claude Code Remote Control. A cloud planner can use the connection only if it can open or relay to that Remote Control session; check your planner. Claude Duet is one example of a planner, not a verified integration here.

## You need

- A Windows PC, internet, a normal PowerShell window, and an eligible Claude account. Read the [Remote Control requirements](https://code.claude.com/docs/en/remote-control).
- Around 15 minutes if the prerequisites are ready. A phone or browser on the same account can check the connection.
- A folder you are allowed to expose, free of secrets and data you cannot share. Tools can reach beyond that folder.

## Install the skill

Download or copy this repository to your PC. Open its `skills` folder and copy the entire `connect-planner-to-pc` folder, including `references`, into `.claude/skills/` inside the project folder where you will start Claude Code. Create those folders if absent. For all projects, the [official skills guide](https://code.claude.com/docs/en/skills) also describes a personal skills location. In Claude Code, start a new session and type `/connect-planner-to-pc`. Or read `skills/connect-planner-to-pc/SKILL.md` directly and follow it yourself.

The guide includes installing Claude Code, sign-in, trust, a connection and a stop check. A person must handle sign-in, trust and permission prompts. See [safety](skills/connect-planner-to-pc/references/safety.md) first.

## What it doesn't do

It does not give a planner access automatically, bypass approvals, or keep the PC awake for you. It does not start the connection on boot. While the PC sleeps it is offline; after a short sleep it may reconnect, but check the window and restart the connection if it stopped. Closing the window or restarting the PC ends it. A relayed request is not approval to delete, spend, send, or publish.

## What has and hasn't been tested

Reported tested on one Windows 11 PC: installation, a missing-PATH issue and the full-path workaround, sign-in, folder trust, starting Remote Control, and seeing it running and online. Not tested: a planner using it end to end, the PATH-edit steps, the harmless and denial tests, shutdown checks, or other Windows versions. The skill packaging itself has not been installed or tested here.

[Official setup](https://code.claude.com/docs/en/setup) · [Remote Control](https://code.claude.com/docs/en/remote-control) · [Skills](https://code.claude.com/docs/en/skills)
