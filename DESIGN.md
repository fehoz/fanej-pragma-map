# fanej-pragma-map design notes

These design notes explain why fanej-pragma-map keeps its pragma map report sorted, small and free of runtime dependencies.

Goals: pragma map for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Comments can hide parts of a statement from naive splitters, so the parser treats that case explicitly.
