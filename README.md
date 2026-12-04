# Isaiah Kim

Senior / Staff full-stack software engineer with 8 years building React, TypeScript, Node.js and Python products in fintech, government and startups. Open to remote senior and staff software engineering roles in the US, including full-stack, product engineering and applied AI.

**[LinkedIn](https://linkedin.com/in/kyisaiah47)** · **[Email](mailto:kyisaiah47@gmail.com)** · **[X](https://x.com/kyisaiah47)**

### OpenInjury · Founder · 2026–present

<a href="https://openinjury.org"><img src="./assets/openinjury/openinjury-banner-li3.png" alt="OpenInjury" width="100%"></a>

I founded and built OpenInjury (openinjury.org) as its sole engineer. OpenInjury is a free public lookup of the OSHA injury records that US worksites file, linked to 27 public sources. Every figure traces to its source file.

- It covers 3,206,055 OSHA Form 300A summaries for 2016–2025 and 1.17M+ OSHA inspections since 2012, across 296,035 worksite pages.
- The stack uses Next.js 16, React 19 and TypeScript on Cloudflare Workers.
- Nightly Python pipelines on DuckDB and Parquet harvest and validate the public files and keep each source file with its SHA-256 hash.
- An MCP server and a keyed API serve the same records to AI assistants and other software.
- I built it with Claude Code and Codex agents.

**[openinjury.org](https://openinjury.org)**

### Permission Slips · An agentic workflow pattern for Claude Code and Codex

<a href="https://github.com/kyisaiah47/permission-slips"><img src="./assets/permission-slips/permission-slips-banner.png" alt="Permission Slips: sudo for coding agents" width="100%"></a>

I built Permission Slips for Claude Code and Codex. A permission slip grants one risky coding-agent action, such as a deploy, a database migration or a package publish. Only a prompt I type can issue a slip. The slip ends on a condition I name. I use Permission Slips to run OpenInjury with coding agents.

- Two hooks share a ledger. The issue hook reads each prompt I submit and records any slip I typed. The check hook runs before every tool call. It denies a guarded call that holds no valid slip.
- The model never writes the ledger. An agent cannot sign its own permission slip.

**[github.com/kyisaiah47/permission-slips](https://github.com/kyisaiah47/permission-slips)**

### Off-screen VM browser · Browser access for Claude Code and Codex

<a href="https://github.com/kyisaiah47/off-screen-vm-browser"><img src="./assets/off-screen-vm-browser/off-screen-vm-browser-banner.png" alt="Off-screen VM browser" width="100%"></a>

I built the off-screen VM browser for Claude Code and Codex. My agents drive a real, signed-in browser inside a virtual machine, so it never takes over my screen, steals focus, or plays sound. When a site shows a challenge, I open the VM window, clear it, and leave the browser running. I use it for all of OpenInjury's browser work.

- Agents attach to the browser through a loopback-only tunnel. A hook blocks agents from launching their own browser on my machine.
- Agents borrow the browser and never own it. They close only the tabs they opened. A guard refuses any call that would wipe the signed-in sessions.

**[github.com/kyisaiah47/off-screen-vm-browser](https://github.com/kyisaiah47/off-screen-vm-browser)**

### /are-we-done-here · A session-completion skill for Claude Code and Codex

<a href="https://github.com/kyisaiah47/are-we-done-here"><img src="./assets/are-we-done-here/are-we-done-here-banner.png" alt="/are-we-done-here" width="100%"></a>

I built /are-we-done-here to answer the question I ask at the end of every session. It reads the whole session, not only the last task. It then closes the session or lists exactly what remains.

- It lists every request, promise, failed test, and background job. It checks git status and unpushed commits in every repository the session touched.
- When everything is done, it closes only the session in which it runs. When something remains, it prints a numbered list tied to the request it came from.

**[github.com/kyisaiah47/are-we-done-here](https://github.com/kyisaiah47/are-we-done-here)**

### Commit on exit · A commit check for Claude Code and Codex

<a href="https://github.com/kyisaiah47/commit-on-exit"><img src="./assets/commit-on-exit/commit-on-exit-banner.png" alt="Commit on exit" width="100%"></a>

I built Commit on exit for Claude Code and Codex. A coding agent cannot end its session while its own changes are uncommitted or unpushed. It never touches anyone else's work. Several of my agents share checkouts, and this keeps each agent's work separate.

- A Stop hook checks the session's own changes when it tries to end. A file counts only when this session wrote it during its own window.
- It never resets, stashes, or force-pushes. An agent with a real reason to leave work behind must state that reason to me in its final message.

**[github.com/kyisaiah47/commit-on-exit](https://github.com/kyisaiah47/commit-on-exit)**

### Write-time routing · Prose routing for Claude Code and Codex

<a href="https://github.com/kyisaiah47/write-time-routing"><img src="./assets/write-time-routing/write-time-routing-banner.png" alt="Write-time routing" width="100%"></a>

I built write-time routing for Claude Code and Codex. A hook catches each file write, sends its new prose to a second model, and puts that model's version into the write before it lands. All of OpenInjury's public copy goes through it.

- Only new prose travels. Text already in the file or in the replaced string stays where it is.
- A fact lock keeps every number, name, and link. If the rewriter fails or times out, the original write goes through, and the agent is told.

**[github.com/kyisaiah47/write-time-routing](https://github.com/kyisaiah47/write-time-routing)**

### Session handoffs · Fresh interactive sessions across Claude Code and Codex

<a href="https://github.com/kyisaiah47/session-handoffs"><img src="./assets/session-handoffs/session-handoffs-banner.png" alt="Session handoffs" width="100%"></a>

I built Session handoffs for Claude Code and Codex. One command hands the current task to a fresh, interactive session of either agent in a new terminal, with the task written as a full prompt. I use it to move work from Claude Code to Codex and back. I also use it to start a clean session instead of a sub-agent or a compaction.

- Four handoffs cover Claude to Claude, Claude to Codex, Codex to Codex and Codex to Claude.
- Each handoff reserves its own id, so the same task cannot launch twice. Only a command I type starts a handoff.

**[github.com/kyisaiah47/session-handoffs](https://github.com/kyisaiah47/session-handoffs)**

### UI diffs · Annotated before and after visual changes

<a href="https://github.com/kyisaiah47/ui-diffs"><img src="./assets/ui-diffs/ui-diffs-banner.png" alt="UI diffs" width="100%"></a>

I built UI diffs for Claude Code and Codex. Agents show a code diff before a change counts. After every UI change, the agent now hands me an HTML page with before and after screenshots in two columns. The page includes numbered notes on what changed and why.

- The skill captures the base revision and the working tree at desktop and phone sizes. It refuses a pair that shows no visible change.
- A Stop hook keeps a session that edited UI files from ending until a current page exists and has been opened.

**[github.com/kyisaiah47/ui-diffs](https://github.com/kyisaiah47/ui-diffs)**
