# Loom Analysis

Decision graph and project analysis for [Loomkin](https://github.com/notactuallytreyanastasio/loomkin) - an Elixir/Phoenix multi-agent AI coding platform.

## Live Site

View the interactive decision graph at: https://notactuallytreyanastasio.github.io/loom-analysis/

## What's Here

- **Decision Graph Viewer** (`index.html`) - Interactive visualization of the project's decision history
- **graph-data.json** - The decision graph data (31 nodes, 36 edges)
- **git-history.json** - Git commit history linked to decision nodes
- **architecture.md** - System architecture overview
- **agent-teams.md** - How OTP-native agent teams work
- **why-elixir.md** - Why Elixir/OTP was chosen
- **configuration.md** - Configuration reference
- **epic-5.19-decision-graph-nervous-system.md** - The "nervous system" design epic
- **epic-7-channel-adapters.md** - Telegram/Discord channel adapters epic
- **plan-5.19-implementation.md** - Implementation plan for decision graph integration
- **building-binaries.md** - Build instructions

## Running Locally

```bash
git clone https://github.com/notactuallytreyanastasio/loom-analysis.git
cd loom-analysis
# Open index.html in a browser, or serve it:
python3 -m http.server 8000
# Then visit http://localhost:8000
```
