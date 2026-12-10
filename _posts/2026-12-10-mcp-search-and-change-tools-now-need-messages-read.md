---
title: MCP search and change tools now need messages_read
date: 2026-12-10T07:30:00Z
categories: [Improvement]
permalink: /mcp-search-and-change-tools-now-need-messages-read/
---

Three MCP server tools now check for more API key permissions than before.

`messages_bot_by_query` and `messages_unbot_by_query` need `messages_read` in addition to `messages_write`. Both tools return the messages a query matched, so they count as reading data. A key with only `messages_write`, like the JavaScript key you put in a web page, now gets a permission error from them. `deployments_list` needs `messages_read` too when you ask for message metrics with `includeLogMessageMetrics`. Without the metrics, `deployments_read` is still enough.

`users_get_current` needs `organization_read` when you call it with an API key. It returns the organization's id and name.

Calling the MCP server with an API key from a script or pipeline? Add the permissions above to that key. Signing in through OAuth works as before, since your own access applies.

The [tool table](https://docs.elmah.io/setup-mcp-server/#available-tools) now lists the API key permission each tool needs, and [Call MCP Server Using an API Key](https://docs.elmah.io/call-mcp-server-using-api-key/) explains how keys are used with the MCP server.
