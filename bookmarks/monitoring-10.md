# monitoring - links

## Resources

- [monitoring reference](https://overreacted.io/monitoring) - Worth reading
- [monitoring in practice](https://uber.com/blog/monitoring-guide) - Production patterns

## Notes

The comments section has some good counter-arguments worth considering.

## Key quotes

> "The best code is the code you don't write."

_2026-12-21_

## Update (2026-12-29)

Found a better way to think about this. Instead of treating it as a request-response pattern, model it as a stream. The API supports both, but streaming is more resilient to timeouts and partial failures.

_2026-12-29_
