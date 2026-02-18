# Roo Code as a Firm Research Assistant

A demo repository showcasing how to use [Roo Code](https://github.com/RooVetGit/Roo-Code) as an AI-powered research assistant for firms.

## What is Roo Code?

Roo Code is an **open-source, in-IDE agentic coding plugin** for VS Code that extends your development environment with AI-powered agents. It features:

- **Specialized modes** - Different agents for different tasks (Architect, Code, Ask, Debug, Orchestrator)
- **Custom modes** - Create your own specialized agents with defined workflows
- **MCP integration** - Connect to external services (GitHub, search engines, knowledge bases)
- **Agent collaboration** - Coordinate multiple agents for complex multi-step projects

---

## Demo Plan

### Phase 1: Introduction to Roo Code

**Objective**: Familiarize participants with Roo Code fundamentals

- Overview of Roo Code as an agentic coding plugin
- Understanding the **modes system** (specialized agents)
- Built-in modes vs custom modes
- How agents use tools, execute commands, and collaborate

---

### Phase 2: MCP Configuration

**Objective**: Set up external service integrations via `.roo/mcp.sample.json`

The demo includes 5 MCP (Model Context Protocol) servers:

| MCP | Purpose | Key Tools |
|-----|---------|-----------|
| **GitHub** | Repository operations | `get_issue`, `create_pull_request`, `search_issues` |
| **Context7** | Library documentation lookup | `resolve-library-id`, `get-library-docs` |
| **DuckDuckGo Search** | Web research | `search`, `fetch_content` |
| **Graphlit** | Knowledge base & content ingestion | `webCrawl`, `queryContents`, `ingestUrl` |
| **Crunchbase** | Startup/company data | Company research tools |

**Setup Steps**:
1. Copy `.roo/mcp.sample.json` to `.roo/mcp.json`
2. Add your API keys for each service
3. Understand each MCP's role in the research workflow

---

### Phase 3: Design Custom Research Agent Mode (Group Activity)

**Objective**: Use Tarxan Mode Manager to create a purpose-built research agent

The group will decide together:
- **Agent name and purpose** - What will this research agent specialize in?
- **Research steps and workflow** - What deliberate process should it follow?
- **MCP integration** - Which tools should it leverage and when?
- **Output format** - What deliverables should it produce?
- **Validation processes** - How should it verify and cite information?

---

### Phase 4: Run Research & Generate Repository (Group Activity)

**Objective**: Execute actual research using our custom agent

The group will:
1. **Choose a research topic** together
2. **Run the research workflow** using our custom agent
3. **Generate repository artifacts** (reports, data, documentation)
4. **Review and iterate** on outputs
5. Optionally create GitHub issues for follow-up research

---

## Repository Structure

```
.
├── README.md                 # This file
├── .roomodes                 # Custom mode definitions
├── .roo/
│   ├── mcp.json             # MCP configuration (create from sample)
│   ├── mcp.sample.json      # MCP configuration template
│   ├── rules/               # Global agent rules
│   └── rules-{mode}/        # Mode-specific rules
└── docs/                    # Generated documentation (TBD)
```

## Available Custom Modes

This demo includes the **Tarxan agent ecosystem**:

| Mode | Description |
|------|-------------|
| 🪃 **Orchestrator** | Coordinates complex, multi-step projects |
| 🧠 **Planning Agent** | Structured reasoning and task decomposition |
| 🏗️ **Architect** | High-level system design with diagrams |
| 📋 **Delegator** | Converts architecture into GitHub issues |
| 🛠️ **Implementation Agent** | Writes code and unit tests |
| 📝 **Documentation Agent** | Maintains project documentation |
| 🔍 **Code Review Agent** | Reviews code quality |
| 🔒 **Security Agent** | Identifies vulnerabilities |
| ⚡ **Performance Agent** | Optimizes efficiency |
| 🎭 **Mode Manager** | Creates and manages custom modes |

---

## Getting Started

1. Install [Roo Code](https://github.com/RooVetGit/Roo-Code) in VS Code
2. Clone this repository
3. Copy `.roo/mcp.sample.json` to `.roo/mcp.json`
4. Add your API keys
5. Open the repository in VS Code with Roo Code enabled

---

## License

MIT
