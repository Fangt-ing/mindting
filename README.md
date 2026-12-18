# Mindting

**AI team: let Claude Code, Codex, Gemini CLI, and local models work together, with shared memory and without switching apps.**

Let Claude Code write and Codex review, compare the answers of several models to one question, and keep one shared memory across your AI coding sessions, with you approving what they change.

![Claude proposes a plan in a team session, and Codex reviews it in the same round](images/session-dark.png)

Mindting = Mind (English) + Ting (Norwegian). Inside the app it is still called ai.team. The pictures show an invented project.

**This is a beta.** It is tested mostly on Windows and only briefly on Linux; expect rough edges, and keep your work under version control. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## 1. What it does

Mindting is a local app for Windows and Linux that turns the AI coding agents you already use into one multi-agent team, with you in the loop:

1. **One request, several answers.** The members you lit answer one after another, each seeing what was said before, or discuss it among themselves. No copying between apps.
2. **You decide.** Agreement between members is not a decision; yours is recorded, and they follow it from then on.
3. **You see and control what they do.** Each member has its own permission, and each reply shows its steps: what it read, changed, and ran, and what you allowed or denied.
4. **The team remembers.** Secretaries, for example a local model, write the summaries, and you and the members can search all earlier sessions.
5. **It is yours.** Everything is kept as plain files on your own PC, mostly Markdown.

![A reply with an email ready to copy, the changed files, and the activity beside it](images/activity-dark.png)

## 2. How to use

### 2.1 What you need

1. Windows 11 or Linux on a 64-bit x86 PC. Windows 10 is not tested; there are no programs for macOS or ARM for now, as I have no such devices to test them on.
2. A current web browser: the app opens in a browser tab.
3. At least one member:

<table>
<tr><th>Member</th><th>Needs</th><th>Can do</th></tr>
<tr><td><a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a>, <a href="https://github.com/openai/codex">Codex CLI</a>, <a href="https://github.com/google-gemini/gemini-cli">Gemini CLI</a>; other sources are to come</td><td>The app installed, and you signed in there with your own account</td><td>Answer, read and change files, run commands, as far as you permit</td></tr>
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

### 2.5 Shared memory and cost

1. **Shared memory.** Every request, reply, and decision is recorded in the team session as plain files. All members follow the same team rules and search the same record, so what one member worked out, the others can find, whichever app they run in. Secretaries can also write short summaries for you to read.
2. **Meaning index (recommended).** Without it, the search finds text by its words only; with it, also by what it means, in any language the model knows. A small embedding model writes the index on your own PC, in the background; it uses no subscription tokens. To set it up, install [Ollama](https://ollama.com), add an embedding model as a secretary from the member catalog (2.3), and keep the *secretary* label lit. Choose the model by your PC:

<table>
<tr><th>Your PC</th><th>Model in the catalog</th><th>Download</th></tr>
<tr><td>No graphics card</td><td>Qwen3 Embedding 0.6B, or Nomic Embed Text (mainly English)</td><td>0.64 GB, 0.27 GB</td></tr>
<tr><td>A graphics card with less than 6 GB of memory</td><td>Qwen3 Embedding 4B</td><td>2.5 GB</td></tr>
<tr><td>A graphics card with 6 GB of memory or more</td><td>Qwen3 Embedding 8B</td><td>4.7 GB</td></tr>
</table>

3. **Coming back after a pause.** A model keeps nothing between calls: each call sends the whole conversation again. A provider may keep a recent conversation in a cache, which makes sending it again cheaper. How long each provider keeps it is not known here. When a member with a long conversation has been idle for a while, Mindting starts a new conversation for it with the latest rounds, the summary, and its work notes, instead of paying for the whole old one again; the rest it finds by searching. The old conversation is kept, and you can resume it from the member's menu.
4. **Your subscriptions.** The members run on your own accounts and plans, through their providers' own apps. Mindting charges nothing on top and never handles your sign-in. A member signed in with an API key is billed per use by its provider.
5. **What each reply cost.** Each reply shows its tokens, an estimated cost at API list prices (not what a subscription bills), and how much of your 5-hour and weekly limits is left, as far as the member's app reports them. Summaries by a local model use no subscription tokens.

### 2.6 Address and port

Mindting listens on `127.0.0.1:4747`, an address only your own PC can reach. If something else uses it, choose another port in *Profile…*, *This PC*, or start it once with `-port 4800`.

## 3. Privacy

1. Your profile stays on your PC as plain files. Mindting has no account, no server, and sends no usage data.
2. Your requests, and the files a member reads, go to that member's provider, as when you use its app directly. A local model sends nothing out.
3. Mindting itself goes online only to see whether a newer version of an installed member app is published (registry.npmjs.org, every six hours), and when you open a page, install, or download something in the member catalog.
4. **Your profile is private: never put it in a public repository.** It holds full copies of your members' sessions, with everything they read and wrote.
5. To continue a session on another PC, Mindting can put the sessions your profile carries back into the folders where the member apps look for them. *Profile…*, *Member sessions* turns this off.

## 4. Reporting a problem

Open an [issue](../../issues) with the version (it is in the name of the file you downloaded), your system, what you did, and what happened. Do not attach your profile, a session file, or a whole log: copy the few lines that matter, and take out names, paths, and keys first.

## 5. License

Free to use, also at work, and free to share unchanged. You may not sell it, change it, or charge for a product or service whose value comes substantially from it. What you make with it is yours. The [license text](LICENSE) decides; this is only a summary. The included third-party software keeps its own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## 6. Why I built it

I see the AI providers as the infrastructure: Claude, Codex, Gemini and the local models each bring their own strengths. What is missing is the layer that brings this infrastructure to people who are not technical. Today they switch between apps, repeat themselves in each one, and have no memory or rules that hold across them. Mindting is my attempt at that layer: one place to work with several AI members, with one memory, one set of rules, and you making the decisions.

Mindting was built in its own team sessions: the AI members proposed, reviewed and wrote the changes, and I made the decisions.
