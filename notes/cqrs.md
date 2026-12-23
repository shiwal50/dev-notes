# cqrs

Useful cqrs patterns I picked up:

## Core principles

- Always validate inputs at the boundary, not deep inside.
- Timeouts should always be explicit, never infinite.

## Applied to cqrs

In practice, this means your cqrs setup should have a clear initialization phase and a clear shutdown phase. Mixing concerns leads to resource leaks that only show up in long-running processes.

## Anti-patterns to avoid

1. Don't cache cqrs results without a TTL
2. Don't share cqrs connections across threads without pooling
3. Don't log sensitive cqrs config values (seen this too many times)

_2026-12-23_
