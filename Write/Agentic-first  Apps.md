**Agentic-first** means designing an app or plugin where **autonomous AI agents** (LLMs that <font color="#2DC26B">plan</font>, <font color="#4bacc6">use tools</font>, <font color="#f79646">act</font>, and <font color="#c0504d">iterate</font>) are the primary users or co-pilots—not just humans. 

**Obsidian** is the canonical example because:
- Everything lives as plain **Markdown files** in a local folder (vault) → agents can `read_file`/`write_file`/`grep` directly via filesystem or CLI.
- Rich linking, backlinks, and <font color="#2DC26B">graph</font> → natural for RAG and context.
- YAML frontmatter + community plugins (Dataview queries, Templater, Tasks) → structured data agents can manipulate.
- Obsidian <font color="#2DC26B">CLI</font> + plugins like **Obsidian Agent Client Protocol**, Copilot, SystemSculpt → agents get slash commands, note mentions, terminal access, and approval-gated edits.
- <font color="#2DC26B">Git</font> integration + local-first → agents can commit, branch, and version safely.

This setup lets agents treat your knowledge base like a programmable environment: they explore, edit, query, and orchestrate workflows without proprietary APIs or lock-in.

### Core Primitives to Build an Agentic-First Plugin/App
These are the minimal, composable building blocks. Implement them in any order; they compound powerfully.

1. **Local-first plain-text / open-format storage**  
   - Core data = editable files on disk (Markdown, Org-mode, JSON, block-based like Logseq).  
   - No opaque databases. Use directory structure + frontmatter/properties for metadata.  
   - Why? LLMs parse text perfectly; agents use simple `fs` tools without auth or rate limits.

2. **Atomic filesystem + graph primitives (tools)**  
   - Expose as discoverable functions: `list_files`, `read_file`, `write_file`/`append_block`, `search` (fuzzy + semantic), `query_graph` (backlinks, Dataview-style), `move/rename/delete`.  
   - Add graph ops: create links, resolve backlinks, traverse hierarchies.  

3. **Standardized capability discovery & invocation (MCP or equivalent)**  
   - **Model Context Protocol (MCP)** is the emerging standard.  
   - Agents auto-discover tools, schemas, permissions, and examples.  
   - Supports two-way: app exposes data/tools; agents call them securely.  
   - Extensions like **MCP Apps** let tools return interactive UIs (forms, dashboards) inside agent chats.
   - **MCP vs Skills:**
     - **MCP** = capability transport + contract layer (tool discovery, typed schemas, auth/permissions, invocation).
     - **Skills** = behavior/workflow layer (task playbooks, reusable prompts, repo-specific conventions, orchestration logic).
     - They are complementary, not substitutes: MCP gives agents reliable *access* to tools; skills teach agents *how* to use them well for repeatable outcomes.
   - **What to prioritize when:**
     - Platform interoperability across many clients/agents: prioritize MCP first.
     - Consistent execution quality inside one team/repo: prioritize skills first.
     - Best long-term architecture: MCP foundation + skill packs per domain.

4. **Structured + queryable metadata layer**  
   - YAML/JSON frontmatter, tags, properties, or block-level attributes.  
   - Built-in or plugin queries (SQL-like or graph traversal).  
   - Agents generate/update structured data reliably.

5. **Extensibility hooks**  
   - Plugin/script system (JS, Lua, Lisp, Python) that agents can invoke or hot-load.  
   - Templates, buttons, or workflows agents can trigger.

6. **Headless / CLI / API surface**  
   - Full functionality via terminal or REST/WebSocket (Obsidian CLI is gold for this).  
   - Agents run non-interactively or in loops.

7. **RAG & observability primitives**  
   - Auto-embed on file change (or on-demand).  
   - Semantic search tool.  
   - Action logs, human approval gates, undo/version history.

8. **Workflow & collaboration primitives**  
   - Task queues, daily notes, calendars, or shared vaults.  
   - Multi-agent handoff (e.g., one agent researches, another summarizes/edits).

These primitives turn the app into an **executable environment** for agents: they reason over context, call tools, observe results, and iterate—just like coding agents do in IDEs.

### Examples Beyond Obsidian
- **Logseq** (closest sibling): Open-source, local-first, block-based outliner (still Markdown under the hood). Built-in queries, graph, and **native MCP server** for agents to read/write pages/blocks/search the entire knowledge graph. Excellent for hierarchical/outliner-style agentic workflows.

- **Emacs + Org-mode**: The OG agentic system. Plain-text files with headings, TODOs, properties, tables, and links. Full Lisp extensibility means agents (or you) can script anything. Heavily used with Claude Code / Cursor-style agents for task tracking, design docs, and code. Skewed Emacs even adds MCP integration out of the box.

- **VS Code / Cursor / Zed ecosystems** (with extensions): File-based by default. Agents get native file I/O + LSP. Cursor is literally built as an agentic-first IDE. Add MCP servers or plugins for RAG/graph views.

- **MCP-native or MCP-wrapped tools**: Any app can become agentic by shipping an MCP server (e.g., task managers, calendars, or custom vaults). Examples in the wild: Logseq MCP tools, Agentic Tools MCP for tasks/memories, Fast.io (file storage + built-in RAG + MCP for agents).

- **Anytype** (emerging local-first contender): Object-based (more structured than pure Markdown), fully local/P2P, E2E encrypted. Great foundation for agents that need typed data (people, projects, etc.) while retaining ownership.

- **TiddlyWiki** or single-file wikis: Extreme portability; one HTML file + plugins. Agents can edit via text tools.

### How to Build or Extend One Yourself
- **Start minimal**: Create a folder-based Markdown vault + a simple MCP server (or Obsidian/Logseq plugin) exposing the 5-6 atomic tools above. Add one small skill pack for your top recurring workflow (e.g., research -> summarize -> update notes).  
- **Test with agents**
- **Go multi-agent**: Shared vault + task handoff primitives.

This approach beats cloud-only "AI features" inside apps because agents get **full control + full context + zero vendor lock-in**. Your data stays yours, agents become truly powerful, and the system improves as frontier models improve—no waiting for the app vendor to add features.
