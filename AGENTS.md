# External tools go through Composio

All third-party services (web search, scraping, library docs, app integrations) are reached through the Composio MCP only. Do not add or expect direct MCP servers for Exa, Firecrawl or Context7.

## Library docs (Context7 via Composio)

Fetch current documentation whenever the user asks about a library, framework, SDK, API, CLI tool, or cloud service, even well-known ones. This includes API syntax, configuration, version migration, library-specific debugging, setup instructions, and CLI usage. Use it even when you think you know the answer. Prefer it over web search for library docs.

Do not use for: refactoring, debugging, or reviewing code that does not depend on a library or platform API, or general programming concepts.

1. `CONTEXT7_MCP_RESOLVE_LIBRARY_ID` with the library name and what to look up, unless the user gives an exact `/org/project` ID.
2. Pick the best match by exact name, description relevance, snippet count, source reputation (High/Medium) and benchmark score. Use version-specific IDs when the user names a version.
3. `CONTEXT7_MCP_QUERY_DOCS` with that ID and a query scoped to one concept. For several distinct concepts, make one call per concept.
4. Answer from the fetched docs.

Run both through `COMPOSIO_MULTI_EXECUTE_TOOL` (find them with `COMPOSIO_SEARCH_TOOLS` if needed). Never send secrets, credentials, personal data or proprietary code in a query.
