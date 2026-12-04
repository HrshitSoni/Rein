# Rein — Architecture

Phone states an outcome in plain language → Mac does it → Mac proves it. The Mac is the
only executor; the phone is a remote control with a read-only trace.

**An intent router resolves a natural-language command to a declared capability, executes
it through the cheapest reliable mechanism, and reports `done` only when the declared
postcondition is true.**

Status: **proposal — no code written.** Nothing is built until this shape is approved.

## 1. Layout

```
Rein.sln
src/Rein.Core/        domain: models, registry, router, executor, verifier, memory, ledger
src/Rein.Server/      ASP.NET Core host: HTTP + SSE, config, DI — one process
tests/Rein.Tests/     xUnit — the spec (§12)
skills/<skill.id>/    manifest.json + scripts
config/               adapter wiring: db paths + queries (app knowledge, no code)
memory/               runtime state, gitignored (§7)
swift/ReinAX/         later: Accessibility helper. Not built.
swift/ReinSystemState/ later: lock/sleep via IOKit. Not built.
```

Two projects, not six: `Core` holds everything testable without a socket, `Server` is only
transport. One process means one writer owns the memory files. No CLI project — `curl` is
the client for now.

## 2. Components

| Component | Owns | Must never |
|---|---|---|
| **Gateway** | auth, HTTP shape, run lifecycle, SSE fan-out, idempotency keys | judge success |
| **Intent parser** | NL → `{skill_id, params, confidence}` from the registry | invent a skill; guess a handle |
| **Router** | capability choice, entity resolution, risk class, approval gate | execute anything |
| **Executor** | one attempt: spawn, capture exit/out/err, artifacts | retry on its own; claim success |
| **Verifier** | read app ground truth, return evidence | mutate state; trust exit codes |

The **registry** validates `skills/**/manifest.json` at startup and refuses to boot on a
bad one. **Memory** is §7, not a component.

States, one ordered path, no cycles:
`queued → parsing → awaiting_approval → executing → verifying → done | not_done | unknown | cancelled | failed`
`cancel` wins before `executing`; after that it is best-effort and the Mac still reports
what really happened.

## 3. Skill manifest — data, not code

**The engine must not know any app.** Adding a new app, or surviving a macOS update, must
not touch `Rein.Core`. Four generic seams carry all app knowledge, and all four are
declared in data:

| Seam | Generic interface | Where the app-specific part lives |
|---|---|---|
| `mechanism` | `url` / `applescript` / `shortcut` / `cli` | the script or shortcut name |
| `adapter` | `sqlite` / `applescript` (add more only when a skill needs one) | the query, path or URL |
| `resolver` | `contacts` / `alias` / `literal` | which fields map to a handle |
| `template` | `{{param}}` substitution | the human-readable summary |

So: no app names, bundle ids, table names, or `if (app == "Messages")` in `Core`. A new
capability is a new folder under `skills/`. The test `CoreHasNoAppSpecificBranches` enforces
this by scanning core sources for app identifiers.

Honest limit: *where an app keeps its truth* and *its AppleScript dictionary* cannot be
inferred. They are declared per skill — never guessed, never hardcoded in the engine.
The one shared exception is contact lookup: its database path and SQL live in
`config/contacts.json`, so `Core` stays free of app identifiers (`CoreHasNoAppSpecificBranches`
enforces this).

```jsonc
{
  "id": "message.send",
  "version": "0.1.0",
  "title": "Send a message",
  "risk": "irreversible",
  "summary_template": "Send {{service}} to {{recipient.name}} ({{recipient.handle}}): \"{{body}}\"",
  "params": {
    "recipient": { "type": "entity", "required": true,
                   "resolve": { "adapter": "contacts", "return": "handle" } },
    "body":      { "type": "string", "required": true, "maxLength": 2000 },
    "service":   { "type": "string", "default": "auto", "enum": ["auto", "imessage", "sms"] }
  },
  "preconditions": [
    { "adapter": "applescript", "script": "skills/message.send/ready.applescript",
      "on_fail": "app_not_ready" }
  ],
  "action": {
    "tier": 2, "mechanism": "applescript",
    "script": "skills/message.send/send.applescript",
    "args": { "handle": "$recipient.handle", "body": "$body", "service": "$service" }
  },
  "postcondition": {
    "adapter": "sqlite", "path": "~/Library/Messages/chat.db", "within": "15s",
    "query": "select guid, is_delivered, error, date, service from message
              where is_from_me = 1 and text = :body
                and handle_id = (select rowid from handle where id = :handle)
                and date > :since order by date desc limit 1",
    "bind": { "handle": "$recipient.handle", "body": "$body",
              "since": { "param": "$run.started_at", "transform": "apple_epoch" } },
    "acceptance":   { "mode": "first", "expect": { "guid": "not_null" } },
    "confirmation": { "mode": "first", "expect": { "is_delivered": "=1", "error": "=0" } },
    "evidence": ["guid", "service", "is_delivered", "error", "date"]
  },
  "examples": [
    { "text": "Message Papa that I'm running late",
      "params": { "recipient": "Papa", "body": "I'm running late" } }
  ]
}
```

