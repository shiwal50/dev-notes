# hexagonal

## Details

The trick is to separate the read and write paths. Streaming is more resilient to timeouts.

## See also

- concurrency
- graphql

_2026-01-15_

## Comparison with bash

| Aspect | This | bash |
|--------|------|----|
| Learning curve | Steep | Gentle |
| Performance | High | Medium |
| Community | Large | Growing |

_2026-08-09_

## Comparison with zod

| Aspect | This | zod |
|--------|------|---|
| Setup complexity | Medium | Low |
| Community | Large | Growing |
| Performance | High | Medium |

_2026-08-18_

## Example

```
# Minimal reproduction of the issue
# Run with: [command here]
input = prepare_test_data()
output = process(input)
assert output.status == 'ok', f'Expected ok, got {output.status}'
```

_2026-11-29_
