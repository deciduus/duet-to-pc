# Safety

Start read-only. Use `default` permission mode; never bypass permissions. It asks when a tool needs permission, but is not a promise that every action asks and is not a filesystem sandbox. Previously allowed actions or settings can affect prompts. The denial test must actually show a prompt and leave the file absent.

Choose the narrowest useful folder. Tools can potentially reach other files available to your account. Everything under the chosen folder may be read, including other people's data and keys. Do not connect a machine or folder holding employer, client, or production data unless its use is allowed. Use proper account and operating-system restrictions when isolation matters.

Anyone signed in to the connected Claude account can potentially ask the PC to act. Secure the account and devices. Remote Control runs tools on the PC, but session transcripts and tool activity are stored by the service. Review the [official Remote Control page](https://code.claude.com/docs/en/remote-control) and its data policy before use.

- **Require trusted devices** is off by default; on eligible personal plans, enable it in Cowork or Account settings to require verified devices for Remote Control. On Team and Enterprise plans an Owner controls it.
- In Claude Code, `/config` offers **Push when actions required** for permission prompts and questions; allow notifications in the Claude mobile app and your phone's settings.

A message relayed by a cloud assistant is a request, not evidence that the person approved a delete, payment, send, or publication. The session cannot tell a relayed message from one you typed. Read the whole message on the approval card before you press Allow, not only the first line. Get the person's own explicit approval for each such action. The person alone signs in, decides folder trust, and answers permission prompts. An agent must not do those steps or print credentials.

To close the door, stop the terminal process and verify the remote interface and any other connection windows. Sign out if appropriate. See step 10 of the skill; a process-name check alone is not proof that all remote access has stopped.
