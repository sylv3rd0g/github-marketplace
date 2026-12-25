# Marketplace feature archive

The second-brain workspace is continuing separately as
[graph2ndbrain](https://github.com/sylv3rd0g/graph2ndbrain).
This repository retains the original design and all marketplace-specific
requests. These are product ideas, not implemented services.

## GitHub application container

- Search GitHub repositories and show repository name, creator, and actions
  for adding an application or inspecting its README in a detail window.
- Only accept GitHub-sourced application modules. Clone each approved
  repository into its own folder under `modules/`.
- Use configured AI to review compatibility and suggest launch settings;
  require explicit approval before installing or executing downloaded code.
- Add, launch, update, and remove applications using verified adapters or
  user-provided configuration. Keep permanent system components separate.
- Suggest applications without installing them, including the original
  Markdown editor, Mermaid editor, and Vaultwarden. Include an Add tile and
  an expandable catalog of suggested applications.
- Generate customizable SVG module icons through a user-configured AI
  provider, validating and sanitizing SVG before display.
- Detect repository URLs from drag-and-drop or consent-based clipboard
  inspection. Embed approved README content for discovery and retrieval.

## Shared agent gateway

- Provide a CLI and MCP interfaces over shared Python application services.
- Proxy selected local MCP servers with namespacing, permissions, and
  capability discovery. Non-MCP applications remain user-facing.
- Add and distribute skills for other applications without assuming a skill
  is an executable tool or exposing an unrestricted command interface.
- Offer GitHub Copilot CLI-backed chat when the user has the appropriate
  account and subscription; avoid creating a custom OAuth application.

## Optional applications and discovery

- Integrate a user-installed LibreChat agentic search deployment rather than
  building an agentic search engine from scratch.
- Explore pandas-backed web-result comparison tables with sourced values,
  alternatives, normalized units, refresh history, and contextual actions.
- Offer a mini-browser with consent-based history/time tracking and adjacent
  research notes.
- Explore optional Bitwarden/Vaultwarden integration only after dedicated
  security design; never put passwords in process arguments.
- Retain all original skill and project references in `references.md`.

The second-brain application's document editing, projects, knowledge graph,
metadata, and backups do not depend on implementing this marketplace.