- **Two levels of proof, generically.** `acceptance` = the app took the action;
  `confirmation` = ground truth agrees. "Sent but undelivered" is then a general concept,
  not a Messages special case. A skill may omit `acceptance`; it may not omit
  `confirmation`.
- **`expect` is a tiny closed matcher**: mode `first | any | all | empty`; operators `=`,
  `!=`, `>`, `<`, `not_null`, `is_null`, `contains`. No expression language, no `eval`.
- `$param` values are resolved by the server from validated params; process arguments go
  through `ArgumentList` / `osascript … argv`. **No shell strings, no `bash -c`, ever.**
- `resolve` names an adapter, not an app. The model may output `"Papa"`; it may never output
  a handle.
- `service` is chosen by the human at approval, or defaults to `auto`. Never model-guessed.
- `risk` ∈ `read | write | irreversible | destructive` is the only approval input.
- Transforms (`apple_epoch`) are named and live in the adapter layer — Apple-specific, never
  app-specific. Unknown fields are a startup error, so typos fail loudly.

## 4. Verification contract

Every skill declares **exactly one** postcondition, expressed against an adapter. The
verifier returns one of four results, always with evidence:

- `verified(evidence)` — confirmation matched: the app's own store agrees.
- `accepted_only(evidence)` — acceptance matched, confirmation did not. Not success.
- `not_verified(reason, evidence)` — no matching state after the full `within` budget.
- `unverifiable(reason)` — ground truth could not be read (permission, app closed).
- `probe_incompatible(detail)` — the query no longer fits the app (column/table changed).

Adapters are read-only and bounded: SQLite opened `?mode=ro` with a 2 s timeout, 100-row
cap, and no DDL/DML statements permitted. Poll every 500 ms up to `within` (acceptance gets
a shorter 2 s budget) and stop at the first confirmation.

**Never a screenshot, never the model, never an exit code.** Those three are
evidence-free; the whole point is to be independent of the thing that performed the action.

**Probe drift is how we survive macOS updates.** If a query fails because a schema changed,
the result is `probe_incompatible` → `unknown`, never `done`. A silent schema change cannot
manufacture a false success, and the trace names exactly which skill needs updating.

Mapping: confirmed → `done`. Accepted but unconfirmed → `not_done` / `confirmation_failed`.
Nothing there → `not_done` / `postcondition_not_met`. Unreadable → `unknown`. Incompatible
probe → `unknown` / `probe_incompatible`.

## 5. Approval policy

| risk | behavior |
|---|---|
| `read` | auto |
| `write` | auto, reported in the trace |
| `irreversible` | **approval required** (send, call, post) |
| `destructive` | approval + a second explicit confirmation step |

One approval = single-use token bound to `run_id` + hash of canonical `(skill_id, params)`,
TTL 120 s. Wrong run, reuse, or late approval → `409`. Reject/timeout executes nothing and
is written to the ledger so the same intent cannot later slip through. The
`approval_requested` event renders `summary_template` from the resolved params, so the human
approves exactly what will happen — the engine never composes app-specific prose itself.

**Choosing the app.** The approval event lists the options the skill declares (`imessage`,
`sms`). The approval response may pick one. An override is
only accepted from that declared list — never free text — and the server recomputes the
action hash before executing, so what runs is exactly what the human saw. A different
service is a different action, never a silent substitution.

## 6. Mechanism ladder

`1` URL scheme (instant) · `2` AppleScript/JXA, ~200 ms · `3` `shortcuts run`, ~1 s ·
`4` allowlisted CLI (`open`, `defaults`, `pmset`, `screencapture`) · `5` Accessibility,
last resort.

A skill names its mechanism. The router never silently downgrades to a slower tier. Slice 1
implements 1–4; tier 5 is out of scope.

