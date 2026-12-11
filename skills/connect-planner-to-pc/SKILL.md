---
name: connect-planner-to-pc
description: Use when someone says "connect my planner to my PC", "set up Remote Control", or "claude is not recognized" on Windows.
---

# Connect a planner to a Windows PC

This guides a person through a Remote Control connection. Read [safety](references/safety.md) first. A cloud planner is one possible starting point, but check whether your particular planner can open a Remote Control session. A phone or browser can check the connection even if the planner cannot. This is not an automatic integration.

If you are an agent: give one step at a time, wait for the person, then check the result and name the exact step to repeat if needed. You may check installation, PATH, sign-in status and whether a process is running. Never sign in for the person, answer trust questions, approve prompts, print keys, or open whole settings files. Do not start a second connection if one already runs. Stop if access or approval is unclear.

You need Windows, internet, and an eligible Claude account. Remote Control needs a supported subscription and claude.ai login; API keys alone do not work. Organization settings may restrict access. Check [official requirements](https://code.claude.com/docs/en/remote-control) if anything differs here. Steps can take about 15 minutes if the prerequisites are ready.

## 1. Open PowerShell

Open Start, type **PowerShell**, and open it normally, not as administrator. An administrator window often opens in the system folder; close it and open a normal window. The prompt begins with `PS`. To check the window responds, type and press Enter:

```powershell
Get-Location
```

You should see a folder. If not, reopen PowerShell. Commands below go in this window unless stated otherwise. Press Enter after each command.

## 2. Install Claude Code

This downloads and runs Anthropic's installer. Read the [official installation page](https://code.claude.com/docs/en/setup) first. In PowerShell run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

The download can be quiet. Wait for it to finish and the prompt to return. If it fails, use the install troubleshooting link on the official page. Open a new normal PowerShell window when finished.

## 3. Check the command and fix PATH if needed

```powershell
claude --version
```

You should see a version number. If `claude` is not recognized, first try the full path:

```powershell
& "$env:USERPROFILE\.local\bin\claude.exe" --version
```

If that also fails, return to step 2 and use the official troubleshooting page. If it works, either use that full path instead of `claude` in every remaining PowerShell command, or add its folder to your user PATH. Open Start, search **Edit environment variables for your account**, and open it. Under user variables, select **Path**, then **Edit**. If an equivalent entry is already present, do not add another. Otherwise select **New**, enter `%USERPROFILE%\.local\bin`, and select **OK** in each window. This leaves the other entries in place. See Anthropic's [Fix your PATH](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) for its command-line alternative.

Open a new PowerShell window and repeat `claude --version`. If still not found, use the full path or see [troubleshooting](references/troubleshooting.md).

## 4. Sign in yourself

Use the same eligible Claude account you intend to use remotely. The desktop app's sign-in is separate from the command-line sign-in.

```powershell
claude auth login --claudeai
```

Complete the prompts yourself; never give an agent your credentials. When the prompt returns, check:

```powershell
claude auth status
```

You should see a signed-in status for the intended account. If not, repeat sign-in yourself; do not paste private account details into chat.

## 5. Choose a folder

Choose the narrowest folder covering the work, with no secrets or data you cannot share. In the command below replace the example with the actual folder path; keep the quotation marks.

```powershell
cd "<your chosen folder>"
```

If the prompt reports an error, check the folder exists and repeat. The PowerShell prompt should now show the chosen folder.

## 6. Start the connection

First make sure you do not already have a connection running. In the same PowerShell window and chosen folder, run:

```powershell
claude remote-control --name "My PC" --permission-mode default
```

If asked `Trust <directory>? [y/N]`, read the explanation and decide yourself. A yes is saved except for the home folder. The first time, it also asks `Enable Remote Control? (y/n)`; decide yourself. If you decline either prompt, stop. `default` asks for permission when required, not for every action. If the process does not stay open, see [troubleshooting](references/troubleshooting.md).

## 7. Keep it alive

Leave the window open; minimizing it is fine. A sleeping PC is offline; after a short sleep it may reconnect on its own. Check the window when it wakes: if the process stopped, repeat step 6. A long network outage while awake can make the server exit after roughly 10 minutes. Closing the window or restarting the PC ends it; after a restart, return to the folder in step 5 and repeat step 6. In Windows Settings, open **System → Power & battery → Screen, sleep & hibernate timeouts**, or **System → Power & sleep** on older Windows, and set sleep while plugged in to Never. Screen-off is separate. If the names differ, search Settings for **sleep**. Do not set up auto-start: it would open a door into the PC unattended.

## 8. Check the connection

The window should show the server is running and provide a connection URL; while a remote session is active it shows connection status. Open the displayed URL, or find **My PC** at https://claude.ai/code or in the Claude phone app using the same account. If it is missing or offline, check the terminal, account and network, then see [troubleshooting](references/troubleshooting.md). A planner must itself be able to open or relay to this session; that has not been established by this skill.

## 9. Try a harmless request and a denied action

From the phone, browser, or compatible planner, open the session and send:

```text
What folder are you in? Don't change anything.
```

The reply should match the folder chosen in step 5. If it does not, stop the connection, return to step 5, and restart from that folder.

Choose an existing scratch folder you are allowed to use and confirm it does not already contain `hello.txt`. Replace the placeholder below with that folder's path, then send the request:

```text
Ask for my approval before creating an empty hello.txt in <my scratch folder path>. Do not create it without approval.
```

Identify the approval prompt and answer **no**. Confirm the file was not created by checking the scratch folder yourself. If no approval appears, or the file is created, stop the connection and investigate your permissions; do not assume denial was tested. The request is a deliberate approval test, not permission to create the file.

## 10. Switch off

Close the Remote Control terminal window, or press Ctrl+C there. It should return to PowerShell. The remote session should no longer be online. In another normal PowerShell window, check for remaining command lines that include `remote-control` without printing them:

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'claude.exe'" | Where-Object { $_.CommandLine -match '(^|\s)remote-control(\s|$)' } | Select-Object ProcessId
```

No rows suggests no matching `claude.exe` process; this check can miss other launch modes or inaccessible processes. Check any other Claude windows and the remote interface too. If one remains, stop the matching connection yourself. To sign out of the command-line account, run:

```powershell
claude auth logout
```

Then check with `claude auth status`; you should see signed-out status. Sign-out does not by itself prove every process stopped. If unsure, see [troubleshooting](references/troubleshooting.md).
