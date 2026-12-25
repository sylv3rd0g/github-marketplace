# Product brief: GitHub Marketplace

## Vision

Create a polished, responsive Windows 11 desktop knowledge workspace in
object-oriented Python 3.14 or newer with a WebView2 interface. It should make
notes, diagrams, projects, and AI-assisted relationships useful at a glance,
while evolving into a container for user-selected GitHub applications.

The present `index.html` is a standalone design preview with sample data, not
the application implementation.

## Workspace and design

- Use a thoughtfully composed, expressive Bauhaus-inspired design with
  professional typography, a deliberate palette, cute customizable header
  actions, a footer, and custom window controls. Respect system light/dark and
  reduced-motion preferences and make the window and panels resizable.
- Arrange five panes: project/folder tree, file list, document, knowledge
  graph, and metadata. Support Markdown and Mermaid code and visual modes.
  The eventual Mermaid visual editor must allow directly editing nodes and
  connections; do not describe a static preview as that capability.
- Show the open document at the graph center. Clicking a related node opens the
  corresponding document at the matching passage and recenters the graph.
  Distinguish explicit links from semantic suggestions and show supporting
  excerpts and explanations.
- Add a welcome/loading experience, visible MIT terms and disclaimer, optional
  GitHub CLI login with skip, a settings area, and a tray menu for opening and
  exiting. GitHub login is not required to use the app.

## Projects and documents

- A project is a separate workspace for one Windows user. Ask at installation
  and for each new project how cross-project graph connections should work.
- Virtual folders are SQLite records, navigable and rearrangeable in the app.
  Dropped Markdown and Mermaid documents are copied into managed app storage.
  Allow the user to select data and backup locations.
- Index user-selected external folders without copying their documents. Offer
  an explicit copy-to-app action with a size preview; perform folder copies
  using asynchronous Robocopy and handle its Windows return codes correctly.
- Support Markdown, Mermaid, and text files for indexing; no image embeddings
  initially. Detect saved and external edits, re-index in the background,
  preserve relationships on recognizable renames, and mark missing files
  unavailable until the user decides what to do.

## Data, AI, and backup

- Use one dedicated process to manage SQLite access, schema migrations, and
  recovery. Store internal app data and system logs in the Windows user data
  directory; keep preferences in `settings.json` and secrets out of it.
- Combine relational records, full-text search, vectors, and graph
  relationships. Index document sections as well as whole documents and track
  model identity and index freshness. Clearly distinguish direct links and
  suggested relationships. Respect project visibility settings.
- Require a working embedding configuration during setup: local models served
  by LM Studio or a compatible remote embeddings endpoint. LM Studio is the
  intended local runtime, not a promise that every Hugging Face model is
  compatible. Present available model metadata, including vector dimensions
  where known, without inventing missing details. Hugging Face sign-in should
  be optional for public models and required only when access requires it.
- Let users choose providers and models by task. Store provider credentials in
  Windows Credential Manager. Request approval before sending local content
  to a remote AI provider or switching providers. If the embedding provider is
  temporarily unavailable, permit access to existing documents and the last
  indexed graph while clearly showing that indexing is unavailable.
- Enable managed-document history and automatic local restic backups by
  default during setup. Group rapid saves, let the user choose the backup
  location, and warn about same-drive backups. Generate a backup password,
  store it in Windows Credential Manager, and offer a recovery-key export.
  Verify restores and report backup failures visibly. Backup snapshots are
  intentional copies of managed documents.
- Keep rotating diagnostic logs without credentials, chat contents, or
  browsing details. Clearly surface initialization and database errors
  without overwriting user data.

## Delivery

Start with pure Python and validate on Windows 11 through Windows CI and human
review. Cython compilation is a later milestone. Check Windows/WebView2,
installer, AI runtime, database extension, and dependency compatibility
before committing to a specific implementation. Use third-party projects only
with appropriate license and security review.
