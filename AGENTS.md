# AGENTS.md

Instructions for coding agents working in this repo. The repo publishes Twilio's Agent Skills and the Twilio docs MCP server configuration as the `twilio-developer-kit` plugin for Claude Code, Cursor and Codex.

## Layout

```
skills/twilio/<skill-name>/
  SKILL.md              The skill itself
  agents/openai.yaml    Display name, short description, icons and default prompt for Codex and ChatGPT
  assets/icon-small.png
  assets/icon-large.png
  references/           Optional longer material the skill links to
.claude-plugin/         plugin.json and marketplace.json for Claude Code
.cursor-plugin/         plugin.json and marketplace.json for Cursor
.codex-plugin/          plugin.json for Codex and ChatGPT
mcp.json                Docs MCP server (https://mcp.twilio.com/docs), read by Cursor
mcp/README.md           MCP setup per IDE
```

The manifests point at skill folders, so a new skill folder is picked up without editing them.

## Writing a skill

- The folder name and the `name` field in the frontmatter must match, and both start with `twilio-`.
- The `description` field says what the skill does and when an agent should use it. Agents choose skills from this text alone, so name the products and the user's task in it.
- Keep the body in the existing section order: Overview, Prerequisites, Quickstart, Key Patterns, CANNOT, Next Steps.
- The CANNOT section lists hard limits and common mistakes. Every skill should have one.
- Keep SKILL.md under 500 lines where possible. Move long tables and examples into `references/` and link to them.
- Add `agents/openai.yaml` and both icons for every new skill. Copy them from an existing skill and change the text.
- When a skill refers to another skill, use the other skill's exact folder name and check that it exists.

## Accuracy

- Check product facts against current Twilio docs before changing them. The docs MCP server (`twilio__search`, `twilio__retrieve`) is the fastest way to do that.
- Never put real account SIDs, auth tokens, API keys, phone numbers or service SIDs in a skill. Use placeholders such as `ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` and `+15551234567`.

## Manifests and releases

- The version appears in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.cursor-plugin/plugin.json`, `.cursor-plugin/marketplace.json` and `.codex-plugin/plugin.json`. Bump all of them together.
- The docs MCP server URL is in both `mcp.json` and `.claude-plugin/plugin.json`. Change both if it moves.
- Codex listing fields have limits: `displayName` and `shortDescription` 30 characters, at most 25 keywords and 3 default prompts.
- Run `claude plugin validate .` before opening a PR.

## Commits and PRs

- One logical change per commit. Start the subject with the skill name, for example `twilio-verify-send-otp: fix rate limit`.
- Release commits are titled `Release x.y.z` and list user-facing changes in the body.
