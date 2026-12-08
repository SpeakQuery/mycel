# Getting started

[Choose your app](../README.md#install-mycel-in-your-app) · [Türkçe kurulum](../README.tr.md)

## Connect your first tool

Mycel connects two things: your assistant and a service that provides tools, such as GitHub. Adding Mycel in your app completes the first connection. To make a tool available through Mycel, choose the step that fits your setup.

- **I already have tools in Cursor, Claude Code or Claude Desktop.** Open a terminal on the computer that runs the app and enter `npx -y @speakquery/mycel setup`. The wizard looks across supported apps and shows which settings it would change. Review that plan before typing `y`. It backs up the settings it changes. If you installed the Claude Desktop extension, type **Set up Mycel** in Claude to open its setup flow.
- **My existing tools are in Codex.** Paste this into a local Codex chat: **“Show me the names of my configured MCP servers. Let me pick one, then add it to my Mycel configuration and test a read through it. Keep credentials out of the chat.”** Mycel’s wizard does not import Codex settings. Codex can use the server you select to configure [the services in your Mycel file](configuration.md#servers).
- **I use ChatGPT in a browser.** Ask the person who runs your Mycel server to connect the service you want to use. The plugin points to that server’s `/mcp` endpoint. [Connect a custom MCP server to ChatGPT](https://developers.openai.com/api/docs/guides/custom-mcp-server)
- **I have no tools yet.** Try the sample below. It uses fictional GitHub issues on your computer and needs no GitHub account or API key.

### Try Mycel with a sample issue

In a local coding assistant, paste this as a single message:

```text
In a new temporary folder, clone https://github.com/SpeakQuery/mycel and run npm ci.
From examples/quickstart run node ../../dist/cli.js call github.get_issue '{"number":100}'.
Show me the issue title returned by Mycel.
```

The answer should be **Login page flickers on Safari 18**. This checks the sample tool through the gateway on your computer. To check your own app connection, open a new chat, ask the assistant to use Mycel for a read-only tool from your chosen service, and check the result against that service.

## If you prefer using the terminal

Install [Node.js LTS](https://nodejs.org/en/download) first. For Codex CLI on macOS or Linux, run:

```sh
codex mcp add mycel -- npx -y @speakquery/mycel serve
```

For Claude Code on macOS or Linux, run:

```sh
claude mcp add --scope user mycel -- npx -y @speakquery/mycel serve
```

On native Windows, use `cmd /c npx` in place of `npx` in those registration commands. Start a new session and open `/mcp` to check the connection. For the desktop settings, see [OpenAI’s local MCP guide](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

## Desktop startup

On native Windows, set the STDIO command to `cmd` and enter these arguments separately in order: `/c`, `npx`, `-y`, `@speakquery/mycel`, `serve`.

If a Mac or Linux desktop app reports it cannot find `npx` or `node`, run `command -v npx` and `command -v node` in your terminal. Use the full path to `npx` in the app’s Command field and include the directory containing `node` in the server’s `PATH`. Save and restart.

## Undo a wizard setup

Run `npx -y @speakquery/mycel undo` to restore the app settings saved by the wizard. If you added a server manually, remove the `mycel` entry in the same app where you added it.
