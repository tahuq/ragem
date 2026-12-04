# ragem design notes

These design notes explain why ragem keeps its hex only report sorted, small and free of runtime dependencies.

Goal: hex only for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Some systems store UUIDs with braces or without hyphens, so this case is handled explicitly.
