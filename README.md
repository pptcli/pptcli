# pptcli — AI PowerPoint CLI / PPTX Generator from Natural Language Prompts

> **pptcli** is the dedicated landing page for users searching for a **PowerPoint CLI**, **PPTX generator**, **AI PowerPoint tool**, or **command-line `.pptx` maker**.
> The actual implementation, releases, and documentation live in **[officecli/officecli](https://github.com/officecli/officecli)** — a single command-line tool that turns natural-language prompts into `PPTX`, `DOCX`, `XLSX`, `Report`, and standalone image files.

[![Go to officecli](https://img.shields.io/badge/source-officecli%2Fofficecli-blue?logo=github)](https://github.com/officecli/officecli)
[![npm](https://img.shields.io/badge/npm-officecli-red?logo=npm)](https://www.npmjs.com/package/officecli)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/ezAHMkdG)
[![Website](https://img.shields.io/badge/site-officecli.io-1f6feb)](https://officecli.io)

---

## 👉 Looking for the PowerPoint CLI? Use [officecli](https://github.com/officecli/officecli)

`pptcli` is a thin pointer repository. **PPTX generation is implemented inside [`officecli`](https://github.com/officecli/officecli)** under the `officecli new pptx` command.

```bash
npm install -g officecli
officecli new pptx "Q3 Business Review" \
  --prompt "Create a six-slide executive deck covering growth, retention, risks, and next-quarter actions."
```

That single command will:

- Plan the slide structure from your prompt
- Generate and embed relevant images automatically (use `--no-images` for a text-only deck)
- Write a real `.pptx` file to `./output/`
- Optionally return a public preview URL when online publishing is configured

---

## Why a separate `pptcli` repository?

Many users search GitHub and Google for terms like:

- `powerpoint cli`
- `pptx cli`
- `ppt generator command line`
- `ai powerpoint generator`
- `generate pptx from prompt`
- `text to pptx`
- `markdown to pptx cli`
- `nodejs powerpoint generator cli`
- `golang pptx tool`

This repository exists so those searches land directly on the canonical project at **[github.com/officecli/officecli](https://github.com/officecli/officecli)** instead of dead ends.

There is **no separate `pptcli` binary**. Install `officecli` and use the `new pptx` subcommand — it is the PowerPoint CLI you are looking for.

---

## Quick Start (uses officecli under the hood)

### 1. Install

```bash
npm install -g officecli
```

Or via Homebrew:

```bash
brew install officecli/homebrew-officecli/officecli
```

> Only use one install channel at a time. See the full guide in [officecli/officecli](https://github.com/officecli/officecli#quick-start).

### 2. Generate a PowerPoint deck from a prompt

```bash
officecli new pptx "Enterprise Collaboration Platform" \
  --prompt "Six slides: vision, product pillars, architecture, security, roadmap, pricing."
```

### 3. Generate from a prompt file

```bash
officecli new pptx "Investor Pitch" --prompt-file ./pitch.txt
```

### 4. Higher-quality interactive mode

```bash
officecli new pptx "Annual Strategy Deck" --mode best
```

### 5. Text-only deck (no AI images)

```bash
officecli new pptx "Internal Draft" --prompt "..." --no-images
```

### 6. Score / review an existing `.pptx`

```bash
officecli score pptx ./output/Enterprise-Collaboration-Platform.pptx
```

### 7. JSON output for automation

```bash
officecli new pptx "Quarterly Update" --prompt-file ./q.txt --json
```

Full command reference: **[officecli/officecli → Command Cheatsheet](https://github.com/officecli/officecli#command-cheatsheet)**.

---

## Feature highlights (provided by officecli)

| Feature | Flag / command |
| --- | --- |
| Natural-language → real `.pptx` | `officecli new pptx <title> --prompt "..."` |
| Embedded AI-generated images | enabled by default for PPTX |
| Text-only mode | `--no-images` |
| Higher-quality planner | `--mode best` |
| Prompt from file | `--prompt-file path` |
| Custom output dir | `--out ./dist` |
| JSON output (CI / automation) | `--json` |
| Skip online publish | `--no-publish` |
| Score / review a deck | `officecli score pptx <file>` |
| Persistent TUI | `officecli` (no args) |

---

## Use cases this PPT CLI is built for

- **Sales engineers** generating customer-specific decks on demand
- **Founders** turning a written narrative into an investor pitch
- **Product managers** producing weekly status decks from bullet notes
- **Consultants** scaffolding client review decks from a brief
- **Engineering teams** automating quarterly business review (QBR) decks in CI
- **AI agents / Claude Code plugins** that need to emit `.pptx` artifacts

For **DOCX** generation, see **[wordcli](https://github.com/pptcli/wordcli)** → also implemented in [officecli](https://github.com/officecli/officecli).
For **XLSX** generation, see **[excelcli](https://github.com/pptcli/excelcli)** → also implemented in [officecli](https://github.com/officecli/officecli).

---

## Claude Code marketplace plugin

`officecli` ships as an official Claude Code marketplace plugin, so agents can generate `.pptx` files directly from inside Claude Code:

```text
/plugin marketplace add officecli/officecli
/plugin install officecli@officecli
```

Details: [officecli/officecli → Claude Marketplace Install](https://github.com/officecli/officecli#claude-marketplace-install).

---

## FAQ

**Q: Is `pptcli` a separate tool from `officecli`?**
No. `pptcli` is an SEO landing repository. The actual PowerPoint CLI is **[officecli](https://github.com/officecli/officecli)**, invoked as `officecli new pptx`.

**Q: Does it produce real `.pptx` files or just HTML/PDF?**
Real, editable `.pptx` files that open in Microsoft PowerPoint, Keynote, Google Slides, and WPS.

**Q: Does it need an API key?**
No key is needed for the hosted trial. After the trial, run `officecli login`, then buy hosted credits at [officecli.io/pricing](https://officecli.io/pricing), or switch to your own model endpoint with `officecli config set-runtime external`.

**Q: Does it work in headless / CI environments?**
Yes — `officecli login` prints a URL and short code that works without a local browser, and `new pptx` supports `--json` output.

---

## Links

- 🏠 Canonical repo: **https://github.com/officecli/officecli**
- 📦 npm: **https://www.npmjs.com/package/officecli**
- 🌐 Website: **https://officecli.io**
- 💬 Discord: **https://discord.gg/ezAHMkdG**
- 📊 XLSX CLI: **https://github.com/pptcli/excelcli**
- 📝 DOCX CLI: **https://github.com/pptcli/wordcli**

---

## Keywords

`powerpoint cli` · `pptx cli` · `ppt cli` · `pptcli` · `ai powerpoint` · `ai pptx generator` · `text to pptx` · `prompt to pptx` · `markdown to pptx` · `generate powerpoint from prompt` · `command line presentation generator` · `pptx automation` · `pptx from natural language` · `claude code pptx plugin` · `llm powerpoint generator` · `golang pptx` · `nodejs pptx cli`
