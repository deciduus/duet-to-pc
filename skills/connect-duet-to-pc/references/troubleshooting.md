# Troubleshooting

| What you see | Why it may happen | What to do |
| --- | --- | --- |
| `irm` is not recognized | The window may be Command Prompt, not PowerShell. | Open normal PowerShell and repeat step 2. |
| `claude` is not recognized | Its folder may not be on your user PATH. | Repeat step 3, including the full-path check. If that fails, revisit installation. |
| Desktop app is signed in but the CLI is not | The app and CLI sign-ins are separate. | Personally repeat step 4 with the intended account. |
| Trust question appears again | Home-folder trust may not persist. | Personally read and decide the prompt again; prefer a narrower folder. |
| Remote Control exits or is unavailable | Account eligibility, organization settings, trust, network or endpoint restrictions may prevent it. | Read the terminal message and [official requirements](https://code.claude.com/docs/en/remote-control). Do not bypass permissions. |
| Claude Duet does not list the PC | The process may be stopped, or Duet and the PC may be on different accounts. Duet may also not support this for your account. | Check the window shows the server running, confirm both use the same account, then repeat step 8. |
| No session named My PC | The process may be stopped, the network disconnected, or the account different. | Check the local window, network and account; repeat steps 6 and 8 only after confirming there is no existing connection. |
| Offline after sleep or restart | Sleep takes the PC offline; restart ends the process. | After sleep, check the window: it may reconnect on its own. If stopped, or after restart, return to the folder and repeat steps 6 to 8. See step 7 for sleep settings. |
| Folder answer is wrong | Remote Control may have started in another folder. | Stop it, choose the folder again in step 5, and repeat steps 6 to 9. |
| No approval prompt or the denied test created a file | Permission settings or the test may not be as expected. | Stop the connection. Inspect permissions with the person before further work; do not assume it is safe. |
| Process check is inconclusive | The process query only finds matching visible `claude.exe` command lines. | Check open Claude windows and the remote interface too. Stop any connection you recognize yourself. |

Do not paste credentials, full logs, private paths, or settings files into a support request. See the [official setup guide](https://code.claude.com/docs/en/setup) and [Remote Control guide](https://code.claude.com/docs/en/remote-control) for current instructions.
