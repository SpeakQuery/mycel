# Mycel

[**Türkçe kurulum rehberi**](README.tr.md)

Mycel connects your AI assistant to the tools you use through one connection called MCP. For example, when a tool returns a large spreadsheet, your assistant can use Mycel to read just the rows it needs.

## Install Mycel in your app

**Codex, Cursor or Claude Code** · Open a local project. Paste this into the **Codex chat**, **Cursor Agent** or **Claude Code prompt**. If you need Node.js, install [Node.js LTS](https://nodejs.org/en/download) first.

```text
Add a local MCP server named mycel to this app. Configure it to launch with npx -y @speakquery/mycel serve.
Show me which of my existing tools I can connect through Mycel and let me choose one.
```

**Claude Desktop** · [Download Mycel for Claude Desktop](https://github.com/SpeakQuery/mycel/releases/latest/download/mycel.mcpb). Open the file, click **Install**, then type **Set up Mycel** in a new Claude chat. Review the list of tools it finds and confirm the changes you want.

**ChatGPT desktop with local MCP settings** · Open **Settings → MCP servers → Add server**. Choose **STDIO**. Name it `mycel`, enter `npx` as the command, and enter `-y`, `@speakquery/mycel` and `serve` as three separate arguments, in that order. This uses [Node.js LTS](https://nodejs.org/en/download). Save and restart. Local Codex users on the same computer already share this setting. [Windows settings and startup help](docs/getting-started.md#desktop-startup)

**ChatGPT in a browser** · Ask your workspace admin for your Mycel server’s HTTPS address ending in `/mcp`. Under **Plugins → + → Add custom MCP server**, name it `Mycel`, enter the address under **Server URL**, follow your admin’s sign-in instructions, then create and install the plugin. This requires a hosted connection configured for your workspace. [OpenAI connection guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)

## Check that it works

Start a new chat in your app and ask **“Show me one tool from a service connected through Mycel. What does it do?”** If you only see Mycel’s own tools, connect your first service. [Connect your first tool or try the sample project](docs/getting-started.md#connect-your-first-tool).

[![Animated example of an assistant reaching several tools through Mycel](media/demo-3d.gif)](https://mycel.speakquery.ai/#why)

<a name="-who-is-it-for"></a><a name="configuration"></a>

[Project website](https://mycel.speakquery.ai/) · [Technical guide and benchmarks](GUIDE.md) · [Configuration](docs/configuration.md) · [Apache 2.0 license](LICENSE)

Mycel — Powered by Speak Query
