# Omnicode User Guide

## Getting started in 60 seconds

1. **Connect a model (`⌘,`).**
   - **Cloud API key (fastest):** Click **Connect OpenRouter** on the Welcome card, paste your
     OpenRouter API key (stored in macOS Keychain), click one of the recommended coding presets
     (`DeepSeek V4.1 Flash 1017`, `GLM 5.3 Flash`, `Inkling 2 Small`, `Amazon Ergo`, or
     `Qwen3 Coder`), and click **Save connection**. You can also connect **Anthropic**, **Google
     Gemini**, **OpenAI**, or any **Custom** OpenAI/Anthropic/Gemini-compatible endpoint.
   - **Local AI (100% offline):** Start [Localist](https://github.com/tmanish/localist-releases)
     (`http://127.0.0.1:42042/v1`), **Ollama** (`http://localhost:11434/v1`), or **LM Studio**
     (`http://localhost:1234/v1`), open **Settings ▸ Local models**, and click **Discover models**.
2. **Open a project (`⌘O`).** Select your repository's root folder so Git status, branches, diffs,
   and build/test detection light up in the right-hand Inspector.
3. **Send a prompt (`⌘Return`).** Start in **Plan** mode to explore and design read-only, or choose
   **Agent** (`Build`) to let Omnicode propose edits, create artifacts, and run verification.

---

## Mode-Paired Models (`⇄ By Mode`)

Click the model pill in the composer (or press **`⇧⌘M`**) to open the Model Picker:

- **Single Model *(default)*:** Uses one selected model across all modes.
- **`⇄` By Mode:** Pair distinct models to each workflow slot:
  - **Plan** — read-only repo exploration, architecture, and review (e.g. `DeepSeek V4.1` or `Qwen3 Coder`).
  - **Build** — fast tool execution and code edits (e.g. `GLM 5.3 Flash` or `Inkling 2 Small`).
  - **Quick Tasks** — one-click Git commit messages and PR descriptions (defaults to *Same as Build*,
    or point it at **Localist** / **Ollama** so quick Git summaries run locally for free).

Whenever you toggle between **Plan** and **Agent**, or click **Implement plan**, the model pill
switches automatically while honoring your project's privacy settings and any attached images.

---

## Inspector Workflows

Toggle the right Inspector anytime with **`⌥⌘B`**:

- **Session Details (`⇧⌘I`):** View active context usage, token & USD cost estimates, changed files,
  background processes, task acceptance criteria, and selective **Undo** receipts for agent file
  writes, edits, moves, and deletes.
- **Artifacts:** Inspect versioned (`v1..vN`) deliverables written via `write_artifact` or `/artifact`
  — rendered Markdown (with GFM tables, callouts, checklists, and Mermaid diagrams), HTML UI
  prototypes, SVGs, native SVG Mermaid flowcharts/sequence/state diagrams, and SQL/JSON/code specs.
  Toggle **Preview / Source**, **Copy**, **Export**, or **Save to project**.
- **Code:** Browse files with syntax highlighting, click line numbers to pin `@path#Lstart-Lend`
  into your prompt, or click **Edit** (`⌘S`) for quick conflict-checked inline edits.
- **Git:** Switch or create local branches, **Stage all** or **Unstage** individual files, click
  **Stage hunk** or **Discard hunk** directly on `@@` diff headers, generate a commit message with
  **Draft** or copy a Markdown PR summary with **Copy PR**, and commit staged changes.
- **Diagnostics (`⇧⌘D`):** Run auto-detected **▶ Build**, **✓ Test**, or **↻ Re-run** checks. Click
  any parsed Swift/Clang, TypeScript, Python, Rust, or Go diagnostic to open its source line, or
  click **Fix with Agent** to attach the file and pre-fill the fix prompt.
- **Browser:** Preview local web pages or start an auto-detected dev server (`vite`, `next`,
  `astro`, `uvicorn`, `flask`, `cargo run`, `go run`, `python3 -m http.server`) on `127.0.0.1` with
  external internet blocked, live server logs, and one-click **Send logs to Agent**.
- **Processes (`⌃`` ` ``):** Supervised PTY terminals and owned background processes with explicit
  stop controls.

---

## Multi-Model Arena

- **Ask & Compare (`⌥⌘A`):** Send any technical or architectural prompt to 2–4 models in parallel,
  compare latency, cost, and reasoning side by side, and promote the best answer into a session.
- **Security Stress-Test (`⇧⌥⌘A`):** Blindly audit your repository or active Git diff read-only
  across multiple remote and/or local models to catch edge cases and security flaws before merging.

---

## Slash Commands & Context Shortcuts

Type `@` in the composer to search and attach project files, paste images or files from the
clipboard with **`⌘V`**, drag files from Finder into the composer, or type `/` for quick commands:

| Slash command | Action |
| --- | --- |
| `/plan` | Switch to read-only **Plan** mode |
| `/build` | Switch to **Agent** (`Build`) mode (or trigger a quick project build) |
| `/artifact` | Ask the agent to author a versioned diagram, spec, or prototype in **Artifacts** |
| `/arena` | Open **Multi-Model Arena** (`Ask & Compare`) |
| `/stress-test` | Run a read-only multi-model **Security Stress-Test** on current changes |
| `/compact` | Summarize older turns into a validated checkpoint while preserving full disk history |
| `/clear` | Start a fresh session |

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `⌘N` | New coding session |
| `⇧⌘N` | New tool-free Chat |
| `⌘O` | Open project folder |
| `⌘,` | Settings & Model Connections |
| `⇧⌘M` | Choose Model / Configure `⇄ By Mode` |
| `⌘Return` | Run prompt |
| `⌘.` | Stop active run |
| `⌃⌘R` | Continue paused run |
| `⌘L` | Focus composer |
| `⇧⌘F` | Search sessions, files, symbols, and references |
| `⌃⌘S` | Toggle left sidebar |
| `⌥⌘B` | Toggle right inspector |
| `⇧⌘I` | Show Session Details |
| `⇧⌘D` | Show Diagnostics |
| `⌃`` ` `` | Show Terminal / Processes |
| `⌥⌘A` | Open Multi-Model Arena |
| `⇧⌥⌘A` | Run Security Stress-Test |
| `⌘S` | Save active file in Code Quick-Edit |
