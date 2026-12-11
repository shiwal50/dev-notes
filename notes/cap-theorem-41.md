# cap-theorem notes

Quick reference for something I keep forgetting.

## Setup

```bash
# basic cap-theorem initialization
# TODO: add actual commands from my project
echo "setup cap-theorem"
```

## Common patterns

1. **Default config**: Usually fine for dev, but tighten for prod
2. **Error handling**: Always wrap in try/catch (or equivalent)
3. **Cleanup**: Don't forget teardown - leaks are subtle

## Gotchas




See also: htmx

_Updated 2026-08-06_

## FAQ

**Q: Is this production-ready?**

A: Tested up to ~10k concurrent connections. Beyond that, you need to shard or use a different approach.

## FAQ

**Q: How does this scale?**

A: Use this when you need the specific guarantees it provides. For simpler cases, the alternative is fine.
