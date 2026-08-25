# Backend / API Tasks

Read when the README asks for an HTTP service, REST/API, backend server, or a business system with persistent state.

## Contract First

- Copy exact route, method, field, enum, status code, and error body from the README; do not invent names or values.
- Note required port, base path, auth, storage, run command, and test command.
- Smoke tests often run before business tests. If the README says smoke tests gate scoring, make the sample flow pass first.

## Module Shape

- Keep the same small module split; typical layers are entry/server, domain/service, repository/storage, and tests.
- Storage should survive restart unless the README explicitly allows in-memory only.

## Hidden-Test Checklist

- Validation: empty, malformed, oversized, unknown IDs, duplicate keys, unicode/whitespace, missing fields, query/limit/offset boundaries.
- Status codes: use the README's exact semantics (for example 400 vs 422, 404 vs 409).
- Idempotency: retries and duplicate submissions must not create duplicates or corrupt state.
- Concurrency: simultaneous create/update/delete, duplicate requests, and quota or rate-limit deductions must stay atomic.
- Ordering: output lists in a deterministic order and define tie-breakers.
- State machine: allow only listed transitions and reject invalid ones with the documented error.
- Time: inject a clock for TTL/expiry/rate-limit tests and check boundary semantics (`<=` vs `<`).

## Common Scenarios

- CRUD/task management: validation, missing entity, conflict, list order.
- Billing/quota: persist the balance, keep deduction atomic under concurrency, avoid losing requests.
- Cloud storage/messaging: file layout, overwrite/conflict, delete, isolation between users/domains, restart.
- Server/client systems: agree on protocol, auth, and storage isolation; test both processes together.

## Verify

- Write tests for happy path, key failures, boundaries, concurrency, restart, and invalid transitions.
- Start the server exactly as the README says and run the documented happy path before finishing.