## 7. Memory

Plain JSON/JSONL, human-readable, single writer, temp-then-rename.

| File | Contents | Used for |
|---|---|---|
| `preferences.json` | timezone, preferred messaging service, explicit aliases | deterministic defaults; an explicit alias beats Address Book |
| `ledger.jsonl` | append-only `intent_hash, action_hash, run_id, skill, outcome, at` | duplicate suppression |
| `failures.jsonl` | `code, skill, params_hash, at, detail` | failure memory in traces |
| `recipes.json` | intent pattern → `{skill, param_template, successes, attempts, status}` | skipping the model later |
| `runs/<run_id>.jsonl` | the event log | snapshots, replay, post-mortems |

**Idempotency:** before executing, hash `(skill_id, params)`; if the ledger has an
in-flight or succeeded entry within 10 min, return that run instead of executing.
**Decay:** success rate < 50 % over ≥ 4 uses → `stale`; the router must then use the model
path. Recipes store the intent pattern and param shape, never message bodies.

## 8. Protocol

**Phone → Mac: HTTP/1.1 + JSON.** Tiny, retriable, `curl`-debuggable; idempotency keys
make retries over a flaky network safe.

**Mac → phone: Server-Sent Events.** Events are one-way (control already POSTs), so
WebSocket framing is dead weight and its reconnect logic is where thin clients break. SSE
is ~30 lines in Swift (`URLSession.bytes(for:)`), reconnects for free, and `Last-Event-ID`
gives replay polling would force us to build. Polling stays the fallback: iOS drops the
stream in the background, so on foreground the client reconnects with `Last-Event-ID`, then
falls back to `GET /v1/runs/{id}` — which is why that endpoint is in the protocol from day
one.

**Tailscale: confirmed, two adjustments.** (1) Bind Kestrel to `127.0.0.1` and publish via
`tailscale serve`, not `0.0.0.0`: real HTTPS, nothing on the LAN, ACL-able. (2) Tailnet
membership is not app auth — every request also carries a 64-hex bearer token (phone
Keychain, `0600` file on the Mac). "Mac unreachable" must surface as `unreachable`, distinct
from "action failed". Versioned under `/v1`; errors always `{"error":{"code","message"}}`.

**Intent**
```http
POST /v1/intents
Authorization: Bearer <token>
Idempotency-Key: 8f14e45f-ea3b-4c1f-9d0a-1b2c3d4e5f60

{ "protocol": 1, "text": "Message Papa that I'm running 10 minutes late",
  "client_sent_at": "2026-12-02T19:40:11Z" }
```
```json
202 { "run_id": "run_01JQ8Z6K3M", "state": "queued",
      "accepted_at": "2026-12-02T19:40:11.204Z", "events_url": "/v1/events" }
```

**Approval / cancel / snapshot**
```http
POST /v1/runs/run_01JQ8Z6K3M/approval
{ "approval_id": "apr_01JQ8Z7A", "decision": "approve", "service": "sms" }
→ 200 { "run_id": "run_01JQ8Z6K3M", "approval_id": "apr_01JQ8Z7A",
        "accepted": true, "service": "sms", "action_hash": "sha256:7b2c…" }

POST /v1/runs/run_01JQ8Z6K3M/cancel          → 202 {"cancel_requested": true}
GET  /v1/runs/run_01JQ8Z6K3M                → {"state","intent","steps":[…],
                                               "pending_approval":{…}|null,"result":{…}|null}
```

**Health** (auth required, like everything else) → `GET /v1/health`
```json
{ "ok": true, "version": "0.1.0", "protocol": 1, "skills": ["message.send"],
  "parser": "groq", "chat_db": "ok" }
```
`chat_db` is `ok | permissiondenied | unavailable`; it tells the phone whether the Mac is
ready *before* an intent is accepted.

