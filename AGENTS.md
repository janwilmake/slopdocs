# Slopdocs documentation: instructions for agents

## About this project

- These are the docs for [Slopdocs](https://slopdocs.com), a host for Mintlify-compatible docs with agent features (llms.txt, Markdown pages, skill.md, an MCP server).
- The site is published by Slopdocs itself at https://slopdocs.slopdocs.com, from the `main` branch.
- Pages are MDX files with YAML frontmatter. Configuration lives in `docs.json` (Mintlify format).
- Every new page must be added to `navigation` in `docs.json`, or it won't show in the sidebar.
- Only use components listed on `build/components.mdx`. Slopdocs renders those; others may not.
- To read the live docs as text: https://slopdocs.slopdocs.com/llms-full.txt, or connect the MCP server at https://slopdocs.slopdocs.com/mcp.

## Terminology

- "Slopdocs" (capital S) for the product; `slopdocs` only in code, URLs and the logo.
- "site" for one published docs site, "repo" for the GitHub repository behind it.
- "agent" for AI tools such as Claude, Cursor or ChatGPT.
- "subdomain" for the `name` in `name.slopdocs.com`.

## Style

- Active voice and second person ("you").
- Short sentences, one idea each. Plain words.
- Sentence case for headings.
- Bold for UI elements: click **Publish**.
- Code formatting for files, paths, commands, URLs and config keys.
- Describe only what Slopdocs does today. Put planned features under "Not yet" in `reference/compatibility.mdx`.

## Content boundaries

- Don't document internals of the Slopdocs worker beyond what users need (URLs, config, behavior).
- Don't promise private repos or custom domains: they aren't supported yet.
