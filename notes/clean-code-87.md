# clean-code deep dive

Spent some time really understanding how clean-code works under the hood.

## Architecture

clean-code is built on an event loop model. Understanding this is crucial because blocking the loop (even briefly) cascades into latency spikes across all consumers. Keep handlers fast and defer heavy work.

## Performance characteristics

| Operation | Typical latency | Notes |
|-----------|----------------|-------|
| Read | 1-5ms | Cached path |
| Write | 5-20ms | Depends on durability setting |
| Bulk | 50-200ms | Amortized cost per item is lower |

> These are rough numbers from my testing. YMMV depending on logging config.

## When to use / when to avoid

**Use when**: You need clean-code's specific guarantees and the operational overhead is justified.
**Avoid when**: A simpler solution (like plain logging) works fine. Don't add clean-code just because it's trendy.

_2026-12-17_
