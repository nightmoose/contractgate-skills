# contractgate-skills

Agent skills for [DataContractGate](https://www.datacontractgate.com) and
[AISchemaGate](https://www.aischemagate.com), two products backed by the same
hosted validation engine. The `datacontractgate` skill checks inbound events,
webhooks, and pipeline records against a YAML data contract — field types,
patterns, enums, ranges, required fields — and passes, quarantines, or
rejects each one before it reaches a warehouse or lakehouse. The
`aischemagate` skill checks a model's or agent's own structured JSON output
against a contract and drives a client-side repair loop: a failing output is
sent back to the model together with the specific violations so it can try
again, a few times at most, before the skill gives up and reports what still
fails. Both skills start from nothing: an agent can try a contract with no
credential at all, then mint a time-limited sandbox key with one
unauthenticated request — no human has to fill out a signup form just to
wire up an integration.

The same hosted API is also exposed directly as a keyless remote
Streamable HTTP MCP server at
[`https://www.datacontractgate.com/api/mcp`](https://www.datacontractgate.com/api/mcp).
It needs no connection authentication and offers five tools:
`validate_payload`, `infer_contract`, `lint_contract`,
`list_contract_templates`, and `mint_sandbox_key`.

## Supply-chain statement

This repository is pure Markdown `SKILL.md` files, JSON manifests, and a
PNG icon. Zero install scripts, zero executable code, zero third-party
dependencies. A GitHub Actions workflow lints the repository on every push
and pull request to keep it that way — it fails the build if any script
file, lockfile, executable bit, symlink, or disallowed file extension shows
up.

## Layout

```
README.md
LICENSE
plugin.json                      portable Agent Plugins manifest (root)
mcp.json                         portable Agent Plugins remote MCP server manifest (root)
.mcp.json                        Codex-compatible remote MCP server manifest
.claude-plugin/plugin.json        Claude Code plugin manifest
.claude-plugin/marketplace.json   Claude Code marketplace manifest
.cursor-plugin/plugin.json        Cursor plugin manifest
.codex-plugin/plugin.json         Codex-compatible plugin manifest
.agents/plugins/marketplace.json  Codex repo marketplace manifest
gemini-extension.json             Gemini CLI extension manifest
skills/datacontractgate/SKILL.md  inbound data-contract enforcement skill
skills/aischemagate/SKILL.md      LLM/agent JSON output validation skill
.github/workflows/lint.yml        supply-chain hygiene check
```

## Install

**Claude Code**

```
/plugin marketplace add nightmoose/contractgate-skills
/plugin install contractgate-skills@nightmoose
```

**Cursor**

Add the marketplace entry from chat, or point the plugin marketplace at the
git URL:

```
https://github.com/nightmoose/contractgate-skills
```

**OpenAI Codex**

```
codex plugin marketplace add nightmoose/contractgate-skills
codex plugin add contractgate-skills@nightmoose
```

**Gemini CLI**

```
gemini extensions install https://github.com/nightmoose/contractgate-skills
```

**Snowflake CoCo**

```
git clone https://github.com/nightmoose/contractgate-skills
cp -R contractgate-skills/skills/datacontractgate ~/.snowflake/cortex/skills/datacontractgate
cp -R contractgate-skills/skills/aischemagate ~/.snowflake/cortex/skills/aischemagate
```

**Any other coding agent**

Hand the repository URL, or
[https://app.datacontractgate.com/llms.txt](https://app.datacontractgate.com/llms.txt),
to your coding agent and ask it to wire up the integration directly.

## API keys and sandbox limits

Both skills can mint a sandbox key with a single unauthenticated request —
no signup form. That key is real and works immediately, but it is
intentionally limited: it expires 48 hours after it is minted, is capped at
3 contracts per sandbox organization (3 versions per contract) and 500
validation events per day, is rate limited to 2 requests per second with a
burst of 5, and only a short allowlist of routes accepts it. Minting itself
is capped at 3 keys per source IP address per rolling 24 hours. The key goes
in the `X-Api-Key` header (not `Authorization: Bearer`) and should be read
from an environment variable named `CONTRACTGATE_API_KEY` — never commit or
print it. For continued use beyond the sandbox window, a human creates an
account on the hosted dashboard and issues a permanent key from Account ->
API keys.

## Links

- [datacontractgate.com](https://www.datacontractgate.com)
- [aischemagate.com](https://www.aischemagate.com)
- [DataContractGate llms.txt](https://app.datacontractgate.com/llms.txt)
- [AISchemaGate llms.txt](https://www.aischemagate.com/llms.txt)
- [Integration playbook](https://app.datacontractgate.com/llm-integration.md)
- [Privacy policy](https://app.datacontractgate.com/privacy)
- [Terms of service](https://app.datacontractgate.com/terms)

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 NightMoose, Inc.
