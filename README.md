# pptcli — AI PowerPoint CLI / PPTX Generator from Natural-Language Prompts

**pptcli** turns a written prompt into a real, editable `.pptx` deck — no templates, no manual layout, no PowerPoint app required. pptcli is the PowerPoint generator inside the **OfficeCLI** toolkit, distributed as a single cross-platform binary on npm and Homebrew.

[![npm](https://img.shields.io/badge/npm-officecli-red?logo=npm)](https://www.npmjs.com/package/officecli)
[![Source](https://img.shields.io/badge/source-officecli%2Fofficecli-blue?logo=github)](https://github.com/officecli/officecli)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/ezAHMkdG)
[![Website](https://img.shields.io/badge/site-officecli.io-1f6feb)](https://officecli.io)

---

## Install

```bash
npm install -g officecli
```

Or via Homebrew:

```bash
brew install officecli/homebrew-officecli/officecli
```

> Pick one channel. If you previously installed via Homebrew and now want npm, uninstall the Homebrew formula first. Full install guide: [officecli/officecli](https://github.com/officecli/officecli#quick-start).

After install, the first run uses hosted anonymous trial access — no API key, no local model endpoint needed.

---

## Generate a PowerPoint deck from a prompt

```bash
officecli new pptx "Q3 Business Review" \
  --prompt "Create a six-slide executive deck covering growth, retention, risks, and next-quarter actions."
```

What pptcli does under that single command:

- Plans the slide structure from your prompt (sections, titles, bullets)
- Generates and embeds suitable images automatically (use `--no-images` for a text-only deck)
- Writes a real `.pptx` file to `./output/` — editable in PowerPoint, Keynote, Google Slides, and WPS
- Optionally returns a public preview URL when online publishing is configured

---

## More examples

**From a prompt file**

```bash
officecli new pptx "Investor Pitch" --prompt-file ./pitch.txt
```

**Higher-quality interactive mode**

```bash
officecli new pptx "Annual Strategy Deck" --mode best
```

**Text-only deck (no AI images)**

```bash
officecli new pptx "Internal Draft" --prompt "..." --no-images
```

**Custom output directory**

```bash
officecli new pptx "Enterprise Collaboration Platform" --prompt-file ./brief.txt --out ./dist
```

**JSON output for automation / CI**

```bash
officecli new pptx "Quarterly Update" --prompt-file ./q.txt --json
```

**Skip online publish (local only)**

```bash
officecli new pptx "Internal Draft" --prompt "..." --no-publish
```

**Score / review an existing deck**

```bash
officecli score pptx ./output/Enterprise-Collaboration-Platform.pptx
```

Full command reference: [officecli/officecli → Command Cheatsheet](https://github.com/officecli/officecli#command-cheatsheet).

---

## Feature highlights

| Capability | Flag / command |
| --- | --- |
| Natural-language → real `.pptx` | `officecli new pptx <title> --prompt "..."` |
| Embedded AI-generated images | enabled by default for PPTX |
| Text-only deck | `--no-images` |
| Higher-quality planner | `--mode best` |
| Prompt from file | `--prompt-file path` |
| Custom output dir | `--out ./dist` |
| JSON output for automation | `--json` |
| Skip online publish | `--no-publish` |
| Score / review a `.pptx` | `officecli score pptx <file>` |
| Persistent TUI | `officecli` (no args) |

---

## What pptcli is built for

- **Sales engineers** generating customer-specific decks on demand
- **Founders** turning a written narrative into an investor pitch deck
- **Product managers** producing weekly status decks from bullet notes
- **Consultants** scaffolding client review decks from a brief
- **Engineering teams** automating quarterly business review (QBR) decks in CI
- **AI agents / Claude Code plugins** that need to emit `.pptx` artifacts programmatically

---

## Claude Code marketplace plugin

OfficeCLI ships as an official Claude Code marketplace plugin, so agents can generate `.pptx` files directly from inside Claude Code:

```text
/plugin marketplace add officecli/officecli
/plugin install officecli@officecli
```

Details: [officecli/officecli → Claude Marketplace Install](https://github.com/officecli/officecli#claude-marketplace-install).

---

## Hosted vs external runtime

- **Hosted (default)** — fastest path. Free trial on first install, then `officecli login` and buy hosted credits at [officecli.io/pricing](https://officecli.io/pricing). `login` prints a URL and short code, so it works in headless / remote shells too.
- **External** — point pptcli at your own model endpoint:

  ```bash
  officecli config set-runtime external
  officecli config set-generation
  ```

  External mode is free and unlimited for standalone image generation and uses the image provider you configure.

---

## Related document CLIs

pptcli is one of the document generators in the OfficeCLI toolkit. Sibling tools share the same install and the same prompt-driven workflow:

- 🎞 PowerPoint — **pptcli** · `officecli new pptx` · [pptcli/pptcli](https://github.com/pptcli/pptcli)
- 📊 Excel — **excelcli** · `officecli new xlsx` · [excelcli/excelcli](https://github.com/excelcli/excelcli)
- 📝 Word — **wordcli** · `officecli new docx` · [wordcli/wordcli](https://github.com/wordcli/wordcli)

---

## Links

- 🏠 Source & releases: **https://github.com/officecli/officecli**
- 📦 npm: **https://www.npmjs.com/package/officecli**
- 🌐 Website: **https://officecli.io**
- 💬 Discord: **https://discord.gg/ezAHMkdG**
