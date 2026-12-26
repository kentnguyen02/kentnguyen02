<div align="center">

# Nguyen Phuc Nguyen (Kent)

### I build security and reliability tooling for AI agents.

🇻🇳 Vietnam · open to remote & hybrid

</div>

## [Cloak](https://github.com/kentnguyen02/cloaksecret) · Windows beta

I built Cloak so my AI tools can call a provider without keeping its API key in their configuration files.
Supported apps store a reference. A local proxy retrieves the key from an encrypted Vault and adds it to requests for the configured provider.

[Try the simulated Playground](https://cloakkey.pages.dev/#playground) · [Installation](https://cloakkey.pages.dev/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.kentnguyen02%2Fcloaksecret/versions/latest)

```powershell
npm install -g cloaksecret@latest
```

A working reference can still authorize requests. I document those limits in the [threat model](https://github.com/kentnguyen02/cloaksecret/blob/main/SECURITY.md) and test changes on [Windows](https://github.com/kentnguyen02/cloaksecret/actions/workflows/test.yml).

**Other things I've built**

| Project | What it does |
|---|---|
| [agent-fax](https://github.com/kentnguyen02/agent-fax) | Signed, verified handoff packages between AI coding apps — CLI, MCP server, local mailbox |
| [skillens](https://github.com/kentnguyen02/skillens) | Watches whether an agent actually performs the steps of a loaded skill, flags skipped work in its next turn. Merged into the Hermes plugin catalog |
| [ai-operations-copilot](https://github.com/kentnguyen02/ai-operations-copilot) | Internal ops platform — Supabase RLS, HMAC-signed webhooks, 5 department AI tools, 74 unit + 6 E2E tests |
| PromptLedger | AI behaviour control plane — multi-surface, 115 tests, A/B eval harness *(private)* |

## How I work

I write the failure modes down before the features. Threat models, test plans, and CI gates that actually run — Cloak's suite covers four groups per job across Node 22 and 24, plus separate syntax, CSS, docs, dependency, and package-content checks.

I also build with agents rather than around them: parallel harnesses, human-in-the-loop where decisions carry weight, and portable skills so a lesson learned once doesn't have to be learned twice.

## Upstream

| Repo | Contribution |
|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/pull/151541) | skillens 0.1.0 into the plugin catalog — merged |
| [rlaope/oh-my-hermes](https://github.com/rlaope/oh-my-hermes/pull/2262) | Vietnamese trigger language pack + routing validation — merged |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Windows compatibility fix for audit validators |

## Stack

Node.js · TypeScript · Python · PowerShell · Next.js · Supabase · Postgres · MCP · AES-256-GCM / DPAPI · GitHub Actions

## Reach me

- 🐙 GitHub — you're here
- 🐦 X — [@cloakent](https://x.com/cloakent)
- 💼 [LinkedIn](https://www.linkedin.com/in/phuc-nguyen-ai/)
- 📧 [nguyen.phuc.nguyen.dev@gmail.com](mailto:nguyen.phuc.nguyen.dev@gmail.com)

<sub>Bachelor of Information Technology, UEF HCMC · Vietnamese (native), English (professional)</sub>
