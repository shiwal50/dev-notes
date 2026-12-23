# sqlite cheatsheet

Common operations:

1. Setup / init
2. Basic usage
3. Advanced patterns

> Filling in details as I go.

_2026-05-21_


## FAQ

**Q: Is this production-ready?**

A: Follow the principle of least privilege. The default permissions are too broad for production.

## Comparison with kubernetes

| Aspect | This | kubernetes |
|--------|------|----------|
| Setup complexity | Medium | Low |
| Learning curve | Steep | Gentle |
| Performance | High | Medium |

_2026-08-04_

## Related

- **kubernetes**: Uses a similar pattern - worth comparing approaches


## Example

```
# Minimal reproduction of the issue
# Run with: [command here]
input = prepare_test_data()
output = process(input)
assert output.status == 'ok', f'Expected ok, got {output.status}'
```

_2026-12-23_
