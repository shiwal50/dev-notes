# awk - TIL

Today I learned that awk can be configured per-request, not just globally. This changes how I think about the middleware setup.

## Context

A coworker mentioned this in code review. Tested it and it simplifies our concurrency pipeline significantly.

## Impact

Doesn't change much for our current setup, but good to know for the next project.

_2026-12-15_
