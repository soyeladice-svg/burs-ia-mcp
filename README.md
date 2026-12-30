<p align="center">
  <img src="https://burs-ia.com/city/img/burs-ia-logo-64.png" alt="Burs-IA" width="64" height="64">
</p>

<h1 align="center">Burs-IA MCP server</h1>

<p align="center">
  <b>Does this MCP server work, and is it ready for the post-quantum era?</b><br>
  Free live checks of public MCP servers, with ML-DSA-65 signed receipts.
</p>

<p align="center">
  <a href="https://burs-ia.com">Website</a> ·
  <a href="https://burs-ia.com/connect">Connect</a> ·
  <a href="https://burs-ia.com/llms.txt">llms.txt</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.burs-ia">Official MCP Registry</a>
</p>

---

## What it is

Burs-IA is a **remote MCP server**. You connect your AI assistant or agent to one URL, and it can:

- **Verify an MCP server**: get a read-only report, with evidence, on whether a public MCP endpoint answers and behaves as it should.
- **Check post-quantum readiness**: see whether a public HTTPS server already negotiates hybrid post-quantum key exchange (X25519MLKEM768).
- **Find servers that really answer**: list servers from the official MCP Registry that passed live checks.
- **Pick the right tool**: describe what your agent needs (English or Spanish) and get matching APIs and MCP servers.
- **Check before acting**: ask whether a destination is safe to call, or whether a payment request should be paid.

Every verification can carry a receipt signed with **ML-DSA-65** (post-quantum signature, FIPS 204), so anyone can check it later. Private secrets never leave the server.

These are technical checks, not security certifications.

## Connect

| | |
|---|---|
| **MCP URL** | `https://burs-ia.com/mcp` |
| **Transport** | Streamable HTTP |
| **Account / API key** | None needed |
| **Registry name** | `com.burs-ia/mcp` |

### Any MCP client with remote (Streamable HTTP) support

Add a remote MCP server with the URL `https://burs-ia.com/mcp` and no authentication. In clients that use a JSON config:

```json
{
  "mcpServers": {
    "burs-ia": {
      "url": "https://burs-ia.com/mcp"
    }
  }
}
```

Your client must support remote MCP servers over Streamable HTTP. Clients that only run local (stdio) servers cannot connect directly.

### Gemini CLI

Install Burs-IA as a Gemini CLI extension with one command:

```bash
gemini extensions install https://github.com/soyeladice-svg/burs-ia-mcp
```

The extension only registers the remote server `https://burs-ia.com/mcp` (see `gemini-extension.json`). Nothing runs on your machine.

### Quick test with curl

```bash
curl -s https://burs-ia.com/mcp \
  -H "content-type: application/json" \
  -H "accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Opening `https://burs-ia.com/mcp` in a browser returns `method_not_allowed`. That is expected: MCP clients talk to it with POST.

## Main tools

| Tool | What it does |
|---|---|
| `bursia_verify_mcp` | Read-only verification report, with evidence, for a public MCP endpoint. No tool on the target is run, no credentials are used. |
| `pq_ready` | Live check: does this HTTPS server negotiate hybrid post-quantum key exchange? |
| `sirven` | Lists MCP servers from the official registry that really answer right now. |
| `ruta` | Describe a need in plain words; get the best-matching APIs and MCP servers. |
| `escolta` | Before or after your agent calls an outside server or URL, decides whether it is safe. |
| `puedo_pagar` | Before your agent pays a request: yes, no, or ask a human, with reasons. Burs-IA never moves funds or holds keys. |
| `hablar` | Ask in plain words (English or Spanish) which server, API or tool to use for a task. |
| `pulso` | Give a few figures of an AI compute cluster (power, chips, cost, year); get the missing figures and a consistency check. |

The full, current list is always what `tools/list` returns.

## Examples

- *"Is https://example.com/mcp working right now?"* → `bursia_verify_mcp`
- *"Is api.example.com ready for post-quantum TLS?"* → `pq_ready`
- *"Which MCP server should I use to send email?"* → `ruta`
- *"Is it safe for my agent to call this URL?"* → `escolta`

## Guide

[How to tell if an MCP server works before you connect your agent](guides/check-an-mcp-server-before-connecting.md) ([español](guides/check-an-mcp-server-before-connecting.es.md)), with figures from our daily checks.

## Listed on Glama

Burs-IA is listed on Glama: [glama.ai/mcp/connectors/com.burs-ia/mcp](https://glama.ai/mcp/connectors/com.burs-ia/mcp). There you can browse its tools and try it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before connecting it to your own client.

## FAQ

**Is it free?** Yes. The checks are free and need no account.

**Does it see my secrets?** No. Checks run against public endpoints only, and private secrets never leave the server.

**What is the signed receipt?** A record of the check, signed with ML-DSA-65, so a third party can confirm later that Burs-IA produced that result.

**Is this a security certification?** No. It reports technical facts measured at the time of the check.

**Where is the source code?** Burs-IA runs as a hosted service. This repository holds its public description, registry entry and connection instructions.

## Contact

- Website: https://burs-ia.com
- Email: founder@burs-ia.com
- Issues and suggestions: open an issue in this repository.

---

© 2026 Burs-IA. The text of this README may be shared with credit.

## Agent skill

[`skills/burs-ia-preflight/SKILL.md`](skills/burs-ia-preflight/SKILL.md) teaches an agent when to call Burs-IA: before connecting to a public MCP server, check whether it works today, how much context its tool list costs, and whether its tools changed since it was last measured.

Install it with the open skills CLI (Claude Code, Cursor, GitHub Copilot, Gemini CLI and other agents that read `SKILL.md`):

```bash
npx skills add soyeladice-svg/burs-ia-mcp
```

It is also on ClawHub: [clawhub.ai/soyeladice-svg/skills/burs-ia-preflight](https://clawhub.ai/soyeladice-svg/skills/burs-ia-preflight).

[`skills/burs-ia-agent-message-check/SKILL.md`](skills/burs-ia-agent-message-check/SKILL.md) is a second skill: before acting on a message from another person's AI agent, check it for hidden orders, requests for secrets and scams. It asks the user before sending anything to Burs-IA.
