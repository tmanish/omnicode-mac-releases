# Omnicode Privacy

Omnicode is built so that you choose exactly which model sees your work—and nothing else on the
internet ever hears from the app. This page explains what stays on your Mac, when Omnicode makes a
network connection, and what files it keeps locally.

## No account, no relay, no telemetry

- There is **no Omnicode account**, no cloud sync, no usage analytics, and no crash-reporting SDK.
- Omnicode operates **no middleman server**. Requests never pass through an Omnicode proxy.

## When Omnicode goes online

Omnicode connects over the network only when **you** ask it to talk to a model provider or fetch an
explicitly approved URL:

1. **Cloud model requests you initiate.** When you select a hosted provider (such as OpenRouter,
   Anthropic, Google Gemini, OpenAI, or a custom HTTPS endpoint) and run a prompt, draft a commit/PR
   summary, or compact a conversation, your Mac sends the conversation context, attached project
   excerpts/images, and tool definitions directly to that provider's endpoint using your API key.
   That provider's own privacy and data-retention policies apply. (For OpenRouter, you can enable
   **Zero Data Retention** and **Deny data collection** routing controls right in **Settings ▸
   OpenRouter ▸ Reasoning & routing**.)
2. **Model catalog discovery.** Selecting OpenRouter loads its public model catalog without sending
   your API key. Clicking **Discover models** on another provider queries that provider's model list
   endpoint.
3. **Scoped single-URL network fetch (opt-in).** If a task explicitly requests a one-use HTTPS `GET`
   on port 443, Omnicode shows the exact destination and asks for your approval first; the response
   is stored in a private local cache with a SHA-256 receipt.

When you use a local model server on your Mac (**Localist** at `127.0.0.1:42042/v1`, **Ollama** at
`localhost:11434/v1`, or **LM Studio** at `localhost:1234/v1`), inference happens entirely over
local loopback and **nothing leaves your Mac**. You can also set a **Project Provider Privacy**
minimum on sensitive repositories so cloud providers cannot be used with that project.

## How your Mac's files are isolated

- **Workspace boundary.** File tools (`list_files`, `read_file`, `write_file`, `edit_file`,
  `move_file`, `delete_file`, `search_files`) resolve canonical descriptors strictly inside the
  project folder you opened, rejecting symlink escapes, hardlinks, and protected credential files
  (`.env`, `.npmrc`, `.pypirc`, `credentials.toml`, `.bunfig.toml`, private keys, etc.).
- **Sandboxed commands.** Agent shell commands execute inside macOS Seatbelt (`sandbox-exec`) with
  outbound internet blocked, host automation blocked, and writes confined to the project directory
  and disposable command scratch space. Personal folders (`~/Documents`, `~/Desktop`, `~/Downloads`),
  `~/.ssh`, `~/.aws`, Keychains, LaunchAgents, and local service databases (`/opt/homebrew/var`,
  `/usr/local/var`) are denied.
- **Sandboxed loopback dev servers.** When you start a local dev server from the **Browser** tab,
  Seatbelt permits `localhost` sockets so you can preview your web app while keeping external
  internet access blocked.

## What Omnicode keeps on your Mac

- **API keys:** stored exclusively in **macOS Keychain** under
  `com.omnicode.mac.provider-credentials`—never in plaintext JSON preferences, transcripts, or
  backups. Active run credentials are scrubbed from streamed text, tool outputs, and error messages.
- **Sessions, checkpoints, and companion stores:** stored with owner-only (`0600` / `0700`)
  permissions under `~/Library/Application Support/Omnicode/`:
  - Conversation transcripts, hash-chained recovery journals, and unsent composer drafts.
  - Private before/after file snapshots (`workspace.json.filesystem-recovery/`) used for selective
    **Undo** of agent file changes.
  - Bounded offline build caches (`32 MiB` per project, 7-day idle expiry, clearable anytime from
    **Session Details ▸ Clear saved project cache**).
  - Installed-release downgrade protection metadata (`ReleaseTrust/install-state.json`).
- **History exports (user-initiated):** when you click **Export history** in **Omnicode ▸ Updates &
  History**, Omnicode writes a plaintext backup with SHA-256 integrity digests to the folder you
  choose, explicitly excluding Keychain credentials and private filesystem-recovery payloads.
- **UI preferences:** window layout widths, appearance, pinned/recent models, mode-paired model
  assignments, and saved reusable procedures in standard macOS app defaults.

## Removing local data

- Delete individual chats from the sidebar, clear a project's execution cache from **Details**, or
  click **Remove saved key** on any connection in **Settings ▸ Connections** (`⌘,`).
- To remove all local Omnicode data completely, quit Omnicode, remove any saved keys in **Settings**
  (or Keychain Access under `com.omnicode.mac.provider-credentials`), and delete
  `~/Library/Application Support/Omnicode/`.

## Questions

If anything here is unclear, [open an issue](https://github.com/tmanish/omnicode-mac-releases/issues).
