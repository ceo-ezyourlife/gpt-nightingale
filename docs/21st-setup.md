# 21st.dev integration

This repository contains a project-scoped Claude Code MCP configuration in `.mcp.json`. It uses `API_KEY_21ST` from the environment and never embeds credentials. No credentials are stored in this repository.

Create a fresh key at https://21st.dev/settings/api-keys and store it securely in your local environment. Revoke any key previously disclosed in chat or other messages.

## Claude Code

From the repository root, in macOS zsh:

```sh
read -s 'API_KEY_21ST?21st.dev API key: '
export API_KEY_21ST
claude
```

Approve the project MCP configuration when prompted, then use `/mcp` to verify the 21st connection. Alternatively run `npx @21st-dev/cli@latest init --client claude` and follow its setup.

## Codex

Run `npx @21st-dev/cli@latest init --client codex` in your local coding environment and complete authentication. Use `codex mcp list` to inspect configured servers. GitHub repository access by itself does not activate an MCP server in a coding client.

## Design scope

Use actual 21st.dev components for the next React/Tailwind UI-only iteration. Preserve the existing discovery flow and responsive design. No backend, AI architecture engine, database, payment integration or production deployment. The existing HTML prototype is unchanged.

Official documentation: https://docs.21st.dev/mcp
