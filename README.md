# Weilliptic Receipts — Codex Plugin

AI code provenance on [WeilChain](https://console.weilliptic.ai/dashboard). Every AI-generated code change is cryptographically receipted and persisted on-chain for audit, compliance, and knowledge reuse.

## Install

**Recommended (Codex 0.177 or later): from the Weilliptic Codex marketplace.**

> **Installed earlier with `install.sh`?** Move its hooks aside **first**:
>
> ```bash
> mv ~/.codex/hooks.json ~/.codex/hooks.json.before-plugin
> ```
>
> `install.sh` writes these hooks into `~/.codex/hooks.json`, and the plugin brings the same hooks again. With both in place every hook runs twice, so each change is recorded and **billed twice**. Use one or the other, never both.

```bash
codex plugin marketplace add weilliptic-public/codex-plugins-marketplace
codex plugin add weilliptic-receipts@weilliptic-codex
```

Then start `codex` in a repository and approve the hooks when it asks; `/hooks` lists them (source: `weilliptic-receipts@weilliptic-codex`). The first session in a repository installs the git post-commit hook. Add `.weilliptic/` to the project's `.gitignore`.

- If `codex plugin add` (or the `/plugins` screen) keeps waiting, it is loading OpenAI's online plugin catalog; add `--disable remote_plugin` to the command to skip it.
- After updating Codex or the plugin, Codex may ask you to approve the hooks again. Until you do, the hooks are skipped ("Hook failed … hook approval required") and nothing is recorded.

- **Update:** `codex plugin marketplace upgrade`
- **Remove:** `codex plugin remove weilliptic-receipts@weilliptic-codex`

The same marketplace lists the Windows plugin, `weilliptic-receipts-windows`; on a Mac, install `weilliptic-receipts`.

**Older Codex (without plugin hooks): install script.** Use this only if you are not using the marketplace plugin.

```bash
curl -fsSL https://raw.githubusercontent.com/weilliptic-public/codex-receipts-plugin/main/install.sh | bash
```

or clone and install locally:

```bash
git clone https://github.com/weilliptic-public/codex-receipts-plugin.git
cd codex-receipts-plugin
./install.sh
```

Then start Codex and trust the hooks when prompted.

## Prerequisites

- macOS on Apple silicon
- A Weilliptic wallet export file (`.wc` format). The hooks find it in `~/Downloads/wallet.wc`, where the browser extension saves it; to keep it elsewhere, set:
  ```bash
  export WEILLIPTIC_ACCOUNT_FILE="/path/to/your/wallet.wc"
  ```

## What It Does

Every time Codex writes or edits a file:

1. **PreToolUse** — checks your token balance (blocks if exhausted)
2. **PostToolUse** — builds a TraceRecord with exact line ranges, uploads to cloud storage, posts receipt hash on-chain, debits tokens
3. **Stop** — links the prompt to its receipts for semantic search
4. **git commit** — consolidates all receipts under the commit hash on-chain

## Viewing Receipts

Open the [Weilliptic block explorer](https://console.weilliptic.ai/dashboard) or the [Codensics](https://codensics.weilliptic.ai) dashboard to view receipted changes, session transcripts, and similar prompts.

## Hooks

| Event | Purpose |
|---|---|
| SessionStart | Install git post-commit hook, clear stale prompts |
| UserPromptSubmit | Cache prompt for later linkage |
| PreToolUse | Balance gating (free-tier cap / org token balance) |
| PostToolUse | Receipt creation (TraceRecord → cloud storage → on-chain) |
| Stop | Collect receipts, write prompt + receipts to `.prompts` |

## Skills

- `/install-git-hooks` — manually install the git post-commit hook

## License

Proprietary — Copyright (c) Weilliptic Inc. All rights reserved.
