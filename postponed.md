# Postponed product ideas

These are retained product requests, not features implemented by the HTML
preview. The product brief describes the desired first application milestone;
everything below can be scheduled in later increments.

## Runtime and integrations

- Compile the shared Python core with Cython after the pure-Python application
  has been validated; package a Windows executable and installer.
- Expose shared services through a CLI and MCP server for local agents to read
  and write data, with explicit permissions and namespaced tool mappings.
- Proxy user-added MCP servers and skill artifacts for other applications.
- Add a GitHub-only module catalog: search repositories, inspect READMEs and
  license details, review compatibility using configured AI, clone selected
  repositories into `modules/`, configure adapters, launch, update, and remove
  them. Non-MCP modules are user-facing only; map supported MCP servers.
- Suggest uninstalled applications on the home screen, including the requested
  Markdown editor, Mermaid project, and Vaultwarden, alongside an Add action.
  Allow custom module icons and AI-assisted SVG logo generation using the
  user's configured provider.
- Consider the user's GitHub Markdown editor and Mermaid Live Editor as
  optional integrations; do not install third-party repositories automatically.

## AI and discovery

- Add a GitHub Copilot CLI-powered chat experience for users with the relevant
  GitHub account and subscription. Configure separate inference and embedding
  models, support appropriate BYOK providers, and offer LM Studio for local
  inference. Confirm actual provider and model capabilities.
- Offer model discovery and comparison through Hugging Face, including model
  size, embedding dimensions where available, licensing, and compatibility.
  Ask before changing models or rebuilding existing embeddings.
- Support explicit clipboard or drag-and-drop repository discovery, subject to
  user consent, and build an index of approved GitHub README content.
- Explore graph intelligence and recommendations beyond the initial semantic
  document graph, including configurable types, filters, and evidence.

## Search, data, and research

- Integrate a user-installed LibreChat agentic search solution after verifying
  its actual interfaces; do not build a replacement agentic search engine in
  this project by default.
- For web comparison results, investigate a pandas-backed spreadsheet-style
  workspace with multiple sheets and contextual actions. Preserve per-cell
  sources and retrieval dates, distinguish sourced, calculated, and inferred
  values, show disagreements, label unknowns, and keep refresh history.
- Add a mini-browser for research, with user-controlled visit tracking and
  adjacent Markdown notes. Make tracking and external data sharing visible
  and consent-based.
- Add Windows contacts and calendar integration.

## Further product work

- Explore optional Bitwarden/Vaultwarden integration only with a dedicated
  security and product design; do not pass passwords in process arguments.
- Expand the system folder with independently maintainable settings,
  GitHub-search, and web-search components.
- Add user-controlled retention, backup scheduling, richer restore and
  recovery, project-level permissions if multiple user accounts are ever
  introduced, and expanded accessibility and performance testing.
