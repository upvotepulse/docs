# n8n Reddit Monitoring Using Community Node, MCP & Signed Webhooks

Originally published at <https://upvotepulse.com/guides/n8n-reddit-monitoring-mcp-webhook/> (verified `2026-12-28`).

## Summary

Automation builders moving Reddit workflows into n8n can combine four patterns inside a single workspace: scheduled subreddit polling with `n8n-nodes-upvotepulse`, periodic keyword research digests, low-latency signed webhook triggers backed by Signal or Desk monitor rules, and on-demand thread or comment reads from n8n AI Agent nodes using hosted Streamable HTTP MCP (`https://upvotepulse.com/mcp`).

The MIT-licensed community node ships with `usableAsTool: true` and two ready-to-import workflow JSON templates. For n8n's MCP Client Tool node, configure `endpointUrl: "https://upvotepulse.com/mcp"`, `serverTransport: "httpStreamable"`, and `authentication: "bearerAuth"` linked to a Bearer Auth credential holding `UPVOTEPULSE_API_KEY`.

## Key Resources

- Community Node & Templates: <https://github.com/upvotepulse/n8n-nodes-upvotepulse>
- Official MCP Registry: `io.github.upvotepulse/upvotepulse-mcp`
- Hosted MCP Setup Guide: <https://upvotepulse.com/mcp/>

## Read the Full Guide

[n8n Reddit Monitoring Guide on UpvotePulse ->](https://upvotepulse.com/guides/n8n-reddit-monitoring-mcp-webhook/)
