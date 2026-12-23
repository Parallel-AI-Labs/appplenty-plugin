# AppPlenty for Claude, Grok and Gemini

Connects Claude (Claude.ai, Claude Desktop, Claude Code, Cowork), Grok Build and Gemini CLI to
[AppPlenty](https://appplenty.com) through its remote MCP server.

Build and publish full-stack web apps by chat: pages, data tables, sign-in and a private backend, with screenshots and error checks as it builds.

## What the tools can do

The tools read and change your AppPlenty account. They can create apps, write and edit their
files, create data tables, read, change and export the rows people saved in an app (including
columns you marked sensitive), run an app and return a screenshot, read its backend's logs, undo
changes, restore an earlier version and publish an app to the web. They can also connect a custom
domain and change the DNS records of a domain you bought in AppPlenty, update your company settings,
leave a company and transfer its ownership. Publishing makes an app public on the internet; the
assistant asks you before it publishes.

The tools see the names of the keys you save for an app's backend, never their values.
Connecting a custom domain uses one of the account's connection slots, which you buy in the
AppPlenty app, not through these tools.

## Install

**Claude Code**

```
/plugin marketplace add Parallel-AI-Labs/appplenty-plugin
/plugin install appplenty@appplenty-plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/Parallel-AI-Labs/appplenty-plugin
```

**Claude.ai / Desktop / Grok (grok.com):** add a custom connector with this URL:

```
https://app.appplenty.com/api/v0/mcp
```

You sign in with your AppPlenty account the first time a tool is used.

## Network endpoints and credentials

- MCP server: `https://app.appplenty.com/api/v0/mcp` (streamable HTTP).
- Sign-in: OAuth 2.0 with PKCE against `https://app.appplenty.com`. The plugin stores no credentials and asks for no API keys.

## Support

- Website: https://appplenty.com
- Email: hello@appplenty.com
- Privacy: https://appplenty.com/privacy
- Terms: https://appplenty.com/terms

## License

MIT
