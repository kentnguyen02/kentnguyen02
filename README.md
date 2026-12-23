<div align="center">

# Nguyen Phuc Nguyen (Kent)

### I build security and reliability tooling for AI agents.

**Cloak — keep API keys out of AI app config files on Windows. GPL-3.0, shipping now.**

🇻🇳 Vietnam · open to remote & hybrid

</div>

## What I'm working on

**[Cloak](https://github.com/kentnguyen02/cloaksecret)** — an agent that can read your app's configuration can also read any API key stored there. Cloak replaces the key with a `CLOAK_REF_*` reference, points the app at a local proxy, and keeps the real key in an encrypted vault (AES-256-GCM, master key sealed by Windows DPAPI). Ships with a local dashboard, clipboard shield, and an MCP server.

`npm install -g cloaksecret@beta` · [Windows tests](https://github.com/kentnguyen02/cloaksecret/actions/workflows/test.yml) · [threat model](https://github.com/kentnguyen02/cloaksecret/blob/main/SECURITY.md)

What makes it worth reading: the security model is written down honestly, including what Cloak *cannot* do. It does not protect a compromised PC and it cannot revoke a provider key. Every claim in the README is something you can verify in the repo.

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
- 🐦 X — [@PNCochinchinese](https://x.com/PNCochinchinese)
- 💼 [LinkedIn](https://www.linkedin.com/in/phuc-nguyen-ai/)
- 📧 [nguyen.phuc.nguyen.dev@gmail.com](mailto:nguyen.phuc.nguyen.dev@gmail.com)

<sub>Bachelor of Information Technology, UEF HCMC · BSc Cybersecurity, EIU · Vietnamese (native), English (professional)</sub>
