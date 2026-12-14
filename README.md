<p align="center">
  <a href="https://slopdocs.com"><img src="logo/light.svg" alt="Slopdocs" height="64"></a>
</p>

<p align="center"><b>Docs for people and their agents.</b><br>
Push MDX to GitHub, get a fast docs site with search, <code>llms.txt</code>, Markdown pages and an MCP server.</p>

<p align="center">
  <a href="https://slopdocs.com">slopdocs.com</a> ·
  <a href="https://slopdocs.slopdocs.com">Docs</a> ·
  <a href="https://slopdocs.slopdocs.com/llms.txt">llms.txt</a>
</p>

---

This repo holds the documentation for [Slopdocs](https://slopdocs.com), and it is published with Slopdocs itself at **[slopdocs.slopdocs.com](https://slopdocs.slopdocs.com)**.

It's also a starter: fork it, edit the pages, and publish your fork at [slopdocs.com](https://slopdocs.com).

## What's in here

| Path | What it is |
| --- | --- |
| `docs.json` | Site config: name, colors, logo and navigation (Mintlify format) |
| `*.mdx`, `build/`, `agents/`, `reference/` | The pages |
| `logo/`, `favicon.svg` | The Slopdocs logo, for light and dark backgrounds |
| `AGENTS.md` | Writing guidelines for AI agents editing these docs |

## Edit the docs

1. Edit or add an `.mdx` page.
2. Add new pages to `navigation` in `docs.json`.
3. Push to `main`. A push webhook makes the change live within seconds.

Every branch gets a preview at `https://{branch}--slopdocs.slopdocs.com`, and the `Docs preview` workflow comments the link on each pull request.

## Publish your own docs

```bash
curl -X POST https://www.slopdocs.com/api/sites \
  -H "content-type: application/json" \
  -d '{"repo":"you/your-docs","subdomain":"you"}'
```

Then read the [Quickstart](https://slopdocs.slopdocs.com/quickstart).

## The logo

The mark is a docs page melting into drips, with an amber dog-ear and droplet. The files are in `logo/` (with the wordmark) and `favicon.svg` (the mark alone, which adapts to dark mode). The colors are:

| Color | Hex |
| --- | --- |
| Heron blue | `#2F5A73` |
| Reed amber | `#D08A12` |
| Paper | `#F6F4EE` |
| Ink | `#172026` |

The wordmark is set in [Fraunces](https://fonts.google.com/specimen/Fraunces) SemiBold, converted to outlines.
