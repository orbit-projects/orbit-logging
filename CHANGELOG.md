# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Add an opt-in standard-library JSON formatter that includes Orbit Core's task-local runtime
  context without configuring handlers, sinks, or the root logger.
- Bound and sanitize selected record fields and omit exception messages, tracebacks, stack locals,
  and arbitrary extras. Applications remain responsible for the explicit message they log and for
  handler and sink configuration.
