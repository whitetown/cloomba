---
title: "Cloomba MCP server"
meta_description: "Cloomba's remote MCP server at mcp.cloomba.com: Streamable HTTP, OAuth with PKCE, and tools for events, agendas, guests, check-in, communities and public event search."
section: "Your account"
section_position: 80
position: 38
status: published
generated: from whitetown/cloomba-content — do not edit here, open an issue instead
---

Cloomba runs a remote MCP (Model Context Protocol) server at `https://mcp.cloomba.com`. MCP clients that support remote servers and OAuth connect to it: Claude, ChatGPT, Gemini, Claude Code, Cursor and others. The person signs in with their Cloomba account, and the client's model gets tools that act as that person. For the step-by-step version, see [Use Cloomba from an AI assistant](/help/ai-assistants).

Cloomba is listed in [Claude's directory](https://claude.ai/directory/cloomba) and, as `com.cloomba/mcp`, in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.cloomba/mcp).

---

### Transport

```
https://mcp.cloomba.com
```

- Streamable HTTP. Every request is a `POST` carrying one JSON-RPC message, and it gets one JSON response.
- Stateless: each request stands alone. A `GET` for a server-to-client stream answers `405 Method Not Allowed`.
- At `initialize`, the server sends its name, website and icon, and instructions that say what its tools act on.

---

### Sign-in

The server follows the MCP authorization specification: OAuth 2.1, the authorization code flow with PKCE (`S256`).

- A request without a valid token gets `401` with a `WWW-Authenticate` header that names the `resource_metadata` and the `scope`.
- Discovery documents:
  - `https://mcp.cloomba.com/.well-known/oauth-protected-resource` (RFC 9728)
  - `https://mcp.cloomba.com/.well-known/oauth-authorization-server` (RFC 8414)
- A client identifies itself with a Client ID Metadata Document, whose https URL is its `client_id`, or registers through Dynamic Client Registration at `https://mcp.cloomba.com/oauth/register` (RFC 7591).
- Scopes: `cloomba`, plus `offline_access`. Every grant comes with a refresh token, and each refresh issues a new one.
- The person signs in on cloomba.com and clicks **Allow** on a page that shows the client's name and the host it returns to.
- Tokens are revoked at `https://mcp.cloomba.com/oauth/revoke`. The person can also disconnect a client in **Connected assistants** in their profile settings.

Each connection belongs to one person. For a server-to-server integration, use the [Cloomba API](/developers) with an API key.

---

### Connecting a client by hand

Claude Code ([its MCP guide](https://code.claude.com/docs/en/mcp)):

```
claude mcp add --transport http cloomba https://mcp.cloomba.com
claude mcp login cloomba
```

Cursor, in `mcp.json`:

```json
{ "mcpServers": { "cloomba": { "url": "https://mcp.cloomba.com" } } }
```

Any other client: add `https://mcp.cloomba.com` as a remote server with OAuth. It finds the sign-in through the discovery documents.

---

### Tools

The tools come in these groups. The client reads the full list, with each tool's input schema, from `tools/list`.

| Group | Reads | Changes |
| --- | --- | --- |
| Events | a calendar's events, one event, its ticket types, photos and videos, files and updates, the cover library | create, update, set the cover |
| Agenda and credits | sessions, speakers and sponsors | add and update sessions and credits |
| Registration questions | an event's questions | add, update, reorder |
| Guests | the guest list, one guest by their ticket | check in, undo a check-in, approve or reject a join request |
| Communities and people | communities, a community's page and events, its people | — |
| The person | their profile, their events, their communities | — |
| Public events | search by city, dates, category and language | — |
| Cloomba's pages | help and info pages | — |

Every tool has a `title` and explicit `readOnlyHint`, `destructiveHint` and `openWorldHint` annotations.

---

### What a tool acts on

- A tool acts as the signed-in person and reaches what they reach on Cloomba: a read reaches any event they may see, and a change reaches what their role lets them change.
- A tool that takes `community` acts on that community, named by its slug. With none, it acts on the person's personal calendar.
- Guests' and members' contact details and answers come back only when a call sets `contact: true`.
- Answers name events and communities by slug and people by username: an event's page is `https://cloomba.com/e/<slug>`, a community's `https://cloomba.com/c/<slug>`, a person's `https://cloomba.com/u/<username>`.

---

### Errors

A refusal comes back as a tool result with `isError: true`. Its text is JSON with the `code` and `message` the Cloomba API uses, such as `event_not_found`. Branch on the `code`: codes are never renamed or reused.

---

### See also

- [Use Cloomba from an AI assistant](/help/ai-assistants)
- [Cloomba API](/developers): API keys, REST endpoints and webhooks
- [Privacy Policy](/legal/privacy)
