# Mantine Extensions Hub

<div align="center">

  <img width="256" height="309" alt="logo-256" src="https://github.com/user-attachments/assets/1889e952-1076-4879-9746-703f5aaf6325" />

</div>

<div align="center">
  <p><img src="https://raw.githubusercontent.com/gfazioli/gfazioli/master/glancecard/mantine-extensions-hub.svg" width="880" alt="mantine-extensions-hub at a glance, refreshed daily: commits, releases, stars, issues and pull requests, a year of commit activity, the weekly rhythm, languages, latest commits and releases, contributors" /><br>
  <sub>Made with <a href="https://github.com/gfazioli/glancecard">glancecard</a> · refreshed daily</sub></p>
</div>

The public side of the **[Mantine Extensions Hub](https://mantine-extensions.vercel.app/)**. Two things live here: the plugin that teaches the extensions to your coding agent, and the place to suggest an extension that the Hub does not list yet.

## For your coding agent

The plugin has a skill, which tells the agent when to reach for an extension and when Mantine alone is enough, and the Hub's MCP server with the documentation of every `@gfazioli/mantine-*` package.

Claude Code:

```bash
claude plugin marketplace add gfazioli/mantine-extensions-hub
claude plugin install mantine-extensions@mantine-extensions
```

Since Claude Code 2.1.275 one line does both, inside a session: `/plugin install mantine-extensions --marketplace gfazioli/mantine-extensions-hub`

Codex:

```bash
codex plugin marketplace add gfazioli/mantine-extensions-hub
codex plugin add mantine-extensions@mantine-extensions
```

Any other agent, the skill alone:

```bash
npx skills add gfazioli/mantine-extensions-hub
```

The server's address is `https://mantine-extensions.vercel.app/mcp`, free and with no key. The setup for Claude, Cursor, VS Code, Windsurf and ChatGPT is on the [Hub](https://mantine-extensions.vercel.app/docs/agents).

## How to suggest a missing Mantine extension

1. Go to the **Issues** section of this repository.
2. Click on **New issue** and select the [template](https://github.com/gfazioli/mantine-extensions-hub/issues/new?template=suggest-mantine-extensions-that-are-not-listed-on-the-website.md
) for suggesting a missing Mantine extension.
3. Fill in the requested details (extension name, description, links, and any additional context).
4. Submit the issue.

Your suggestions help keep the Mantine Extensions Hub up to date and useful for the community. 

Thank you for contributing!
