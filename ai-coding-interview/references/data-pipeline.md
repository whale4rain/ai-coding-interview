# Data / Pipeline Tasks

Read when the README asks for data processing, ETL, aggregation, parsing, file conversion, or pipeline jobs.

## Contract First

- Copy exact input format, output format, ordering, delimiters, and field names from the README.
- Note source paths, output paths, and run command; write reproducible tests with fixtures.

## Module Shape

- Typical modules are reader/parser, transformation logic, writer/output, and tests.
- Keep transform logic in pure functions and inject time or filesystem where tests need determinism.

## Hidden-Test Checklist

- Empty input, header-only input, malformed rows, missing columns, extra whitespace, unicode, large inputs.
- Deterministic ordering: define sort keys and tie-breakers; keep output stable.
- Grain and duplicates: one logical record should not be counted more than once; dedupe with a complete tie-breaker.
- Boundaries: nulls, negative/zero, overflow, timezone, date boundaries, pagination/chunking.
- Failure behavior: partial failures, retry, skip vs fail, idempotent reruns.
- Performance: stream or batch large inputs and avoid quadratic growth.

## Verify

- Test the smallest fixture, a boundary case, and a realistic-size sample.
- Run the exact command from the README and diff the key output.
