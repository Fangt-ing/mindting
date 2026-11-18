# AI team

Your AI team: Claude Code, Codex and Gemini CLI working together, led by you.

Mindting = Mind (English), Ting (nors).

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## 1. What it does

Mindting is a local app that turns the AI coding assistants you already use into one team led by you. You write a request once; your main members (for example Claude Code and Codex) answer side by side, you pass a reply to another member for review or let them discuss automatically, and you record the decision. Every round, decision and summary is kept as plain Markdown files on your own PC, so members can search what the team did before, and you can associate the sessions you had in each app with the team. Each member runs with your own subscription and with the permission mode you choose: Read, Write (asking you first) or Auto.

## 2. How to use

### 2.1 Prerequisites

1. At least one member app installed and signed in: [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Codex CLI](https://github.com/openai/codex) or [Gemini CLI](https://github.com/google-gemini/gemini-cli). Mindting runs them with your own subscriptions; it never handles your sign-in.
2. Windows, macOS, or Linux (64-bit, x86 or ARM).
3. A current web browser: the app opens in a browser tab.

### 2.2 Download and start

1. Download the program for your system from [Releases](../../releases): `mindting-<version>-windows-amd64.exe` (most Windows PCs), `…-windows-arm64.exe`, `…-darwin-arm64` (Mac with Apple silicon), `…-darwin-amd64` (Intel Mac), `…-linux-amd64`, or `…-linux-arm64`.
2. Put it in a folder of your choice and start it. On macOS and Linux, make it runnable first: `chmod +x mindting-*`. A browser tab opens at `http://127.0.0.1:4747/`.
3. The first start makes your team folder in your home folder (`ai.team/teams/team`); you can move it later.

The builds are not yet signed:

1. **Windows:** SmartScreen may warn about an unknown publisher. Choose *More info*, then *Run anyway*.
2. **macOS:** open it once with right-click, *Open*, or allow it under *System Settings*, *Privacy & Security*.

### 2.3 A team round

```mermaid
flowchart LR
  H["You: a request"] --> M1["Main member: Claude Code"]
  H --> M2["Main member: Codex"]
  M1 -->|"Relay for review"| A["Assistant: Gemini CLI"]
  M2 --> D["You: the decision"]
  A --> D
  D --> R[("Team folder: record, decisions, memory")]
  R -.->|"searched in later rounds"| M1
```

1. **Add a team project:** *＋ New project* in the sidebar, then choose the folder you work in.
2. **Add members:** the ＋ in a role (Main, Assistant, Bench) opens the member catalog; pick an installed app. Drag members between roles.
3. **Start a team session:** the ＋ next to the project.
4. **Ask:** write your request in the chat box and press ➤ (Ctrl+Enter). The main members reply side by side; while they work, ➤ turns into ■ to stop them.

![A team session: the request, then the replies of claude and codex with code and a table](images/session-dark.png)

5. **Relay:** click *Relay ▾* on a reply, tick the members who should review it, write what you want from them, and click *Relay*. Double-click *Relay* to let the members discuss on their own, up to a limit you set.
6. **Decide:** write your decision in the chat box and press *Decision*. It is recorded, and members see it from then on.

![The review by gemini and the decision recorded at the end of the session](images/decision-dark.png)

7. **Keep what matters:** *Summarize* a session into the project memory; members search the team folder instead of reading everything again.
8. **Bring in what came before:** a session's ⋯ menu, *Member sessions…*, associates the sessions you had in Claude Code, Codex or Gemini CLI with the team session.

### 2.4 Permissions

The pill next to *Decision* sets the mode for the whole team, the pill under each role sets it per role, and a click on a member sets its own mode. The team and role tiers use three levels: **Read**, **Write** (the member asks you first, where its app can ask) and **Auto** (it works without asking; its app blocks risky steps). Each member also offers its own app's modes:

![A Claude Code member's own permission modes: Read, Plan, Ask, Accept edits, Auto](images/permissions-dark.png)

When a Claude Code member in *Ask* or *Accept edits* wants to edit a file or run a command, the question appears in its reply panel with *Allow*, *Allow Bash for this reply* (for the tool it asks about) and *Deny*.

### 2.5 Address and port

Mindting listens on `127.0.0.1:4747`, an address of your PC only. If something else already uses it, choose another port or another loopback address (such as `127.0.0.2`) in *Settings*, *This PC*, *Address*; it applies from the next start. For one start, use `ai.team -host 127.0.0.2 -port 4800`.

## 3. Privacy

1. The app listens on this PC only. Phone access is off until you turn it on.
2. Your team folder, sessions and memory stay on your PC as plain files.
3. Members' own session stores are only read, never changed.
4. Nothing is sent anywhere except what your member apps send to their own providers.

## 4. License

The license is not decided yet. Until it is, all rights are reserved: you may download and use the released app, but not redistribute or modify it. The included third-party software keeps its own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
