# plugin-audit

A Claude Code plugin, once installed, can add text to every request: the descriptions of its
agents, the instructions of its MCP servers, and whatever its hooks insert at the start of a
session or before each prompt. Nothing tells the user how much a new plugin adds, and a plugin
nobody uses any more keeps adding it.

plugin-audit reports, at the start of a session:

- each enabled plugin not yet approved, with what it adds to every request;
- each plugin not used for a stated number of days.

It reports and changes nothing: removing or approving a plugin stays the user's decision.

## Status

Not released yet.

## License

MIT
