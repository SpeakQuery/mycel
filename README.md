<h1 align="center"><img src="media/mycel-masthead.svg" width="900" alt="Mycel — Powered by Speak Query"></h1>

<p align="center">Connect your AI assistant to the tools you already use through one MCP gateway.<br>Ask it to find a pricing error in a spreadsheet. Mycel can keep the file on your computer and return just the rows your assistant needs.</p>

<p align="center"><strong><a href="#install-mycel-in-your-app">Install in your app</a></strong> · <a href="https://mycel.speakquery.ai/#why">Open the 3D demo</a> · <a href="README.tr.md">Türkçe</a></p>

<table>
<tr><th width="54%" align="left">Watch the launch film · 1:30</th><th width="46%" align="left">Explore the gateway in 3D</th></tr>
<tr>
<td valign="top"><a href="https://mycel.speakquery.ai/#film"><img src="media/mycel-launch-preview.gif" alt="Animated preview of the Mycel launch film. Open the film with sound."></a><br><a href="https://mycel.speakquery.ai/#film"><b>▶ Play the film</b></a> · <a href="https://mycel.speakquery.ai/assets/mycel-launch.mp4">MP4</a></td>
<td valign="top"><a href="https://mycel.speakquery.ai/#why"><img src="media/demo-3d.gif" alt="Animated 3D model of tool descriptions filling an assistant’s context window."></a><br><a href="https://mycel.speakquery.ai/#why"><b>Rotate the model ↗</b></a> and change the number of servers.</td>
</tr>
</table>

<sub>The film’s 500 MB video example is a dramatization. Mycel’s video digest provides metadata and keyframe references. The final frame shows an older setup command. Use the installation steps below.</sub>

## Install Mycel in your app

| Your app | Where to start |
| --- | --- |
| **Codex · Cursor · Claude Code** | Open a local project. Paste the [setup message](#setup-message) into Codex chat, Cursor Agent or the Claude Code prompt. This uses [Node.js LTS](https://nodejs.org/en/download). |
| **Claude Desktop** | [Download the extension](https://github.com/SpeakQuery/mycel/releases/latest/download/mycel.mcpb), open it and select **Install**. In a new chat, type **Set up Mycel** and review its proposed changes. |
| **ChatGPT desktop** | With local MCP settings enabled, open **Settings → MCP servers → Add server**. Choose **STDIO**, name it `mycel`, use `npx` as the command and enter three arguments in order: `-y`, `@speakquery/mycel`, `serve`. Save and restart. Local Codex shares this setting. [Windows and startup help](docs/getting-started.md#desktop-startup) |
| **ChatGPT in a browser** | Ask your admin for your Mycel HTTPS address ending in `/mcp`. Go to **Plugins → + → Add custom MCP server**, enter the address and authentication settings, then create and install the plugin. [Connection guide](https://developers.openai.com/api/docs/guides/custom-mcp-server) |

<a name="setup-message"></a>

**Paste into Codex, Cursor or Claude Code**

```text
Add a local MCP server named mycel to this app. Configure it to launch with npx -y @speakquery/mycel serve.
Show me which of my existing tools I can connect through Mycel and let me choose one.
```

Open a new chat and ask **“Show me one tool from a service connected through Mycel. What does it do?”** If you only see Mycel’s own tools, [connect your first service or try the sample project](docs/getting-started.md#connect-your-first-tool).

## What does your assistant actually see?

<table>
<tr><td width="60%" valign="middle"><a href="https://mycel.speakquery.ai/#explainer"><img src="media/mycel-explainer-poster.jpg" alt="Meet Mycel video. A diagram follows a request from an assistant to files, email and other services."></a></td>
<td valign="middle"><strong>Follow one request · 2:22</strong><br><br>See how Mycel finds a tool, keeps a large result on your computer and gives the assistant a short reference to use next.<br><br><a href="https://mycel.speakquery.ai/#explainer"><b>▶ Watch the explainer</b></a> · <a href="https://mycel.speakquery.ai/assets/mycel-explainer.mp4">MP4</a></td></tr>
</table>

<a name="-who-is-it-for"></a>

## What changed in the tests?

| Task | Direct connection | Through Mycel |
| --- | ---: | ---: |
| Find one bad row in a 20,000-row spreadsheet | 12 turns · 34.5 s | **4 turns · 6.6 s** |
| Design six app screens with Google Stitch | $0.087 | **$0.013** |

Each row is a single Claude Code comparison. Caching was disabled for the spreadsheet run. The Stitch figures are CLI cost estimates. [Test conditions and full results](GUIDE.md)

<p align="center"><img src="media/before-after.svg" width="860" alt="Four examples compare spreadsheet analysis, UI design, data checks and the space taken by tool descriptions."></p>

<table>
<tr><td width="50%" valign="top"><a href="https://mycel.speakquery.ai/#calculator"><img src="media/demo-calculator.gif" alt="Animated preview of the savings calculator and its sliders."></a></td>
<td valign="middle"><b>Try your own setup</b><br><br>Change the number of servers and tools to see how much conversation space their descriptions would take if your app loads them all at once. With a small toolset, the gateway can take more space.<br><br><a href="https://mycel.speakquery.ai/#calculator"><b>Open the calculator ↗</b></a></td></tr>
</table>

<details>
<summary><strong>More animations and charts</strong> · context, tool calls and approvals</summary>

<p><img src="media/anim-context.svg" width="860" alt="Tool descriptions accumulate as servers are added to an eagerly loaded context window."></p>
<p><img src="media/anim-roundtrips.svg" width="860" alt="A sample task runs 17 tool calls in a single model round trip through Mycel."></p>
<p><img src="media/anim-guard.svg" width="860" alt="An untrusted page requests a write. Mycel pauses the action for human approval."></p>
<p><img src="media/anim-counter.svg" width="860" alt="A counter cycles through four benchmark scenarios."></p>
<p><img src="media/chart-scaling.svg" width="860" alt="Tool description size as the number of servers increases."></p>
<p><img src="media/chart-conversation.svg" width="860" alt="Cumulative tool description size in a simulated 30-turn conversation."></p>
<p><img src="media/chart-fullscale.svg" width="860" alt="Tool descriptions in three catalogs, the largest containing 420 tools."></p>

</details>

<a name="configuration"></a>

[Project website](https://mycel.speakquery.ai/) · [Technical guide](GUIDE.md) · [Configuration](docs/configuration.md) · [Apache 2.0 license](LICENSE)
