# ssh

Useful ssh patterns I picked up:

## Core principles

- Use feature flags instead of long-lived branches.
- Make illegal states unrepresentable.

## Applied to ssh

In practice, this means your ssh setup should have a clear initialization phase and a clear shutdown phase. Mixing concerns leads to resource leaks that only show up in long-running processes.

## Anti-patterns to avoid

1. Don't cache ssh results without a TTL
2. Don't share ssh connections across threads without pooling
3. Don't log sensitive ssh config values (seen this too many times)

_2026-12-27_
