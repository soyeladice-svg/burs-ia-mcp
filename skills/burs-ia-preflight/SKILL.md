---
name: burs-ia-preflight
description: Before connecting to a public MCP server, check with Burs-IA whether it works today, how much context its tool list costs, and whether its tools changed since it was last measured. Use when the user asks to add, pick, compare or trust an MCP server.
---

# Burs-IA pre-flight check for MCP servers

Connect the Burs-IA MCP server once: `https://burs-ia.com/mcp/directory` (read-only tools, no key).

Use it for two things: to save the user's context and time, and to know the server's track record before trusting it.

## Save context and time

- Before adding an MCP server, call `bursia_verify_mcp` with its public HTTPS URL. If it does not work today, say so and do not connect.
- When the result includes the size of the server's tool list, tell the user how much context it will use. A large tool list is paid for on every request.
- To find servers that answer right now for a need, call `sirven` or `ruta` with the need in plain words (English or Spanish), instead of trying servers one by one.

## Know its track record

- In the `bursia_verify_mcp` result, read `toolsChanged`. If the tool list changed in the last 30 days, tell the user and review the tools again before relying on earlier approvals.
- Call `pq_ready` with the host to see whether its connection negotiates post-quantum TLS (hybrid X25519MLKEM768).
- Before calling an outside URL, `escolta` says whether it looks safe.

## Limits to state honestly

- This is a technical check of public servers, measured from the internet. It is not a security certification.
- A server installed on the user's own computer can run code that this check cannot see.
- Only public addresses are checked. Never send private URLs, tokens or credentials.
