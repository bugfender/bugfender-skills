# Bugfender Plugin

Bugfender plugin and companion skills for Claude, ChatGPT, Codex, and compatible agent clients.

## Included Skills

- `skills/bugfender`: investigate crashes, issues, feedback, devices, and logs through the Bugfender MCP server
- `skills/bugfender-sdk-setup`: detect the target platform, fetch the canonical Bugfender SDK snippet, and adapt setup steps to a real repository

The Claude Directory bundle contains a separate investigation-only skill. Software installation guidance remains available in the portable Codex/OpenAI package but is excluded from the public Claude Directory submission to comply with its text policy.

## Requirements

- the Bugfender MCP server from [`bugfender/bugfender-mcp`](https://github.com/bugfender/bugfender-mcp)
- a client that supports installing skills from GitHub

## Plugin Package

The repository root is a distributable Bugfender plugin package. It contains:

- the Bugfender investigation and SDK setup skills
- the hosted Bugfender MCP connection at `https://mcp.bugfender.com/mcp`
- OpenAI display metadata, starter prompts, legal URLs, and icon
- a repo-local marketplace entry for ChatGPT and Codex testing

The MCP configuration contains no client secret or user token. Compatible clients discover Bugfender OAuth from the protected resource and authorization-server metadata and store the resulting user grant themselves.

Validate the package before installing it:

```bash
./scripts/validate-plugin.sh
```

Create the uploadable archive:

```bash
./scripts/package-plugin.sh
```

The archive is written to `dist/bugfender-plugin-1.0.1.zip`.

For strict validation, evaluations, coordinated versioning, and reproducible release artifacts, see [RELEASING.md](./RELEASING.md).

### Install from the private Claude marketplace

From the repository root:

```bash
claude plugin marketplace add ./
claude plugin install bugfender@bugfender-private
```

Restart Claude Code after installation. Complete Bugfender OAuth in the browser the first time a tool is used; the package contains no client secret or user token.

For development without installing the marketplace entry:

```bash
claude --plugin-dir ./claude-directory
```

Upgrade or uninstall the marketplace plugin with:

```bash
claude plugin update bugfender@bugfender-private
claude plugin uninstall bugfender@bugfender-private
claude plugin marketplace remove bugfender-private
```

Run the isolated clean-install lifecycle test with `./scripts/test-claude-marketplace.sh`. Follow the real OAuth, revocation, and client-preview checks in [Claude marketplace acceptance testing](./docs/claude-marketplace-testing.md).

### Install from the local marketplace

From the repository root, build the local package, then add the marketplace and install the plugin:

```bash
./scripts/package-plugin.sh
codex plugin marketplace add .
codex plugin add bugfender@bugfender-local
```

Restart the ChatGPT desktop app after the first marketplace installation. Open **Plugins**, select **Bugfender Local**, install **Bugfender**, and complete the OAuth connection when prompted.

To refresh an existing local installation after changing this repository:

```bash
codex plugin marketplace upgrade bugfender-local
```

### Smoke test

Start a fresh ChatGPT or Codex task and run these prompts in order:

1. `Use Bugfender to tell me who I am.`
2. `List my Bugfender apps.`
3. `Investigate the most important Bugfender issue from the last 24 hours without changing it.`
4. For the portable Codex/OpenAI package, in a disposable sample repository: `Use the Bugfender SDK setup skill to detect this project's platform and show the minimum setup plan. Do not edit files.`

Confirm that OAuth linking completes, Bugfender tools are available, investigation remains read-only unless a write is explicitly requested, and the SDK setup skill detects the repository before suggesting changes.

### Install and test with Claude Code

Validate the Claude manifest with a recent Claude Code release:

```bash
claude plugin validate --strict ./claude-directory
```

Load the repository for one development session:

```bash
claude --plugin-dir ./claude-directory
```

Claude loads the directory-safe investigation skill as `/bugfender:bugfender`. When a Bugfender tool is used for the first time, complete the OAuth connection in the browser. Do not paste manually provisioned tokens into Claude.

Example requests:

1. `Use Bugfender to tell me who I am.`
2. `Investigate the highest-impact crash in the last 24 hours without changing anything.`
3. `Summarize the main Bugfender issue trends for this app during the last week.`

If Claude reports that the connector is unavailable or unauthorized, open the Bugfender MCP connection, complete or repeat OAuth, and retry `who_am_i`. The plugin must not ask for API tokens or client secrets.

## Install

In the agent chat inside your IDE, run:

```text
Use $skill-installer to install these skills from https://github.com/bugfender/bugfender-skills:
- skills/bugfender
- skills/bugfender-sdk-setup
```

After installation, restart the client and use:

```text
Use $bugfender-sdk-setup to set up Bugfender in this app with the minimum required changes.
```

## Repository Layout

```text
skills/bugfender/                                portable investigation workflow
skills/bugfender-sdk-setup/                      portable SDK onboarding workflow
claude-directory/skills/bugfender/               Claude Directory investigation workflow
claude-directory/.mcp.json                     hosted MCP configuration
claude-directory/.claude-plugin/plugin.json    Claude plugin manifest
assets/                        plugin icon
.codex-plugin/plugin.json      Codex compatibility manifest
.claude-plugin/marketplace.json private Claude marketplace
.agents/plugins/marketplace.json repo-local test marketplace
plugin.json                    portable plugin manifest
README.md                      installation and usage
```