**Event stream**
```http
GET /v1/events
Accept: text/event-stream
Last-Event-ID: 1042            # on reconnect
```
```
id: 1043
event: run_started
data: {"run_id":"run_01JQ8Z6K3M","at":"2026-12-02T19:40:11.220Z","intent":"Message Papa that I'm running 10 minutes late"}

id: 1044
event: step
data: {"run_id":"run_01JQ8Z6K3M","seq":1,"phase":"parse","ok":true,"summary":"message.send, confidence 0.96","duration_ms":310}

: heartbeat

id: 1045
event: approval_requested
data: {"run_id":"run_01JQ8Z6K3M","approval_id":"apr_01JQ8Z7A","skill":"message.send","risk":"irreversible","summary":"Send iMessage to Papa (+15550100): \"I'm running 10 minutes late\"","params":{"recipient":{"name":"Papa","handle":"+15550100","match":"exact"},"body":"I'm running 10 minutes late","service":"imessage"},"options":["imessage","sms"],"expires_at":"2026-12-02T19:42:12Z"}

id: 1049
event: result
data: {"run_id":"run_01JQ8Z6K3M","status":"done","answer":"Delivered to Papa via iMessage.","duration_ms":2840,"evidence":[{"source":"chat.db","chat_guid":"iMessage;-;+15550100","message_rowid":88213,"service":"iMessage","is_delivered":true,"error":0,"sent_at":"2026-12-02T19:40:14Z","body_hash":"sha256:9c1e…"}],"recipe_saved":"recipe_01JQ8Z9B"}

id: 1050
event: failure
data: {"run_id":"run_01JQ8Z6K3M","code":"postcondition_not_met","stage":"verify","message":"No matching outgoing message in chat.db within 15s.","retryable":false,"trace_url":"/v1/runs/run_01JQ8Z6K3M"}
```

`id` is a per-process monotonic integer. Run logs are persisted per run for post-mortems,
but the live replay buffer (and the id counter) is in-memory and resets on restart — after a
restart, the phone recovers state with `GET /v1/runs/{id}`. Heartbeat comment every 15 s
keeps NAT paths warm.

## 9. Failure taxonomy and budget

Names are chosen so the phone can say what actually happened, not "something failed":

`unsupported_intent, ambiguous_entity, missing_param, app_not_available, app_not_ready,
permission_denied, parser_unavailable, mechanism_failed, confirmation_failed, postcondition_not_met,
postcondition_unverifiable, probe_incompatible, run_interrupted (cause: sleep | shutdown),
approval_rejected, approval_timeout, cancelled, duplicate_suppressed, budget_exhausted`

`mac_unreachable` is **client-side**: if the request reached the gateway, the Mac was awake.
So sleep never masquerades as an app error. `app_not_available` = the app cannot be reached
or launched; `app_not_ready` = it launched but is signed out or has no account; both carry a
`detail`. `confirmation_failed` = acceptance matched but the confirming probe did not (e.g.
`is_delivered = 0`); the code is generic, the evidence is not.

**Sleep during a run.** The Mac may sleep between accept and verify, freezing the process.
A wall-clock gap > 20 s between steps is detected and reported as `run_interrupted
(cause: sleep)` — never as success. To make that rare, the executor holds a power assertion
(`caffeinate -i`-equivalent, tier 4) for the duration of execute + verify only. We do not
keep the Mac awake while idle.

**At most 2 execution attempts for reversible work, then stop.** Retry only a transient
`mechanism_failed` **and** only when verification shows no effect. **Irreversible actions get
exactly one attempt:** if verification is inconclusive, a retry risks a duplicate message, so
the run reports what it actually knows instead of sending twice.

## 10. Swift / .NET boundary

.NET owns all logic, I/O, storage, HTTP. Swift exists only for what .NET cannot reach:
`AXUIElement` (tier 5) and IOKit lock/sleep state. Each is a **one-shot CLI**, never a
daemon: JSON in (argv/stdin), one JSON object on stdout, logs on stderr, exit `0` ok /
`2` unavailable / `3` permission denied / `4` bad input. No XPC, no SwiftUI, no app bundle.
P/Invoking ApplicationServices is possible but needs CFType bridging and a run loop; a
~200-line Swift CLI is the cheaper reliable mechanism.

## 11. Not being built yet, and why

- **iOS/SwiftUI/web client** — the protocol is the deliverable; UI now is untested UI around
  an unproven protocol.
- **Tier 5 accessibility/screenshot** — fragility before one tier-2 path is proven.
- **Model-driven multi-step planning** — one intent, one skill. Loops are how agents spin.
- **Recipe replay as a fast path** — recipes are saved so we can measure them; using them is
  the next slice.
- **APNs push** — needs Apple developer setup; SSE covers foreground.
- **Scheduling, wake, launchd** — availability is ops, not slice 1.
- **Any second skill** — measure this one end-to-end first.
- **SQLite/telemetry/Docker** — JSON files stay inspectable, per "I want to understand
  everything".
