# How to tell if an MCP server works before you connect your agent

*December 30, 2026 · [Versión en español](check-an-mcp-server-before-connecting.es.md)*

An MCP server being listed in a directory doesn't mean it works today. These are the latest results for 65,931 public servers as of December 30, 2026, 15:22 UTC. Nearly all were checked in the previous 24 hours.

| Result | Servers | Share |
|---|---|---|
| Work without an account | 35,985 | 54.6% |
| Ask you to sign in | 20,654 | 31.3% |
| Don't answer as an MCP server | 5,686 | 8.6% |
| Only partly work | 2,896 | 4.4% |
| Need a credential and don't say how to get one | 710 | 1.1% |

Before you connect your agent, run these five checks.

## 1. Does it answer as MCP?

A page that loads is not enough. The server should complete the handshake and return its tool list. You can test this with MCP Inspector:

```bash
npx @modelcontextprotocol/inspector
```

## 2. Does it need an account?

That is not a failure. But your agent should know before it starts, not halfway through a task.

## 3. Did it also work last week?

Of 20,046 hosts that worked on December 10, 616 were failing on December 29. One good test is not enough.

## 4. Did its tool list change?

Over 7 days, the fingerprint of the tool list changed at least once on 8,955 of 38,542 servers (23%). Many changes are only wording, and some servers return a different list each time. Keep a copy of what you approved and compare it.

## 5. What do the descriptions say?

Your agent reads them as if they were instructions. Read them yourself first, and use a security scanner.

## What no check can promise

A server that works is not necessarily safe. Don't hand over keys in the first test, and start with read-only actions.

## How we measure

Each check uses only the handshake and the tool list. We never run anyone's tools and never use credentials. One check a day will miss short outages.

Two limits of these figures. About 370 of the 5,686 servers counted as "don't answer" told us to slow down (HTTP 429): they are alive. And our daily check still starts with the older `initialize` handshake, which the 2026-07-28 version of MCP removed, so some servers that only speak the new version may be counted as failing.

*Note added on December 30, 2026.*

These checks are run by Burs-IA, an independent project. You can test a server for free, with no account, at [burs-ia.com/check](https://burs-ia.com/check). It is a technical check, not a security certification.

Written with AI assistance. The numbers are our own measurements. If something is wrong, open an issue and we will correct it.
