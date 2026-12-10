# Mutable permissions and asynchronous boundaries

## Trace the lifetime of an authorization decision

Find identity resolution, resource lookup, each await/queue boundary, and the final data release or state change. Ask whether ownership, tenant/project membership, account status, session validity or the resource itself can change between them. Derive revocation semantics from trusted policy. If unspecified and material, identify the assumption instead of claiming immediate revocation support.

For a single-process synchronous in-memory commit, re-authenticate from the current session store and re-fetch the authoritative resource after body parsing and other awaited work. Re-evaluate the exact actor/action/resource permission. Perform the mutation without another await between that final decision and the mutation. Do not mutate a stale detached object captured before the wait.

For asynchronous reads, validate permissions before expensive access and again before releasing protected bytes when policy requires current authorization at disclosure. State whether streaming uses snapshot authorization or checks revocation between chunks; bytes already delivered cannot be recalled. Do not promise continuous revocation from one pre-stream check.

For a database or multiple processes, use authorization predicates in the write query, version checks, transactions/appropriate locks, or another established atomic mechanism. A JavaScript check followed by an awaited database write has another race window. Do not hold database locks while waiting for an untrusted request body.

For background jobs, define whether permissions are checked at submission, execution or both. Persist only the necessary scope, resolve current permissions at execution when required, and test revocation while queued. For payments or destructive operations, also examine idempotency and state-transition constraints.

## Verify the boundary deterministically

Start an authorized request and pause it at an observable boundary (for example, send a partial request body, observe initial lookup, revoke access, then finish the body). Check the response and authoritative state. Repeat for the relevant independent dimensions: ownership, tenant, project membership, role, account/session status and resource deletion/replacement.

Keep at least one valid operation as a control so a blanket denial cannot pass. Restore shared session state between cases. Fail or mark incomplete a test whose synchronization point was never reached; do not report a timeout or skipped case as a successful denial. Avoid arbitrary sleeps and tests that call only an authorization helper rather than the actual request path.

Record the concurrency model explicitly. In-memory tests validate one event-loop implementation, not cross-process database isolation or filesystem race resistance.