- **Multi-user, multi-Mac, token rotation** — one phone, one Mac, one token.
- **Fuzzy contact matching beyond exact + alias** — ambiguous is a valid answer.
- **An adapter for every app, or a plugin loader** — only `sqlite`, `applescript` and
  `contacts` exist until a second skill needs more. Generalising ahead of need is the same
  mistake as hardcoding.
- **A model that writes skills / auto-discovers app schemas** — manifests are hand-written
  for now. The engine being app-blind is what makes this possible later.
- **A "skill doctor"** — re-running probes to detect drift is proposed for when several
  skills exist; today `probe_incompatible` at runtime is enough.

## 12. Rules carried over, as tests

| Rule | Test |
|---|---|
| Never claim success without app evidence | `NoResultDoneWithoutVerifiedPostcondition` |
| Never repeat an action that already succeeded | `DuplicateIntentReturnsExistingRun` |
| Ledger suppresses duplicates | `LedgerBlocksSameActionHashWithinWindow` |
| Irreversible needs explicit approval | `SendWithoutApprovalNeverExecutes` |
| "Succeeded but nothing changed" is its own class | `ExitZeroButNoEffectReportsNoEffect` |
| Bounded recovery, never loop | `StopsAfterTwoAttempts` |
| Exact name beats fuzzy; plainest label wins | `ExactContactMatchPreferredOverFuzzy` |
| Recipe < ~50 % returns to discovery | `StaleRecipeForcesModelPath` (deferred: replay not built) |
| Overriding the app re-binds the approved action | `ServiceOverrideRebindsActionHash` |
| A receipt without delivery is not success | `UndeliveredMessageIsNotDone` |
| Sleep mid-run is reported, never hidden | `SleepGapReportedAsInterrupted` |
| No app knowledge in the engine | `CoreHasNoAppSpecificBranches` |
| A second skill needs no core change | `NewSkillRunsThroughGenericPath` |
| A changed app schema cannot fake success | `ProbeIncompatibleIsUnknownNotDone` |
| A failed intent may be retried; success may not | `FailedIntentCanBeRetried` |
| A send is never attempted twice | `IrreversibleIsNeverRetried` |
| Bodies are redacted from disk | `RunLogRedactsSensitiveParams` |

## 13. Decisions and what is still open

Decided in this round:

- **Verification:** Full Disk Access, so the verifier reads `chat.db` (§4). Granted to the
  Rein executable, not to Terminal.
- **Entity:** exact Contacts name; the human picks iMessage or SMS at approval; two matches
  fail with candidates (`ambiguous_entity`) instead of guessing.
- **Sleep:** no permanent wake. Power assertion held only during execute + verify; a mid-run
  sleep gap is reported as `run_interrupted`.
- **Generalisation:** the engine is app-blind; apps, schemas and dictionaries are declared in
  manifests (§3). Enforced by `CoreHasNoAppSpecificBranches`.
- **Exposure:** deferred. It does not block slice 1 — build and test on `127.0.0.1` with the
  bearer token, decide transport before the phone exists. Nothing is bound beyond loopback
  until then.

Still open:

1. ~~Trace privacy~~ — **decided: redact bodies.** `runs/*.jsonl` stores a body hash + length;
   the body itself exists only in memory and in the `approval_requested` event, never on disk.
2. ~~Scope of "choose app"~~ — **decided: iMessage vs SMS inside Messages.** WhatsApp/Telegram
   would be a separate skill with its own mechanism and confirmation.

## 14. Slice 1 status (what exists, what is unproven)

Built and green (16 tests): registry + manifest validation, intent parse, entity resolution,
approval gate with app override, tier-2 AppleScript executor, SQLite verification with
`acceptance`/`confirmation`, ledger dedupe, bounded recovery, redacted run logs, HTTP + SSE.

Exercised live: `POST /v1/intents` → Groq parse (`message.send`, 0.99 confidence) → SSE
`run_started`/`step`/`failure`, `GET /v1/runs/{id}` snapshot, idempotency replay, 401 without
token, and `permission_denied` with the real TCC message.

Not yet exercised — these need a human in System Settings or a real send:
- Contact lookup and `chat.db` verification (Full Disk Access).
- The AppleScript send itself (Messages signed in, Mac unlocked).
- Delivery confirmation semantics. `text = :body` is an exact match; if macOS rewrites the
  body, we will report `confirmation_failed` with evidence rather than claim success. That is
  the first thing to measure on a real send, and the fix — if needed — is one query in the
  manifest, not code.
