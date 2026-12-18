<p align="center">
  <img src="assets/omnicode-icon.png" width="128" height="128" alt="Omnicode app icon">
</p>

<h1 align="center">Omnicode</h1>

<p align="center"><strong>A native Mac workspace for building software with any AI model you choose.</strong></p>

<p align="center">
  <a href="https://github.com/tmanish/omnicode-mac-releases/releases/latest"><strong>Download for Mac</strong></a> ·
  <a href="HELP.md">User guide</a> ·
  <a href="PRIVACY.md">Privacy</a> ·
  <a href="https://github.com/tmanish/omnicode-mac-releases/releases">Release notes</a> ·
  <a href="https://github.com/tmanish/omnicode-mac-releases/issues">Report a problem</a>
</p>

> **About this repository:** this is where Omnicode's releases, update manifests, user guide, and
> privacy policy live. Omnicode's source code is private and isn't published here.

Omnicode is a native SwiftUI and AppKit coding agent for macOS—not an Electron wrapper, and not
locked to a single AI vendor. Bring an OpenRouter API key, connect a direct provider key, or run
completely offline against a local model in [Localist](https://github.com/tmanish/localist-releases),
Ollama, or LM Studio. There is no account, no subscription, and no middleman server sitting between
your Mac and the model you pick.

It is also built around a simple rule: **giving an agent access to a project should never give it
the rest of your Mac.** Every command runs inside an enforced macOS Seatbelt sandbox confined to
your project folder, every agent file mutation takes a recoverable snapshot first, and your other
folders, SSH keys, cloud credentials, and local databases stay off-limits.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/omnicode-home-light.png">
    <img src="assets/omnicode-workspace-dark.png" width="820" alt="The native Omnicode workspace on macOS: project sidebar, agent conversation, and unified code, diff, diagnostics, artifacts, and preview inspector">
  </picture>
</p>

## What you can do with it

- **Plan first, then build.** Use **Plan** mode to explore a repository, trace architecture, and
  agree on an approach without touching a single file. Click **Implement plan** when you're ready
  for the agent to read, edit, and verify code.
- **Pair different models by mode (`⇄ By Mode`).** Keep one model for everything, or pair a deep
  reasoning model for **Plan**, a fast coding model for **Build**, and a free local model for
  **Quick Tasks** (commit messages and pull-request summaries). Switching modes flips the active
  model automatically.
- **Compare models side by side in the Arena.** Open the **Multi-Model Arena** (`⌥⌘A`) to ask 2–4
  models the same architecture question in **Ask & Compare**, or run a read-only **Security
  Stress-Test** (`⇧⌥⌘A`) across OpenRouter and local models at once to surface subtle bugs, race
  conditions, and broken invariants before you ship.
- **Create versioned Artifacts offline.** Ask the agent for a system spec, UI prototype, database
  schema, SVG graphic, or architecture diagram. Omnicode renders GFM Markdown tables, callouts,
  HTML prototypes, SVGs, and native SVG Mermaid flowcharts, sequence diagrams, and state diagrams
  (`v1`, `v2`, …) in a strict offline canvas—ready to copy, export, or **Save to project** when you
  want them in Git.
- **Run builds & tests in one click—and fix errors with the agent.** Omnicode detects SwiftPM,
  Node/TypeScript (`npm`, `pnpm`, `yarn`, `bun`), Rust, Go, Python (`uv`, `pytest`), and `Makefile`
  projects automatically. Run **▶ Build** or **✓ Test** from **Diagnostics**, jump straight to the
  source line, or click **Fix with Agent** on any compiler or test failure.
- **Edit and pin exact lines in the Code inspector.** Make quick hand edits with **⌘S** (protected
  against concurrent changes on disk), or click line numbers in any file to pin `@path#L12-L28`
  straight into your prompt. Paste screenshots or files with **⌘V**, or drag them into the composer.
- **Preview local web apps safely.** Start Vite, Next.js, Astro, Uvicorn, Flask, Cargo, Go, or
  static dev servers right from the **Browser** tab. Loopback sockets on `127.0.0.1` work normally
  while outbound internet access from the dev server remains blocked by Seatbelt.
- **Ship cleanly with built-in Git.** Switch or create branches, stage or unstage files, stage or
  discard individual diff hunks inline, draft commit messages and PR descriptions in one click, and
  commit only what you explicitly staged—with repository hooks and external filters disabled during
  passive inspection.
- **Work in parallel with isolated Git worktrees.** Run up to two remote coding sessions side by
  side in non-overlapping workspaces, or spin up an **Isolated Chat** in a detached Git worktree
  and cherry-pick reviewed file changes back when you're satisfied.

## Bring any model — cloud, local, or both

Omnicode doesn't degrade one model's capabilities to cater to another. Its streaming harness speaks
native OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Google Gemini protocols,
while self-healing streamed tool JSON and preserving reasoning continuity across turns.

| Source | Models people use most with Omnicode | How it connects |
| --- | --- | --- |
| **OpenRouter** *(default)* | `DeepSeek V4.1 Flash 1017`, `GLM 5.3 Flash`, `Inkling 2 Small`, `Amazon Ergo`, `Qwen3 Coder` | Public catalog loads automatically with 1-click coding presets; paste your OpenRouter key in **Settings** (`⌘,`) stored in macOS Keychain |
| **Localist** *(on your Mac)* | `Qwen 3.5`, `Ornith 1.5`, `Gemma 4`, or your own fine-tuned `localist/<slug>` LoRA + RAG models | Built-in zero-key discovery at `http://127.0.0.1:42042/v1` — shares the model already awake on your Mac |
| **Ollama & LM Studio** | `Qwen3 Coder`, `DeepSeek`, `Llama`, `Gemma`, or any tool-capable local checkpoint | Discovers installed/loaded models at `localhost:11434/v1` and `localhost:1234/v1` |
| **Direct APIs & Custom** | Claude (`Anthropic`), Gemini (`Google`), GPT / o-series (`OpenAI`), or any private gateway | Direct HTTPS connection from your Mac using your own API key in Keychain |

## Your Mac and your files stay protected

- **Enforced Seatbelt command sandbox.** Agent shell commands run under macOS `sandbox-exec`. Writes
  are restricted to the open project and disposable per-command scratch space; network access and
  host automation are blocked. Offline builds can still read standard system toolchains and local
  package caches (SwiftPM, `pip`, `uv`, `npm`, `pnpm`, `bun`, Go `pkg/mod`, and Cargo/rustup) while
  keeping package-registry tokens and credentials unreadable.
- **Non-project user files are off-limits.** Selecting or opening broad folders (`~`, `~/Documents`,
  `~/Desktop`, `~/Downloads`), SSH/GPG/AWS/cloud keys, browser profiles, Keychains, LaunchAgents,
  shell startup files, or local Homebrew/system databases (`~/.ssh`, `/opt/homebrew/var`, etc.) is
  blocked at the path and sandbox layers.
- **Approval modes you control.** Pick the autonomy level that fits the task right from the
  composer: **Ask every time** (*ask before edits and commands*), **Accept edits** (*auto-accept
  workspace edits while protecting instruction files like `AGENTS.md` and asking before commands*),
  or **Auto safe checks** (*also auto-run single-command sandboxed test, build, and typecheck
  runners*). Reads, searches, and Git inspection never interrupt you, and you can also grant a
  five-edit, five-minute scope on one exact file.
- **Selective Undo for agent file changes.** Direct file writes, edits, moves, and deletes record
  private before/after snapshots so you can restore an individual file change with conflict checks.
- **Keychain storage & live secret redaction.** API keys live in macOS Keychain (`com.omnicode.mac.provider-credentials`)
  and are redacted before streamed model output, tool output, or error messages can reach the UI or
  saved history.

## Requirements

- **macOS 14 Sonoma** or later
- **Apple silicon** Mac (M1 or newer)
- An API key from OpenRouter (or Anthropic, Google Gemini, OpenAI, or a custom endpoint), **or** a
  local model server running on your Mac ([Localist](https://github.com/tmanish/localist-releases),
  Ollama, or LM Studio)

## Download and install

1. Download the latest **`Omnicode-VERSION-BUILD.zip`** (along with `update-manifest.json` and
   `update-manifest.sig` if you want to verify updates offline) from
   [Releases](https://github.com/tmanish/omnicode-mac-releases/releases/latest).
2. Extract the archive and drag **Omnicode** to your **Applications** folder.
3. Open **Omnicode** from Applications. On the Welcome screen, click **Connect OpenRouter** (or
   choose **Other API Keys** / **Local AI**), paste your key, pick a model preset, and open a
   project folder with **⌘O**.

Every public release is signed with an Apple Developer ID certificate and notarized by Apple.

What each release file is:

- **`Omnicode-VERSION-BUILD.zip`** — the signed, notarized macOS app bundle.
- **`update-manifest.json`** — the exact version, build number, minimum macOS version, history
  format compatibility, byte count, and SHA-256 digest of the release archive.
- **`update-manifest.sig`** — a detached 64-byte Ed25519 signature over `update-manifest.json`,
  verified offline against the publisher public key sealed inside the app.
- **Source code (zip / tar.gz)** — added automatically by GitHub to every release; contains only
  this repository's documentation and assets, not Omnicode's source code.

## Updates and history backups

Omnicode never silently replaces itself or runs background updaters behind your back. Open
**Omnicode ▸ Updates & History** to:

- **Verify a downloaded update ZIP (`Choose update ZIP`)** locally against `update-manifest.json`
  and `update-manifest.sig` in the same folder before you install it, with automatic publisher-key,
  downgrade, and history-format compatibility checks.
- **Export or restore session history** (**Export history** / **Restore to new folder**) with
  SHA-256 integrity manifests, plus automatic original-format backups before any archive schema
  migration.

## Privacy

Omnicode has **no account, no analytics, no telemetry, and no hosted relay server**. Your code and
prompts stay on your Mac unless you send a request to a cloud model provider you configured—in which
case your Mac talks directly to that provider's HTTPS endpoint using your key. When you use a local
provider like Localist, Ollama, or LM Studio, your prompts and code never leave your Mac.

Read the full [Privacy guide](PRIVACY.md) for details on what Omnicode stores locally and where.

## Help and feedback

- [User guide & keyboard shortcuts](HELP.md)
- [Privacy details](PRIVACY.md)
- Found a bug or have a feature request? [Open an issue](https://github.com/tmanish/omnicode-mac-releases/issues).
  Issues are public—please describe the problem without attaching private source code, API keys, or
  session exports.

## Acknowledgements

Omnicode is free to download and use. Its embedded terminal emulator uses
[SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) under its MIT license; the full license
notice ships inside the app bundle.
