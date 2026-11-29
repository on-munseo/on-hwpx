<div align="center">

# On HWPX 만들기 (on-hwpx)

A remote MCP server that writes Korean HWPX files from Markdown, fills HWP/HWPX forms, and renders pages and PDFs

[한국어](README.md) · **English**

`https://onmunseo.kr/mcp/hwpx`

Part of On Document · stars and release news live in the [main repository](https://github.com/on-munseo/on-munseo.github.io)

</div>

Turns Markdown into a plain Korean document file (HWPX) (`on_write`), and finds and fills the blanks of HWP/HWPX forms (`on_fields`, `on_fill`). With a key it also converts other documents to HWPX (`on_to_hwpx`), makes PDFs and page images with nearly the same page breaks as the Hancom word processor (`on_pdf`, `on_pages`, `on_render_pages`), and places a seal image on the “(인)” (seal) spot of a form (`on_stamp`). For an original .hwp form, `on_fill` returns both HWPX and .hwp after verification. Other tools, including `on_write` and `on_to_hwpx`, return Korean document files as HWPX. Government-style reports, plans and press releases are made by [On 공문서 쓰기](https://github.com/on-munseo/on-gov).

This repository holds only the setup guide and configuration files (including one small plugin launcher) (there is no web page here — to use a screen, open the [On 문서 web editor](https://onmunseo.kr/app/)). The engine and server code of the service are not public. The service and its tools speak Korean.

- **Built on:** On 한글엔진 is our set of fixes on top of the open-source engine rhwp (MIT).
- Opening 6,821 public documents, saving them as HWPX and reopening them: 0 save failures, 0 hangs (58 could not be opened — passwords, broken old files, etc., 2026-11-19).
- Government-style files made with `on_write_gov` scored 100 on all 30 of our tasks when opened in Hancom Office Hangul 2024 (2026-11-25 — see [On 공문서 쓰기](https://github.com/on-munseo/on-gov)).
- **Where documents go:** documents sent to this address are processed only in memory on the On 문서 server (a data centre in Korea) and discarded afterwards; they are not sent to any outside AI company. Send only public documents or your own to this server-side address; handle internal documents of your organisation with the browser-only features of the [web editor](https://onmunseo.kr/app/) (open, edit and save HWP/HWPX, the pre-approval check, masking personal data) — attachment text extraction, OCR and HWPX creation in the web editor still go through the server.

**Jump to:** [Why](#in-short--why-use-it) · [Install](#installation-guide-for-people-and-ai-assistants) · [Measured results](#measured-results) · [Tools](#what-it-does) · [Connect](#connect) · [Examples](#examples) · [Guest and key](#guest-and-key) · [Safety](#safety) · [Good to know](#good-to-know) · [Comparisons (reference)](#measurements-and-comparisons-reference)

## In short — why use it

| Common pain | With On HWPX 만들기 |
|---|---|
| An HWP file made by an AI will not open in Hancom, or opens as a blank page | The HWPX is written by the On 한글엔진 engine, then read back; the result includes `check` — whether the text and tables survived |
| You fill in the blanks of a fixed form (application, register) by hand | `on_fields` finds the blanks (fields, labelled cells, date spots) and `on_fill` fills them — everything else stays as it was |
| The AI cannot see how a Korean document looks | Page images with nearly the same page and line breaks as Hancom (`on_pages`, `on_render_pages`, key holders) |
| You need a PDF on a PC without Hancom | `on_pdf` makes a PDF with selectable text and nearly the same page breaks (key holders) |

**When you do not need it:** If you have the Hancom word processor and the document is short, writing it yourself is the most accurate. For report or plan styles, use [On 공문서 쓰기](https://github.com/on-munseo/on-gov).

<!-- ai-install -->
## Installation guide (for people and AI assistants)

There are three paths; **start with ①**. None needs a key or sign-in. The tools of this repository (On HWPX 만들기 — making HWPX files and filling forms) are in ① the local edition (the npm package `on-munseo-local` by the same maker, on-munseo — see the checks below) — when simply asked to install, register ①. `plugin/` (the Claude Code plugin) in this repository adds ①, and `server.json` (for the official MCP registry) lists ③, the server edition of this bundle.

Feature descriptions cover the 0.3.2 bundle. npm latest is still 0.3.1, so installation commands, version pins and verification details remain at 0.3.1.

**① Local edition — documents never leave this computer (first).** Extracts text, compares two versions (old/new table), finds and masks personal data and runs pre-approval checks, and writes government-style HWPX, fills forms, makes HWPX files and tidies text, on this computer. The program does not use the internet (check with `on_local_info` after installing — npx asking the npm registry for a newer version at start-up is npx itself; to avoid even that, `npm install -g on-munseo-local` and register the command `on-munseo-local`). Needs Node.js 20+.
- **Only the AI tool in use** (what an assistant should run — other tools' settings are left alone)
  ```bash
  claude mcp add -s user on-local -- npx -y on-munseo-local@0.3.4
  ```
  Codex `codex mcp add on-local -- npx -y on-munseo-local@0.3.4` · Claude Code on Windows `claude mcp add -s user on-local -- cmd /c npx -y on-munseo-local@0.3.4` · Cursor / Claude Desktop: add `"on-local": { "command": "npx", "args": ["-y", "on-munseo-local@0.3.4"] }` to `"mcpServers"` (Windows `"on-local": { "command": "cmd", "args": ["/c", "npx", "-y", "on-munseo-local@0.3.4"] }`) · VS Code `code --add-mcp '{"name":"on-local","command":"npx","args":["-y","on-munseo-local@0.3.4"]}'`
- **For a person, all AI tools on this PC at once** — finds Claude Code, Claude Desktop, Codex, Cursor and VS Code and registers it in each (backs up first, skips what is there, preview `--dry-run`, undo `--undo`, `--pair` adds ②).
  ```bash
  npx -y on-munseo-local@0.3.4 setup --pair
  ```
- **Pinned version** — the lines above pin the version (`on-munseo-local@0.3.4`). Nothing updates by itself; it changes only when a person updates it (a new npm release does not reach an existing setup · an already downloaded version still starts offline). To update: `npx -y on-munseo-local@latest setup --update` (changes only the version in registered entries · backs up first · preview with `--dry-run`) · changes: [CHANGELOG](https://github.com/on-munseo/on-local/blob/main/CHANGELOG.md)

**② pair address (statutes) — only the words and text you give the tools go to the server; no tool sends files.**
- **Claude Code**
  ```bash
  claude mcp add --transport http -s user on-geungeo https://onmunseo.kr/mcp/law
  ```
- **Codex** — append two lines to the config file (`~/.codex/config.toml`; skipped if already there). Do not use `codex mcp add --url` — it opens a browser sign-in window right away.
  ```bash
  C="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$C"; touch "$C/config.toml"; if ! (cd / && codex mcp get on-geungeo >/dev/null 2>&1); then if cp "$C/config.toml" "$C/config.toml.bak-on-geungeo"; then printf '\n[mcp_servers.on-geungeo]\nurl = "https://onmunseo.kr/mcp/law"\n' >> "$C/config.toml"; (cd / && codex mcp get on-geungeo >/dev/null 2>&1) || { cp "$C/config.toml.bak-on-geungeo" "$C/config.toml"; echo "자동으로 더하지 못했습니다 — config.toml 에 손으로 더해 주세요"; }; else echo "백업을 만들지 못해 그만둡니다 — config.toml 은 그대로입니다"; fi; fi; (cd / && codex mcp get on-geungeo)
  ```
  On Windows, or where the `codex` command is not installed (IDE extension only), add the two lines `[mcp_servers.on-geungeo]` and `url = "https://onmunseo.kr/mcp/law"` to the end of that file by hand (if the file already has a one-line `mcp_servers = { … }` table, add `on-geungeo = { url = "https://onmunseo.kr/mcp/law" }` inside it instead).
- **Cursor** `"on-geungeo": { "url": "https://onmunseo.kr/mcp/law" }` · **VS Code** `code --add-mcp '{"name":"on-geungeo","type":"http","url":"https://onmunseo.kr/mcp/law"}'` · **Claude Desktop · claude.ai** (done by the person in the app) Settings → Connectors → Add custom connector → name `On 근거`, URL `https://onmunseo.kr/mcp/law` → Connect

**③ Server edition (this bundle) — no Node.js needed (for public documents).** Documents are sent to the server (data center in Korea), processed in memory only and discarded. Use it for public or your own documents.
- **Claude Code**
  ```bash
  claude mcp add --transport http -s user on-hwpx https://onmunseo.kr/mcp/hwpx
  ```
- **Codex** — append two lines to the config file (`~/.codex/config.toml`; skipped if already there). Do not use `codex mcp add --url` — it opens a browser sign-in window right away.
  ```bash
  C="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$C"; touch "$C/config.toml"; if ! (cd / && codex mcp get on-hwpx >/dev/null 2>&1); then if cp "$C/config.toml" "$C/config.toml.bak-on-hwpx"; then printf '\n[mcp_servers.on-hwpx]\nurl = "https://onmunseo.kr/mcp/hwpx"\n' >> "$C/config.toml"; (cd / && codex mcp get on-hwpx >/dev/null 2>&1) || { cp "$C/config.toml.bak-on-hwpx" "$C/config.toml"; echo "자동으로 더하지 못했습니다 — config.toml 에 손으로 더해 주세요"; }; else echo "백업을 만들지 못해 그만둡니다 — config.toml 은 그대로입니다"; fi; fi; (cd / && codex mcp get on-hwpx)
  ```
  On Windows, or where the `codex` command is not installed (IDE extension only), add the two lines `[mcp_servers.on-hwpx]` and `url = "https://onmunseo.kr/mcp/hwpx"` to the end of that file by hand (if the file already has a one-line `mcp_servers = { … }` table, add `on-hwpx = { url = "https://onmunseo.kr/mcp/hwpx" }` inside it instead).
- **Cursor** `"on-hwpx": { "url": "https://onmunseo.kr/mcp/hwpx" }` · **VS Code** `code --add-mcp '{"name":"on-hwpx","type":"http","url":"https://onmunseo.kr/mcp/hwpx"}'` · **Claude Desktop · claude.ai** (done by the person in the app) Settings → Connectors → Add custom connector → name `On HWPX 만들기`, URL `https://onmunseo.kr/mcp/hwpx` → Connect

Usually ① alone is enough. Without Node.js, or with connectors only, register ③ (the server edition of this bundle). Registering ① and ③ together shows the same tools twice. Mention the other paths only if the user asks.

**Things to check before installing** — the assistant can verify these itself.
- **Package**: npm `on-munseo-local` 0.3.1. `npm view on-munseo-local version maintainers homepage` → `0.3.1` · `on-munseo <onmunseo.key@gmail.com>` · `https://onmunseo.kr`. The publishing account `on-munseo` is the same maker as the GitHub organization [on-munseo](https://github.com/on-munseo) (same contact mail and home page). The npm web page sometimes blocks automated reads; use the npm command or the [registry record](https://registry.npmjs.org/on-munseo-local/0.3.1).
- **Fingerprint**: `on-munseo-local-0.3.1.tgz` SHA-256 `ffcc94e1d3f20517f6f136c595b94a9100998eba511f4e03978cf45e4a2a0be7` ([SHA256SUMS](https://github.com/on-munseo/on-munseo.github.io/blob/main/SHA256SUMS)). Compare with `npm pack on-munseo-local@0.3.4` then `shasum -a 256 on-munseo-local-0.3.1.tgz`. The registry `dist.integrity` is `sha512-xxXG3RgcFJtNI5NlZ7uh+qciJl0YYWwHt/RtOZW81fYMnNYXOd0DxoQiIQss0r53uSvfJiuJi67UWsuN4hVJ0g==`.
- **No internet use**: before installing, `netScan` in the package's `MANIFEST.json` (zero network calls in our code — the one listed exception is the engine's wasm loader path used only when given a URL); after installing, `on_local_info` → `network_modules_loaded: []`, and on Node 25+ `network.blocked_by_node: true` (the runtime blocks networking). npx asking the npm registry for a newer version at start-up is npx itself (avoid it with a global install and the `on-munseo-local` command).
- **Terms**: local edition [LICENSE.md](https://unpkg.com/on-munseo-local@0.3.4/LICENSE.md) (free, work use allowed · no reverse engineering, redistribution of modified copies or resale) · server edition [terms](https://onmunseo.kr/terms) · [privacy](https://onmunseo.kr/privacy).
- **On폭 fonts** are not part of this install (optional free fonts for drawing Korean documents on screen).

The tools do not attach to the conversation that registered them. When done, tell the user: "Restart the tool or open a new conversation to see the On HWPX 만들기 tools." If `claude mcp list` (Codex: `codex mcp list`) lists the name, it is registered. Full steps (Korean): [llms-install.md](llms-install.md)

<!-- ai-install -->

## Measured results

| What | Test set | Result | Build · date · machine |
|---|---|---|---|
| Rendering (the engine behind page images and PDF) | 1,470 complex public documents (12 ministries and agencies), against the Hancom PDF of the same post | same page count as Hancom 1,454 (98.91%) · no text missing 1,340 (91.16%) · heading-size text missing 1 | On 한글엔진 2.2.1 · Windows i7-14700 · 2026-11-23 |
| Same | 1,996 government press releases | same page count 1,982 (99.30%) · no text missing 1,966 (98.50%) · heading-size text missing 0 | 2.2.1 · iMac M1 · 2026-11-23 |
| Same | 3,432 statute annexes | same page count 3,375 (98.34%) · no text missing 3,398 (99.01%) · heading-size text missing 1 | 2.1.9 · Windows i7-14700 · 2026-11-22 |
| Open and save (engine) | 6,821 public HWP/HWPX documents (55,180 pages): open → save as HWPX → reopen | save failures 0 · hangs 0 · could not open 58 (13 encrypted · 42 old HWP 3.0 · 3 not really HWP) | 2.1.6 · MacBook · 2026-11-19 |
| .hwp output from form filling (`on_fill`) | 48 forms with fillable fields out of 80 statutory forms | All 48 returned as .hwp; text read back matched the filled text | 0.3.2 bundle · 2026-11-28 |

<sub>All values were measured by us. For rendering, the reference is the PDF that each agency posted, made with Hancom Hangul’s “Save as PDF”; “same as Hancom” only means it matches that PDF — not certification or partnership. Rendering was measured in editor-view mode with the On폭 fonts. 2.2.1, 2.1.9 and 2.1.6 are the builds used for measuring; as of 2026-11-28, the trial and local editions use engine 2.2.4 (2.2.3 plus five page-break fixes; the rendering measurements above have not been repeated with 2.2.4). `on_write` has no separate score yet; every `on_write` and `on_fill` result includes `check`, a read-back comparison of the file. Definitions are in the [measurement notes](https://github.com/on-munseo/on-munseo.github.io/blob/main/docs/benchmark.md#3-그리기--한글을-한컴과-같은-자리에) (Korean).</sub>

Weak spots: some text still goes missing — in 130 of the 1,470 complex documents part of the text does not show as it does in Hancom. Converting PDF or Office files with `on_to_hwpx` moves text and tables only, not images or font styles.

## What it does

| Tool | What it does | Guest |
|---|---|---|
| `on_write` | Markdown (headings, paragraphs, bold, bullets, numbering, Korean bullet style, tables, HTML tables, links, page breaks) to a plain HWPX. A draft that looks official is laid out in government style and marked `auto_style` (`plain: true` keeps it plain). Returns `check` (read-back comparison) and page count | yes |
| `on_fields` | Finds the blanks of an HWP/HWPX form (fields, labelled cells, signature spots, date spots, check boxes) and lists their `key`s | yes |
| `on_fill` | Fills a form with `values` (name: value), `checks` (boxes to tick), `replace` and `cells`. For .hwp forms, returns HWPX and .hwp after verification (`as` defaults to `both`; `as: "hwpx"` returns HWPX only). .hwpx forms always return HWPX only | yes |
| `on_to_hwpx` | Old .hwp keeps its layout; PDF, Word, Excel, PowerPoint and .hml are rebuilt from the extracted text and tables | key |
| `on_pdf` | A PDF with selectable text and nearly the same page and line breaks as Hancom | key |
| `on_pages` | Chosen pages (up to 4) as PNG images | key |
| `on_render_pages` | A page range such as “1-3,5” as PNG images, scale 0.5–1.5 | key |
| `on_stamp` | Places a seal image (PNG, JPEG) on the “(인)” or “(서명 또는 인)” spot of a form | key |

- The 3 guest tools were checked on 2026-11-26 by calling `tools/list` on the live server as a guest.
- Markdown up to 300,000 characters, tables up to 1,000 rows and 50 columns; `on_fill` up to 500 values of 5,000 characters each. Download links last 15 minutes.
- For .hwp output, `on_fill` replaces only changed paragraphs in the original; other records (document information and images) keep their original bytes. When the body changes, preview text is updated and the preview image is replaced with a blank image. The .hwp is returned only if its text, read back, matches the filled text. If this check fails or cannot be completed (for example, distribution-only, encrypted or large files), only HWPX is returned, with the reason.

## Connect

Of the three paths in the [installation guide](#installation-guide-for-people-and-ai-assistants) above (① local edition · ② pair address · ③ server edition), this section details ③, the server edition of this bundle, for each tool.

**Claude Code** — one line in the terminal (`-s user` makes it available in every folder):

```bash
claude mcp add --transport http -s user on-hwpx https://onmunseo.kr/mcp/hwpx
```

**Claude Code plugin** — adds ① the local edition (Node.js 20+; works on Windows too — the small launcher `plugin/run-local.mjs` starts npx). Installing several of these product plugins starts the local edition several times and shows the same tools more than once, so install just one. One line (Claude Code 2.1.275 or later):

```bash
claude plugin install on-hwpx --marketplace on-munseo/on-hwpx
```

In every app, the conversation in which you register the server does not get the tools yet. Restart the app once (Claude Code: `/exit`, then `claude`; VS Code: a new chat) or open a new conversation, and the tools are there from then on. Without a key, skip the sign-in step and use it as a guest.

> To use all document tools and the law tools (On 근거) together, add `https://onmunseo.kr/mcp` instead of this bundle (recommended — [On 문서](https://github.com/on-munseo/on-munseo.github.io)). If you add both, the same tools appear twice.

### Claude Code — more

- With a key: in Claude Code open `/mcp` → `on-hwpx` → Authenticate, and the On 문서 sign-in page opens. Enter your key there.
- To pass the key as a header: `claude mcp add --transport http -s user on-hwpx https://onmunseo.kr/mcp/hwpx --header "Authorization: Bearer <key>"`. This stores the key in `~/.claude.json`, so the sign-in page is the better way.
- Two-step plugin install (older versions): `claude plugin marketplace add on-munseo/on-hwpx`, then `claude plugin install on-hwpx@on-hwpx`. In a Claude Code chat: `/plugin marketplace add on-munseo/on-hwpx` → `/plugin install on-hwpx@on-hwpx`.
- Check: `claude mcp list` · remove: `claude mcp remove on-hwpx`.

### claude.ai · Claude Desktop (connectors)

Settings → Connectors → “Add custom connector”: name `On HWPX 만들기`, URL `https://onmunseo.kr/mcp/hwpx`, then Connect. With a key, enter it on the On 문서 sign-in page that opens; without one you are a guest. Menu names differ by plan and version, and some plans may not have this menu.

To add it to Claude Desktop through the config file, use the `mcp-remote` bridge (needs Node.js). macOS `~/Library/Application Support/Claude/claude_desktop_config.json` · Windows `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "on-hwpx": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://onmunseo.kr/mcp/hwpx"
      ]
    }
  }
}
```

To send a key as a header, append `"--header", "Authorization:${ON_AUTH}"` to `"args"` and add `"env": { "ON_AUTH": "Bearer <key>" }` (no space after the colon, so Windows does not split the argument). Restart Claude Desktop after saving.

### ChatGPT

1. Settings → Apps & Connectors → Advanced settings: turn on Developer mode (wording may differ by version).
2. Create a custom MCP server: name `On HWPX 만들기`, URL `https://onmunseo.kr/mcp/hwpx`, authentication “OAuth” if you have a key, otherwise “None”.
3. Enter your key on the On 문서 sign-in page, then turn the connector on from the tools (+) menu of a chat.

- ChatGPT receives a separate pass instead of your key (same permissions and daily quota). Revoking the key blocks the pass at once.
- Passing a file attached in the chat is not supported yet. Upload the file on On 문서 “자료 올리기” ([onmunseo.kr/start](https://onmunseo.kr/start)) and pass the 15-minute link; paste text directly.

### Codex

Without a key, add two lines to `~/.codex/config.toml`:

```toml
[mcp_servers.on-hwpx]
url = "https://onmunseo.kr/mcp/hwpx"
```

- `codex mcp add` opens the On 문서 sign-in window right away. With a key, enter it there; without one, close it (Ctrl-C) and use the two lines above.

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "on-hwpx": {
      "url": "https://onmunseo.kr/mcp/hwpx"
    }
  }
}
```

If your Cursor version cannot sign in to remote MCP servers (OAuth), add `"headers": { "Authorization": "Bearer <key>" }` (the key is then stored in the file).

### VS Code

`.vscode/mcp.json` in the workspace:

```json
{
  "servers": {
    "on-hwpx": {
      "type": "http",
      "url": "https://onmunseo.kr/mcp/hwpx"
    }
  }
}
```

To send a key as a header without writing it in the file, let VS Code ask for it on first start:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "on-key",
      "description": "On 문서 key",
      "password": true
    }
  ],
  "servers": {
    "on-hwpx": {
      "type": "http",
      "url": "https://onmunseo.kr/mcp/hwpx",
      "headers": {
        "Authorization": "Bearer ${input:on-key}"
      }
    }
  }
}
```

### Try it with curl

List the tools (add `-H "Authorization: Bearer <key>"` if you have a key):

```bash
curl -s https://onmunseo.kr/mcp/hwpx \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Call `on_write` — sending the request from a file keeps quotes and line breaks intact:

```bash
cat > call.json <<'EOF'
{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "on_write", "arguments": {"markdown": "# ○○ 회의 메모\n\n- 일시: 2026. 12. 1.(화) 14:00\n- 장소: ○○ 회의실\n"}}}
EOF
curl -s https://onmunseo.kr/mcp/hwpx \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  --data-binary @call.json
```

The reply had a one-page HWPX (7,225 bytes), `check.same: true` and a 15-minute link in `file.url` (2026-11-26, guest). The answer is the text in `result.content`. The server is stateless (Streamable HTTP, POST), so a single `tools/call` works without `initialize`. Opening the URL in a browser shows a short guide page.

## Examples

| If you say | This tool |
|---|---|
| “Turn this memo into an HWP file” | `on_write` |
| “(attaching a form) Which blanks does this form have?” | `on_fields` |
| “Fill in the name as 홍길동 and today’s date” | `on_fill` |
| “Convert this Word file to HWPX” | `on_to_hwpx` (key) |
| “Show me what page 3 looks like” | `on_pages` (key) |

The AI decides which tool to call; these are typical cases.

## Guest and key

|  | Guest (no key) | Key |
|---|---|---|
| How to connect | Add the URL with no authentication | Enter the key on the On 문서 sign-in page (OAuth), or send `Authorization: Bearer <key>` |
| Tools at this endpoint | 3 | 8 |
| Daily quota | 100 calls a day and 12 a minute (the statute tools `law_`·`med_` have their own 200 a day and 30 a minute) per internet address (IP), counted across all On 문서 endpoints and the web editor (through a Claude app connector, requests arrive from Anthropic server addresses, so the quota is counted per connection instead). When the shared guest quota for the day runs out, guest access closes until midnight Korea time | A daily quota and concurrency limit set per key |
| Size | 6 MB per request (base64 included) | 25 MB per file |
| Needs a key | — | `on_to_hwpx`, `on_pdf`, `on_pages`, `on_render_pages`, `on_stamp` |

- To get a key, write to `onmunseo.key [at] gmail.com` (subject “On 문서 열쇠 신청”), with what you will use it for and which bundle you need (e.g. On HWPX 만들기).
- A wrong or revoked key gives **401**; a bundle that is not in your key gives **403**. Too many calls in a short time give “too many requests” (429) — wait about a minute.
- Never append the key to the URL; it would end up in chat and access logs.

## Safety

1. **Nothing is kept.** Documents and text you send are handled in server memory only and discarded when done. No document files are stored; the access log holds only the key alias, tool name, request size, time taken and success (no contents, no file names).
2. **Rule-based, no AI.** Nothing that is not in the draft is added, and each file is read back and compared with the draft.
3. **Send only public documents or your own to this server-side address.** Handle internal documents of your organisation with the browser-only features of the [web editor](https://onmunseo.kr/app/) (open, edit and save HWP/HWPX, the pre-approval check, masking personal data). Documents with a written security marking (such as “대외비”, confidential) are not returned (except for keys specially allowed to).
4. **Safety limits stay on.** Size limits against attacks such as zip bombs, and refusal of distribution-only documents, are never lifted for convenience.
5. **Result files last 15 minutes.** Files are returned as links that work for 15 minutes.

Report security problems as described in [SECURITY.md](SECURITY.md).

## Good to know

- **This is a free trial service.** Features, quotas and URLs may change or stop. Changes are noted in [CHANGELOG.md](CHANGELOG.md).
- **Results are for reference.** Have a person check them before approval.
- .hwp output is available only when `on_fill` fills an original .hwp form. For other tools, including `on_write` and `on_to_hwpx`, open the HWPX in Hancom Hangul and use “Save As” if you need .hwp.
- Internet only — it cannot be used from closed government networks.
- Menus differ by app and version, so screens may not match the steps above. If something fails, see [SUPPORT.md](SUPPORT.md).

## Terms, privacy and notices

- Bulk collection of results and use of results to train other AI models are not allowed. Automated abuse (several keys to get around limits, non-stop calls, scraping results) leads to the key being cut off without notice. Extracting or reverse-engineering the engine, rules or code is not permitted.
- Summary: [terms in the MCP guide](https://github.com/on-munseo/on-munseo.github.io/blob/main/MCP.md#5-이용-조건약관-요약) (Korean). Full text: [terms of use](https://onmunseo.kr/terms) and [privacy policy](https://onmunseo.kr/privacy) (Korean).
- “Hangul”, “Hancom”, “HWP” and “HWPX” are trademarks or registered trademarks of Hancom Inc. On 문서 is an independent service with no affiliation, sponsorship or endorsement by Hancom Inc.
- Claude, ChatGPT, Cursor, VS Code and other names belong to their owners and are used only to explain how to connect. Full notices: [notices in the MCP guide](https://github.com/on-munseo/on-munseo.github.io/blob/main/MCP.md#고지) (Korean).

## Glossary

- **MCP** — Model Context Protocol, an open standard for AI tools to call outside tools. Add this URL as an MCP server and the AI calls these tools inside the chat.
- **Remote MCP server** — An MCP server reached over the internet; nothing to install on your computer.
- **Bundle endpoint** — A URL that carries one On 문서 feature set (`/mcp/text` and so on). Everything is at `/mcp`.
- **Key (열쇠)** — The access value issued by On 문서, with a daily quota and a set of bundles. Keep it secret.
- **Guest (손님)** — Use without a key: some tools and a small daily quota, right away.
- **OAuth (sign-in page)** — You enter the key on the On 문서 sign-in page when connecting; the app receives a separate pass instead of the key.
- **HWPX** — The XML format of Korean Hangul documents (KS X 6101 OWPML); .hwp is the older format.
- **base64** — A way of writing a file as text, used to put a file inside JSON.
- **Upload link (15 minutes)** — Uploading a file on the On 문서 web ([onmunseo.kr/start](https://onmunseo.kr/start)) gives a link that works for 15 minutes; pass it as `file_url` from AI chats that cannot send files. AI tools that can run commands (Claude Code and others) can upload with one line, `curl -s --data-binary @file -H "x-file-name: name" https://onmunseo.kr/api/drop`, and get the same link (`url`) — faster than base64, and uploads do not count against the daily quota.
- **Field (누름틀)** — A fill-in box built into an HWP form; `on_fields` finds it with its name.
- **Page image** — One page of the document drawn as a PNG, so the AI can see the layout.

## Other On 문서 bundles

| Product | Repository | Endpoint (after `https://onmunseo.kr`) |
|---|---|---|
| **On 문서 (all)** | [on-munseo.github.io](https://github.com/on-munseo/on-munseo.github.io) — web editor and every MCP tool | `/mcp` |
| On 글꺼내기 | [on-text](https://github.com/on-munseo/on-text) | `/mcp/text` |
| On 결재점검 | [on-check](https://github.com/on-munseo/on-check) | `/mcp/check` |
| On 개인정보 가리기 | [on-mask](https://github.com/on-munseo/on-mask) | `/mcp/mask` |
| On HWPX 만들기 | this repository | `/mcp/hwpx` |
| On 공문서 쓰기 | [on-gov](https://github.com/on-munseo/on-gov) | `/mcp/gov` |
| On 글 다듬기 | [on-tidy](https://github.com/on-munseo/on-tidy) | `/mcp/tidy` |
| On 근거 | [on-geungeo](https://github.com/on-munseo/on-geungeo) | `/mcp/law` |
| On폭 글꼴 (fonts) | [napurrin/onpok-fonts](https://github.com/napurrin/onpok-fonts) — free fonts (SIL OFL 1.1) · not needed for the MCP install (optional) | — |

## Measurements and comparisons (reference)

Measured by us on the same documents with the same scorer — not an official ranking. Versions, conditions and definitions are in the [benchmark notes](https://github.com/on-munseo/on-munseo.github.io/blob/main/docs/benchmark.md) (Korean). Values for this bundle alone are in [Measured results](#measured-results) above.

| Same conditions as HWP editors/engines (rhwp family) | On 한글엔진 2.2.1 | Base engine rhwp v0.9.0 |
|---|---|---|
| 1,470 complex public documents — same page count as the Hancom PDF | 1,454 | 1,410 |
| Same — documents with some text missing | 130 | 229 |
| Same — documents with heading-size text missing | 1 | 55 |

- Measured with the same measurer on a Windows PC (2026-11-22~23). The comparison is with the original release of rhwp (MIT), the open-source engine On 한글엔진 is built on.

## License

Text is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); configuration files (`server.json`, `.claude-plugin/`, `plugin/`) are MIT. The names “On 문서” and “On HWPX 만들기” and the logo are not covered by these licenses. The engine and server code of the service are not in this repository and are not public. See [LICENSE](LICENSE).

---

Made by [napurrin](https://github.com/napurrin), who builds and maintains it while learning from Coco.
