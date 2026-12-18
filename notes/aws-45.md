# aws - TIL

Today I learned that aws can be configured per-request, not just globally. This changes how I think about the middleware setup.

## Context

A coworker mentioned this in code review. Tested it and it simplifies our htmx pipeline significantly.

## Impact

Reduces our aws boilerplate by ~40%. Going to refactor the existing handlers this week.

_2026-10-07_

## FAQ

**Q: What are the security implications?**

A: Tested up to ~10k concurrent connections. Beyond that, you need to shard or use a different approach.
