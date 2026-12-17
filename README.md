# Mindting

**Your AI team: Claude Code, Codex, Gemini CLI, and local models working together, led by you.**

![Claude proposes a plan in a team session, and Codex reviews it in the same round](images/session-dark.png)

Mindting = Mind (English) + Ting (Norwegian). Inside the app it is still called ai.team. The pictures show an invented project.

**This is a beta.** It is used daily on Windows and was used for two weeks on one Linux PC; expect rough edges, and keep your work under version control. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## 1. What it does

Mindting is a local app that turns the AI apps you already use into one team:

1. **One request, several answers.** The members you lit answer one after another, each seeing what was said before, or discuss it among themselves. No copying between apps.
2. **You decide.** Agreement between members is not a decision; yours is recorded, and they follow it from then on.
3. **You see and control what they do.** Each member has its own permission, and each reply shows its steps: what it read, changed, and ran, and what you allowed or denied.
4. **The team remembers.** Secretaries, for example a local model, write the summaries, and you and the members can search all earlier sessions.
5. **It is yours.** Everything is kept as plain files on your own PC, mostly Markdown.

![A reply with an email ready to copy, the changed files, and the activity beside it](images/activity-dark.png)

## 2. How to use

### 2.1 What you need

1. Windows 11 or Linux on a 64-bit x86 PC. Windows 10 is not tested; there are no programs for macOS or ARM.
2. A current web browser: the app opens in a browser tab.
3. At least one member:

<table>
<tr><th>Member</th><th>Needs</th><th>Can do</th></tr>
<tr><td><a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a>, <a href="https://github.com/openai/codex">Codex CLI</a>, <a href="https://github.com/google-gemini/gemini-cli">Gemini CLI</a></td><td>The app installed, and you signed in there with your own account</td><td>Answer, read and change files, run commands, as far as you permit</td></tr>
<tr><td>A local model through <a href="https://ollama.com">Ollama</a></td><td>Ollama and a downloaded model; no account</td><td>Answer in text and write summaries. It cannot open files or run anything: paste the text it needs</td></tr>
</table>

Mindting starts each app's own, unmodified program on your PC. You sign in in that app, and Mindting never handles your sign-in. What the members use counts against your own plan, and each provider's terms apply to you: check that your plan allows this kind of use.

### 2.2 Download and start

1. Download the program from [Releases](../../releases): `mindting-<version>-windows-amd64.exe` or `mindting-<version>-linux-amd64`.
2. Put it in a folder of your choice and start it; there is nothing to install. On Linux, make it runnable first: `chmod +x mindting-*`. A browser tab opens at `http://127.0.0.1:4747/`.
3. The program is not signed, so Windows SmartScreen may warn about an unknown publisher: *More info*, then *Run anyway*.
4. The first start makes your profile in your home folder, `ai.team/<your user name>`. Everything you work with is in it. Close the last tab and the app stops by itself.

### 2.3 A first round

```mermaid
flowchart LR
  H["You: a request"] --> M1["Speaker 1"]
  M1 --> M2["Speaker 2"]
  M2 --> D["You: the decision"]
  D --> R[("Profile: sessions, decisions, memory")]
  S["Secretary"] -->|"summaries"| R
  R -.->|"searched in later rounds"| M1
```

1. **New project** in the sidebar: choose the folder you work in. It starts with a first team session.
2. **Add a member:** the ＋ at the end of the speaker bar, above the chat box, opens the member catalog. A local model joins as a secretary; to let it answer too, rest on its chip and turn on *Speak*.
3. **Choose who speaks:** click a member's chip to light it or put it out; drag the chips to change the order.
4. **Ask:** write in the chat box and press ➤ (Ctrl+Enter). The lit speakers reply in order; ■ stops them. Type @ to point at a file, a folder, an earlier round, and more.
5. **Discuss:** light the *speaker* label to let the members discuss, and set how many times it goes round at most.
6. **Decide:** write your decision and press *Decision*. Members see it from then on.
7. **Summaries:** light a secretary and the *secretary* label. Each point has an ID you can refer to: δ a decision, π something open, φ a fact, κ a conclusion, λ a file or document.

![A summary: one decision, one open point, two facts, and one file, each with its ID](images/summary-dark.png)

### 2.4 Permissions

You choose what each member may do, in its menu (rest on its chip). The model and the effort are chosen there too:

![The menu of a member, with its permission set to Ask](images/permissions-dark.png)

<table>
<tr><th>Mode</th><th>The member may</th></tr>
<tr><td>None</td><td>See file names only</td></tr>
<tr><td>Read (default)</td><td>Read files; every change or command is refused</td></tr>
<tr><td>Ask</td><td>Change files and run commands after you allow each one</td></tr>
<tr><td>This round</td><td>The same, and your first yes holds for the rest of that reply</td></tr>
<tr><td>Full</td><td>Change files and run commands without asking. Use it only where you can undo everything</td></tr>
</table>

### 2.5 Address and port

Mindting listens on `127.0.0.1:4747`, an address only your own PC can reach. If something else uses it, choose another port in *Profile…*, *This PC*, or start it once with `-port 4800`.

## 3. Privacy

1. Your profile stays on your PC as plain files. Mindting has no account, no server, and sends no usage data.
2. Your requests, and the files a member reads, go to that member's provider, as when you use its app directly. A local model sends nothing out.
3. Mindting itself goes online only to see whether a newer version of an installed member app is published (registry.npmjs.org, every six hours), and when you open a page, install, or download something in the member catalog.
4. **Your profile is private: never put it in a public repository.** It holds full copies of your members' sessions, with everything they read and wrote, and may hold passwords or keys that were in them.
5. To continue a session on another PC, Mindting can put the sessions your profile carries back into the folders where the member apps look for them. *Profile…*, *Member sessions* turns this off.

## 4. Reporting a problem

Open an [issue](../../issues) with the version (it is in the name of the file you downloaded), your system, what you did, and what happened. Do not attach your profile, a session file, or a whole log: copy the few lines that matter, and take out names, paths, and keys first.

## 5. License

Free to use, also at work, and free to share unchanged. You may not sell it, change it, or charge for a product or service whose value comes substantially from it. What you make with it is yours. The [license text](LICENSE) decides; this is only a summary. The included third-party software keeps its own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
