---
title: View a log message inside your AI client
date: 2026-12-16T08:00:00Z
categories: [New]
permalink: /view-a-log-message-inside-your-ai-client/
---

The elmah.io MCP server has a new tool, `messages_view`, that shows a single log message right in the conversation. The view is modeled on the message details on the elmah.io dashboard: title, time, severity, URL, status code, host, type, application, source, category, user, client IP, version and stack trace. There's an "Open in elmah.io" link at the bottom.

Like the formatted stack traces we added last month, it's built on MCP Apps. Ask your AI client for the latest error or a specific message and the view shows up. The client gets the same data as text too, so it can keep explaining the error after you've looked at it.

The tool needs the `messages_read` permission. Breadcrumbs, source code, SQL and form data aren't in the view, but the client can fetch them with `messages_get`.

![Screenshot from Claude Desktop](/images/view-a-log-message-inside-your-ai-client/claude-desktop.png)
