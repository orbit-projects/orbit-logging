# Orbit Logging: development

This package adapts Orbit task-local context to Python's standard logging record format. Keep the
public field schema deliberate, bounded, and independent of private Core internals.

## Local setup and checks

From the repository root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

The tests use in-memory `LogRecord` values and Core context bindings; they require no external log
collector. They cover field inclusion/exclusion, context propagation, message bounds, and output
label handling, but do not exercise a configured production handler or sink.

## Formatter change guidance

- Select fields explicitly. Do not serialize `record.__dict__`, arbitrary `extra` fields, or
  traceback text by default.
- Bound and sanitize fields that can be controlled by a caller or dynamic runtime value.
- Keep message truncation and output valid JSON, including for Unicode and exception records.
- Add tests that prove secrets are absent from the serialized line, not only from the returned
  Python object.
- Preserve Core public-context boundaries; avoid importing private runtime variables.
- Document any schema field addition because collectors and dashboards consume the output shape.

Follow the contribution guide, governance, code of conduct, and security policy. Keep fixtures
synthetic and report local validation separately from hosted CI and live collector behavior.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the formatter API, license, typing marker, and
dependency metadata. Verify clean installation on CPython 3.11–3.14 while keeping Core access
within its public context API and avoiding exporter/backend dependencies.

CI builds both distributions, installs each into a separate target directory, and imports
`orbit_logging` from outside the checkout on CPython 3.11–3.14. This checks the built archives;
it does not validate a published package index or external logging sink.

Review JSON schema and privacy behavior together. Confirm the formatter selects fields explicitly,
keeps Orbit application/request/correlation/trace/span context within documented bounds, truncates
messages above 16,384 characters with a valid JSON marker, and emits no arbitrary `LogRecord.extra`
fields. Exception type may be included, but exception message, traceback text, stack locals, and
secrets must remain omitted. Applications still must avoid passing secrets in message text. Test
serialized output, including Unicode and exception records, rather than only inspecting intermediate
objects.

Keep logger and handler ownership with the application. Importing the package must not configure
the root logger, install handlers, choose a sink, or add a transport. Document schema field changes
as compatibility changes for collectors and dashboards.

Separate in-memory record tests and hosted CI from sink validation. A release claim about output
encoding, redaction, or context must identify Python and Core versions exercised. Live sink checks
must name the handler/collector and configuration; formatter tests do not establish collector
acceptance or dashboard behavior. State any unverified sink integration clearly.
