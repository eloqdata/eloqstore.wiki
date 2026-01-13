# EloqStore FAQ

## How does EloqStore avoid recursively updating parent nodes when writing B+ tree pages?
Each B+ tree pointer stores a logical page ID rather than a raw physical address. A manifest tracks the mapping from logical IDs to physical pages:

- When a child node is updated, EloqStore writes a new physical page and updates the manifest entry for that logical ID.
- Parent nodes keep pointing at the same logical IDs, so they require no modifications.

This approach eliminates the classic “bubble up” cost of rewriting parent pages, and it isolates writers from readers even under concurrent workloads.
