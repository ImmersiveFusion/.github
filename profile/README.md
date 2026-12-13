![Top](/profile/.img/top.png)

## Enter the World of Your Application®

**Immersive Fusion** builds **spatial observability**. Our product is **DeepCube**: your live system rendered as a place you can walk into, so a fault is somewhere you go, not something you reassemble in your head at 3 a.m. Continuity, proximity, and memory instead of forty-seven tabs, so you find it faster. Human on the loop.

### The three tests

Spatial observability is not a dashboard with a 3D skin. Here is how you tell the difference. Each test names a place the fog used to cost you time.

- **Continuity.** The payments service today is the one you saw last Tuesday, wherever the layout draws it. Returning is a comparison, so you notice what changed instead of rebuilding it from scratch.
- **Proximity.** Stand at a node and the blast radius is already in frame: who calls in, what it depends on, where a fault spreads. No query to write, no filter to babysit.
- **Memory.** Your position and what you have ruled out persist across the incident, and the AI partner beside you reads that same context. The thread is never lost.

Remove those three costs and the path from "something is wrong" to "it is fixed" gets shorter. That is the point.

### Absence is the part flat tools cannot draw

A dashboard can only show what is reporting. It cannot draw the service that should be there and isn't. Spatial observability renders that gap as a phantom, lit among the live callers still reaching for it, so absence points at its own cause.

### The partner in the room

Tessa is not a chatbot in a sidebar. She shares your view, because your position scopes it, and she proposes the only way a partner in a place can: by pointing. She can mark anywhere and move nothing. Human on the loop is the load-bearing part, because the one who answers for what happens next is the one who should decide it. It is not the metaverse: no NFTs, no virtual land, it runs on the screen already in front of you.

### Watch one running, right now

We keep demo grids on around the clock and stream one of them live, so you can watch a real hunt before you install anything. Nobody starts it for us.

- **[Watch on Twitch](https://www.twitch.tv/deepcubelive)**: costs nothing, asks nothing.
- **[Enter a grid](https://immersivefusion.com/enter-the-world-of-your-application)**: a free account gets you in and lets you pick any demo grid, no subscription.
- **[DeepCube on Steam](https://store.steampowered.com/app/3624760/Immersive_APM)**: the desktop client, same account. [Documentation →](https://docs.deepcube.ai)

Some grids are synthetic scenarios we point chaos at on cue; others are real systems of our own. We label which is which, because a place has to tell the truth about itself.

### Open by default

OpenTelemetry-native, with no proprietary agents to install. Use any OTel-compatible collector, export your data whenever you want, and keep it in the format it arrived in. No query language to learn, nothing locked in.

### Open source

Each project below works on its own, without a DeepCube account unless the table says otherwise.

| Project | What it is | Use it when | License |
|---------|------------|-------------|---------|
| [Snowglobe](https://github.com/ImmersiveFusion/snowglobe) | An OpenTelemetry generator: logs, traces and metrics from a realistic system of up to 28 services, with chaos you can switch on | You need believable telemetry to test a collector, a pipeline or a dashboard, and have no system to point at | Apache 2.0 |
| [Shoebox](https://github.com/ImmersiveFusion/shoebox) | A small system you can break: describe services in a Mermaid diagram, break a call, send one request, and get real OpenTelemetry back | You want to see what one specific failure looks like in telemetry, on a system small enough to reason about | Apache 2.0 |
| [Parallax](https://github.com/ImmersiveFusion/parallax) | Walks a graph of your services and makes repeat-safe HTTP GET and HEAD and gRPC health calls with W3C trace context, exporting its own spans over OTLP | You want traffic through your own running services, safely, to check that tracing connects end to end | Apache 2.0 |
| [scenario-proto](https://github.com/ImmersiveFusion/scenario-proto) | A portable format for describing a software system and how it breaks, with a C# reader | You want to write a scenario once and run it in any tool that reads the format | Apache 2.0 |
| [scenario-proto-go](https://github.com/ImmersiveFusion/scenario-proto-go) | The Go reader for the scenario format. It reads baseline scenarios and refuses any that describe faults | You are reading or checking baseline scenarios from Go | Apache 2.0 |
| [deepcube-mcp-server](https://github.com/ImmersiveFusion/deepcube-mcp-server) | A Model Context Protocol server for querying your DeepCube telemetry from an AI assistant | You use DeepCube and want to ask about your live telemetry from an MCP client such as VS Code, Claude Code or Cursor (needs a DeepCube account; an update for DeepCube's current API is in progress, see its README) | MIT |

### What we stand on

Not everything we run is a product. Through our free academies, for adults and for children, we try to meet people where the AI moment is actually landing: the worry, the fear of losing work to it, the plain trying to make sense of what is real. A human answers, in their own words, and we never pitch anyone who came for help. That is part of our spine, not our funnel.

## Get Involved

- **Join our Discord** 💬: [Immersive Fusion Discord](https://discord.gg/zevywnQp6K)
- **Follow along** 🌐: [YouTube](https://www.youtube.com/@immersivefusion) · [Twitch](https://www.twitch.tv/deepcubelive) · [X (Twitter)](https://x.com/immersivefusion) · [LinkedIn](https://linkedin.com/company/immersivefusion)
- **Docs & Resources** 📚: [docs.deepcube.ai](https://docs.deepcube.ai)
- **Start Free** 🚀: [deepcube.ai/start](https://deepcube.ai/start)

---

*Built by the Immersive Fusion team.*