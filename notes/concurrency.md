# concurrency - TIL

Today I learned that concurrency supports streaming out of the box - no need for the workaround I was using.

## Context

A coworker mentioned this in code review. Tested it and it simplifies our dns pipeline significantly.

## Impact

This fixes a subtle bug we've had for months. The workaround was masking the real issue.

_2026-12-18_
