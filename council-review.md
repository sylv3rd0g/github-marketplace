# Council review

## Context and method

This review uses the requested council's architecture perspectives as a
**single-agent fallback**. It is not a transcript of independent agents. The
structure, interfaces, and first-principles perspectives were considered
separately, then compared and synthesized. The user subsequently clarified and
expanded the scope; those decisions are reflected below.

## Structure

The application is a Windows knowledge workspace and a future container for
GitHub-sourced applications. Keep permanent system components separate from
optional modules. A project is a data boundary within one Windows user's
installation, not a separate user account. Managed documents and external
references are distinct: managed documents are copied into app storage and
versioned; externally indexed folders remain where they are unless the user
explicitly copies them into the app.

## Interfaces

Build shared application services for eventual GUI, CLI, and MCP use. A
dedicated database process owns SQLite access. Keep project relationships,
documents, versions, graph edges, embeddings, and configuration explicit.
Differentiate real links from suggested semantic connections, show supporting
passages, and honor each project's cross-project visibility choice.

## Reality check

Use maintained components where practical and validate a Windows end-to-end
flow before depending on an integration. Mermaid is a diagram engine;
Mermaid Live Editor is a separate editor project. An LLM can suggest
relationships but cannot guarantee the safety or compatibility of a GitHub
repository. Confirm third-party licenses, Python 3.14 support, Windows packaging,
and component capabilities before adoption.

## Synthesis

The first application milestone is a beautiful five-pane desktop workspace
with real Markdown and Mermaid editing, projects, managed files, semantic
connections, metadata, and backups. Required embedding configuration supports
LM Studio locally or a compatible remote endpoint; existing content remains
accessible if the provider later becomes unavailable. Build progressively
around real workflows while preserving the broader product vision in
[postponed.md](postponed.md).

The HTML preview is only a design demonstration. It does not implement these
backend capabilities or imply that third-party repositories are installed.
