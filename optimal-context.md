# Design Document: Single-block control flow with first-class functions

## Purpose

Provide concrete rules and patterns for writing code where all control flow lives in one place, supported by single-purpose, first-class functions. Optimize context density and changeability by keeping the business story in one block and keeping helper functions shallow, leaf-only, and single-purpose.

## First-Class Operations

Data Access & State

- [Get](#get) (retrieve state)
- [Set](#set) (write/update state)
- [Delete](#delete) (remove state)
- [Search/Query](#searchquery) (indexed lookup, filtering, ranking)
- [Resolve/Lookup](#resolvelookup) (map identifiers → resources)
- [Cache](#cache) (get/set/invalidate ephemeral state)

Data Processing

- [Transform](#transform) (pure reshape)
- [Derive/Compute](#derivecompute) (generate new values, calculations)
- [Aggregate](#aggregate) (summarize/combine multiple values)
- [Convert/Format](#convertformat) (representation changes, unit conversions)
- [Encrypt/Decrypt/Hash](#encryptdecrypthash) (secure transformations)
- [Migrate/Evolve](#migrateevolve) (schema/data version changes)

Validation & Integrity

- [Validate](#validate) (deterministic checks)
- [Authorize/Authenticate](#authorizeauthenticate) (security & policy checks)
- [Reconcile](#reconcile) (compare & resolve differences between sources)

Interaction & Communication

- [Notify/Publish](#notifypublish) (push events/messages downstream)
- [Consume/Subscribe](#consumesubscribe) (receive and acknowledge upstream messages)
- [Route/Dispatch](#routedispatch) (forward to correct handler/destination)
- [Schedule/Enqueue](#scheduleenqueue) (deferred or async work)

Observability & Measurement

- [Log/Trace](#logtrace) (record events for auditing/metrics)
- [Measure/Benchmark](#measurebenchmark) (collect timing/throughput metrics)

Lifecycle Management

- [Initialize/Construct](#initializeconstruct) (create new entity/instance)
- [Cleanup/Dispose](#cleanupdispose) (release/reset resources)

## Operation Definitions

### Get
- What: Retrieve external state by key or simple criteria.
- Purpose: Read current state to inform branching, validation, or downstream writes.
- Inputs: Keys/IDs or minimal lookup criteria.
- Outputs: Raw record(s) as returned by the source or a not-found/technical error.
- See also: [Search/Query](#searchquery), [Resolve/Lookup](#resolvelookup), [Cache](#cache), [Set](#set)

### Set
- What: Create or update external state atomically.
- Purpose: Persist business decisions or side effects.
- Inputs: Fully constructed payload; optional idempotency key.
- Outputs: Confirmation (ID/version) or structured error with context.
- See also: [Get](#get), [Delete](#delete), [Reconcile](#reconcile)

### Delete
- What: Remove external state.
- Purpose: Enforce retention policies, revoke access, or correct data.
- Inputs: Keys/IDs, preconditions/versions, policy guardrails.
- Outputs: Confirmation or structured error (including policy violations).
- See also: [Set](#set), [Reconcile](#reconcile), [Authorize/Authenticate](#authorizeauthenticate)

### Search/Query
- What: Retrieve sets of records using filters/sorting/pagination.
- Purpose: Discovery, listings, reporting, ranking.
- Inputs: Filter criteria, sort, page/limit; optional indices/fields.
- Outputs: Result set with total/count/next-cursor (if applicable) or error.
- See also: [Get](#get), [Resolve/Lookup](#resolvelookup), [Aggregate](#aggregate)

### Resolve/Lookup
- What: Map identifiers or references to concrete resources.
- Purpose: Turn handles, slugs, tokens, or foreign keys into canonical entities.
- Inputs: Reference/handle/token; optional namespace/scope.
- Outputs: Resolved entity or not-found/ambiguous error.
- See also: [Get](#get), [Search/Query](#searchquery), [Authorize/Authenticate](#authorizeauthenticate)

### Cache
- What: Read/write/invalidate ephemeral state with explicit policy owned by main.
- Purpose: Improve performance while keeping policy decisions in main.
- Inputs: Cache key, TTL/policy provided by main, value (for set), tags (optional).
- Outputs: Cached value/empty, or cache mutation confirmation.
- See also: [Get](#get), [Set](#set), [Search/Query](#searchquery)

### Transform
- What: Pure reshaping of data structures.
- Purpose: Adapt shapes between layers without business or I/O concerns.
- Inputs: Value(s) to reshape.
- Outputs: New value(s) with identical semantics but different shape.
- See also: [Convert/Format](#convertformat), [Derive/Compute](#derivecompute)

### Derive/Compute
- What: Deterministically compute new values from inputs.
- Purpose: Business formulas, scoring, classification without side effects.
- Inputs: Source values and parameters.
- Outputs: New computed value(s).
- See also: [Aggregate](#aggregate), [Transform](#transform)

### Aggregate
- What: Combine multiple values into a summary.
- Purpose: Summaries, totals, rollups, grouping, windowed results.
- Inputs: Collection(s) of values and aggregation rules.
- Outputs: Aggregate(s) and optional intermediate stats.
- See also: [Search/Query](#searchquery), [Derive/Compute](#derivecompute)

### Convert/Format
- What: Change representation, encoding, or units.
- Purpose: Serialization, parsing, unit conversions, display formatting.
- Inputs: Value(s) and target representation/units.
- Outputs: Converted value(s) or parse/format error.
- See also: [Transform](#transform), [Encrypt/Decrypt/Hash](#encryptdecrypthash)

### Encrypt/Decrypt/Hash
- What: Apply cryptographic transformations.
- Purpose: Confidentiality, integrity, authentication, and non-repudiation.
- Inputs: Plaintext/ciphertext/data, algorithm/keys/salts.
- Outputs: Ciphertext/plaintext/digest or error.
- See also: [Authorize/Authenticate](#authorizeauthenticate), [Convert/Format](#convertformat)

### Migrate/Evolve
- What: Change schema/data versions in a controlled manner.
- Purpose: Forward/backward compatible evolution of data and storage.
- Inputs: Current version, target version, migration plan/steps.
- Outputs: Migration status, version markers, and errors requiring intervention.
- See also: [Reconcile](#reconcile), [Aggregate](#aggregate)

### Validate
- What: Deterministic checks against rules and invariants.
- Purpose: Ensure inputs/contracts are satisfied before side effects.
- Inputs: Value(s) to validate, rule set/policy.
- Outputs: Ok/boolean with error list, or Result type.
- See also: [Authorize/Authenticate](#authorizeauthenticate), [Transform](#transform)

### Authorize/Authenticate
- What: Verify identity and enforce access policies.
- Purpose: Control who can act and what they may do.
- Inputs: Credentials/tokens, subject, action, resource, policy context.
- Outputs: Allow/deny decision with reasons and/or identity claims.
- See also: [Validate](#validate), [Delete](#delete), [Resolve/Lookup](#resolvelookup)

### Reconcile
- What: Compare states from different sources and resolve differences.
- Purpose: Bring systems into agreement with minimal loss of intent.
- Inputs: Two or more authoritative states, reconciliation policy.
- Outputs: Differences, proposed actions, and/or applied changes with results.
- See also: [Get](#get), [Set](#set), [Migrate/Evolve](#migrateevolve)

### Notify/Publish
- What: Push events/messages to downstream systems.
- Purpose: Fan-out, integration, eventual consistency, user notifications.
- Inputs: Fully constructed payload, topic/channel, headers/metadata.
- Outputs: Acknowledgment/offset or error.
- See also: [Route/Dispatch](#routedispatch), [Schedule/Enqueue](#scheduleenqueue), [Consume/Subscribe](#consumesubscribe)

### Consume/Subscribe
- What: Receive and acknowledge events/messages from upstream systems.
- Purpose: Drive workflows from external signals and event streams.
- Inputs: Subscription/topic, consumer group/offset, batch size, ack mode.
- Outputs: Delivered message(s), acknowledgment result, or error.
- See also: [Notify/Publish](#notifypublish), [Route/Dispatch](#routedispatch), [Schedule/Enqueue](#scheduleenqueue)

### Route/Dispatch
- What: Forward a request or message to the correct handler/destination.
- Purpose: Demultiplexing, service selection, or internal hop routing.
- Inputs: Address/selector, payload.
- Outputs: Forwarding result or error.
- See also: [Notify/Publish](#notifypublish), [Consume/Subscribe](#consumesubscribe)

### Schedule/Enqueue
- What: Defer work for later or asynchronous execution.
- Purpose: Background processing, retries, rate-limiting, batching.
- Inputs: Job/task payload, queue/topic, delay/ETA, retry policy (owned by main).
- Outputs: Enqueue confirmation (ID/ETA) or error.
- See also: [Notify/Publish](#notifypublish), [Consume/Subscribe](#consumesubscribe)

### Log/Trace
- What: Record technical events for auditing and diagnostics.
- Purpose: Enable observability without altering control flow.
- Inputs: Event name, key fields/IDs, metrics context.
- Outputs: Best-effort write confirmation; failures bubble up if required.
- See also: [Measure/Benchmark](#measurebenchmark)

### Measure/Benchmark
- What: Collect timing, counters, and resource metrics.
- Purpose: Quantify performance and capacity.
- Inputs: Timers/counters and labels/dimensions.
- Outputs: Metric emission confirmation or error.
- See also: [Log/Trace](#logtrace)

### Initialize/Construct
- What: Create and prepare resources or entities.
- Purpose: Start lifecycles with explicit ownership and configuration.
- Inputs: Config/parameters, templates, defaults.
- Outputs: New resource/entity handle or error.
- See also: [Cleanup/Dispose](#cleanupdispose), [Set](#set)

### Cleanup/Dispose
- What: Release resources and undo allocations.
- Purpose: Ensure hygiene, avoid leaks, and finalize lifecycles.
- Inputs: Resource handles/IDs; optional timeouts/policies.
- Outputs: Confirmation or error; should be idempotent.
- See also: [Initialize/Construct](#initializeconstruct)
## Guidelines

### General Rules
- All control flow (branching, retries, loops, error routing) stays in main.
- Leaf functions are single-purpose and perform one operation only.
- No leaf function calls another leaf; only library/platform primitives are allowed.
- Parameters are explicitly typed; no hidden globals.
- Returns are structured results (value + error state).

### By Operation Category

Data Access & State ([Get](#get), [Set](#set), [Delete](#delete), [Search/Query](#searchquery), [Resolve/Lookup](#resolvelookup), [Cache](#cache))
- Function does exactly one read/write/delete/query.
- No retries, caching policies, or fallbacks inside leafs — leave these to main.
- Idempotency guaranteed (or explicit idempotency key exposed).
- Inputs are primitive keys/IDs; outputs are raw results or structured errors.

Data Processing ([Transform](#transform), [Derive/Compute](#derivecompute), [Aggregate](#aggregate), [Convert/Format](#convertformat), [Encrypt/Decrypt/Hash](#encryptdecrypthash), [Migrate/Evolve](#migrateevolve))
- Function is pure (no I/O, no clock, no randomness).
- Deterministic: same inputs → same outputs.
- No swallowing of errors — propagate them up.
- Only extracted if reused or maps directly to a business concern.

Validation & Integrity ([Validate](#validate), [Authorize/Authenticate](#authorizeauthenticate), [Reconcile](#reconcile))
- Function performs deterministic checks only.
- Returns boolean + error list or Result object.
- No branching logic beyond shaping error results.
- Security-sensitive checks (Authorize, Reconcile) are explicit, auditable, and isolated.

Interaction & Communication ([Notify/Publish](#notifypublish), [Consume/Subscribe](#consumesubscribe), [Route/Dispatch](#routedispatch), [Schedule/Enqueue](#scheduleenqueue))
- Function performs a single communication step (e.g., publish one event, enqueue one job).
- No retries/backoff inside leafs.
- Payload is fully constructed before calling.
- Errors bubble up; main decides retry/fallback.

Observability & Measurement ([Log/Trace](#logtrace), [Measure/Benchmark](#measurebenchmark))
- Leaf logs technical details only (endpoint, duration, payload size).
- No business decisions are logged here — those belong in main.
- Measurements return raw data (duration, counters) for main to interpret.

Lifecycle Management ([Initialize/Construct](#initializeconstruct), [Cleanup/Dispose](#cleanupdispose))
- Function creates or disposes resources cleanly.
- No branching or retries — straight-line.
- Ensure cleanup functions are idempotent.

### By Dimension
- Pure ops ([Transform](#transform), [Validate](#validate), [Convert/Format](#convertformat)) → inline-friendly, unit tested.
- Impure ops ([Get](#get), [Set](#set), [Notify/Publish](#notifypublish), [Cache](#cache)) → explicit leaves, orchestrated by main.
- Recoverable ops → return retryable errors, main applies retry logic.
- Irrecoverable ops → fail fast, surface explicit error states.
- Security-sensitive ops ([Authorize/Authenticate](#authorizeauthenticate), [Encrypt/Decrypt/Hash](#encryptdecrypthash), [Reconcile](#reconcile), [Delete](#delete)) → always explicit, never hidden in helpers.

### Testing Strategy
- Unit test all pure functions (high coverage, fast).
- Write contract tests for impure leaves (Get/Set/Publish/etc.) against a fake adapter or local test double.
- Use integration tests with mocks/stubs for impure boundaries; keep them minimal and focused on orchestration in main.
- End-to-end test security-critical and reconciliation/migration ops and any cross-system invariants.
- Validate that error states are surfaced correctly to main, including retryable vs non-retryable classification.

## Multi-Dimensional Groupings

### By Side-Effects

- Pure (no I/O):
    - [Transform](#transform)
    - [Derive/Compute](#derivecompute)
    - [Validate](#validate)
    - [Convert/Format](#convertformat)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
    - [Aggregate](#aggregate)
      Note: Aggregate is pure over provided inputs. If it needs external data, split into a [Get](#get) leaf plus a pure Aggregate in main.
- Impure (does I/O / side effects):
    - [Get](#get)
    - [Set](#set)
    - [Delete](#delete)
    - [Search/Query](#searchquery)
    - [Resolve/Lookup](#resolvelookup)
    - [Cache](#cache)
    - [Notify/Publish](#notifypublish)
    - [Consume/Subscribe](#consumesubscribe)
    - [Route/Dispatch](#routedispatch)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Log/Trace](#logtrace)
    - [Measure/Benchmark](#measurebenchmark)
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)
    - [Migrate/Evolve](#migrateevolve)
    - [Reconcile](#reconcile)

### By Time-Sensitivity

- Immediate / Deterministic
    - [Transform](#transform)
    - [Validate](#validate)
    - [Convert/Format](#convertformat)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
    - [Aggregate](#aggregate)

- Deferred / Non-deterministic
    - [Get](#get)
    - [Set](#set)
    - [Delete](#delete)
    - [Search/Query](#searchquery)
    - [Resolve/Lookup](#resolvelookup)
    - [Cache](#cache)
    - [Notify/Publish](#notifypublish)
    - [Consume/Subscribe](#consumesubscribe)
    - [Route/Dispatch](#routedispatch)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Log/Trace](#logtrace)
    - [Measure/Benchmark](#measurebenchmark)
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)
    - [Migrate/Evolve](#migrateevolve)
    - [Reconcile](#reconcile)
    - [Authorize/Authenticate](#authorizeauthenticate)

### By Failure Mode

Note: Categories are not mutually exclusive; an operation can appear in multiple buckets.

- Retryable by system (automatic retry may succeed under policy):
    - [Get](#get)
    - [Set](#set)
    - [Delete](#delete)
    - [Search/Query](#searchquery)
    - [Resolve/Lookup](#resolvelookup)
    - [Cache](#cache)
    - [Notify/Publish](#notifypublish)
    - [Consume/Subscribe](#consumesubscribe)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Route/Dispatch](#routedispatch)

- Non-retryable by system (retry unlikely to help without external change):
    - [Validate](#validate)
    - [Authorize/Authenticate](#authorizeauthenticate)

- User-correctable (requires user/operator action to proceed):
    - [Validate](#validate)
    - [Authorize/Authenticate](#authorizeauthenticate)
    - [Reconcile](#reconcile)
    - [Migrate/Evolve](#migrateevolve)

- Complex / Policy-driven (often needs human decision or compensation):
    - [Reconcile](#reconcile)
    - [Migrate/Evolve](#migrateevolve)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
    - [Aggregate](#aggregate)
    - [Transform](#transform)
    - [Convert/Format](#convertformat)
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)
    - [Log/Trace](#logtrace)
    - [Measure/Benchmark](#measurebenchmark)

### By Change Volatility

- Stable
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
    - [Convert/Format](#convertformat)
    - [Aggregate](#aggregate)
- Volatile
    - [Validate](#validate)
    - [Authorize/Authenticate](#authorizeauthenticate)
    - [Transform](#transform)
    - [Derive/Compute](#derivecompute)
    - [Search/Query](#searchquery)
    - [Notify/Publish](#notifypublish)
    - [Route/Dispatch](#routedispatch)
- Medium (tech-driven change)
    - [Get](#get)
    - [Set](#set)
    - [Delete](#delete)
    - [Resolve/Lookup](#resolvelookup)
    - [Cache](#cache)
    - [Migrate/Evolve](#migrateevolve)
    - [Reconcile](#reconcile)
    - [Log/Trace](#logtrace)
    - [Measure/Benchmark](#measurebenchmark)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Consume/Subscribe](#consumesubscribe)

### By Security/Compliance Sensitivity

- High sensitivity
    - [Authorize/Authenticate](#authorizeauthenticate)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
    - [Delete](#delete)
    - [Log/Trace](#logtrace) (audit logs)
    - [Reconcile](#reconcile)
    - [Migrate/Evolve](#migrateevolve)
- Moderate sensitivity
    - [Get](#get)
    - [Set](#set)
    - [Notify/Publish](#notifypublish)
    - [Consume/Subscribe](#consumesubscribe)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Route/Dispatch](#routedispatch)
    - [Cache](#cache)
    - [Resolve/Lookup](#resolvelookup)
- Low sensitivity
    - [Transform](#transform)
    - [Validate](#validate)
    - [Convert/Format](#convertformat)
    - [Aggregate](#aggregate)
    - [Derive/Compute](#derivecompute)
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)
    - [Measure/Benchmark](#measurebenchmark)
    - [Search/Query](#searchquery)

### By Composability

- Composable (pipeline-friendly)
    - [Transform](#transform)
    - [Derive/Compute](#derivecompute)
    - [Aggregate](#aggregate)
    - [Validate](#validate)
    - [Convert/Format](#convertformat)
    - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
- Orchestrated (require central control)
    - [Get](#get)
    - [Set](#set)
    - [Delete](#delete)
    - [Notify/Publish](#notifypublish)
    - [Consume/Subscribe](#consumesubscribe)
    - [Route/Dispatch](#routedispatch)
    - [Reconcile](#reconcile)
    - [Migrate/Evolve](#migrateevolve)
- Hybrid (sometimes composable, sometimes orchestrated):
    - [Search/Query](#searchquery)
    - [Resolve/Lookup](#resolvelookup)
    - [Cache](#cache)
    - [Schedule/Enqueue](#scheduleenqueue)
    - [Log/Trace](#logtrace)
    - [Measure/Benchmark](#measurebenchmark)
    - [Initialize/Construct](#initializeconstruct)
    - [Cleanup/Dispose](#cleanupdispose)

### By Human Visibility
- User-visible outcomes:
  - [Notify/Publish](#notifypublish)
  - [Route/Dispatch](#routedispatch)
  - [Search/Query](#searchquery)
  - [Aggregate](#aggregate)
  - [Validate](#validate) errors
  - [Authorize/Authenticate](#authorizeauthenticate)
  - [Reconcile](#reconcile)
  - [Migrate/Evolve](#migrateevolve)
- Behind-the-scenes (technical only):
  - [Transform](#transform)
  - [Derive/Compute](#derivecompute)
  - [Convert/Format](#convertformat)
  - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
  - [Cache](#cache)
  - [Resolve/Lookup](#resolvelookup)
  - [Get](#get)
  - [Set](#set)
  - [Delete](#delete)
  - [Consume/Subscribe](#consumesubscribe)
  - [Schedule/Enqueue](#scheduleenqueue)
  - [Log/Trace](#logtrace)
  - [Measure/Benchmark](#measurebenchmark)
  - [Initialize/Construct](#initializeconstruct)
  - [Cleanup/Dispose](#cleanupdispose)

### By Testing Difficulty
- Easy (unit-test friendly)
  - [Transform](#transform)
  - [Derive/Compute](#derivecompute)
  - [Validate](#validate)
  - [Convert/Format](#convertformat)
  - [Encrypt/Decrypt/Hash](#encryptdecrypthash)
  - [Aggregate](#aggregate)
- Harder (require mocks/stubs)
  - [Get](#get)
  - [Set](#set)
  - [Delete](#delete)
  - [Search/Query](#searchquery)
  - [Resolve/Lookup](#resolvelookup)
  - [Cache](#cache)
  - [Notify/Publish](#notifypublish)
  - [Consume/Subscribe](#consumesubscribe)
  - [Route/Dispatch](#routedispatch)
  - [Schedule/Enqueue](#scheduleenqueue)
- Hardest (integration/system tests):
  - [Reconcile](#reconcile)
  - [Migrate/Evolve](#migrateevolve)
  - [Log/Trace](#logtrace)
  - [Measure/Benchmark](#measurebenchmark)
  - [Initialize/Construct](#initializeconstruct)
  - [Cleanup/Dispose](#cleanupdispose)
  - [Authorize/Authenticate](#authorizeauthenticate)

## Operational Characteristics

### Scales and Legend
- Purity: 1 = impure/side-effecting, 5 = pure/no I/O
- Time-sensitivity: 1 = immediate/deterministic, 5 = deferred/async/non-deterministic
- Failure Risk: 1 = low likelihood/severity, 5 = high likelihood/severity
- Change Volatility: 1 = rarely changes, 5 = changes often
- Security Sensitivity: 1 = low, 5 = high (PII/secrets/policy-critical)
- Composability: 1 = orchestration-only, 5 = pipeline-friendly/pure
- User Visibility: 1 = invisible to users, 5 = directly user-facing
- Testability: 1 = hardest (env-dependent), 5 = easiest (unit-testable)

|                        | Purity | Time-sensitivity | Failure Risk | Change Volatility | Security Sensitivity | Composability | User Visibility | Testability |
|------------------------|--------|------------------|--------------|-------------------|----------------------|---------------|-----------------|-------------|
| [Get](#get)                    | 1 | 3 | 3 | 3 | 3 | 2 | 2 | 2 |
| [Set](#set)                    | 1 | 3 | 3 | 3 | 3 | 2 | 2 | 2 |
| [Delete](#delete)                 | 1 | 3 | 3 | 3 | 5 | 2 | 3 | 2 |
| [Search/Query](#searchquery)           | 2 | 3 | 3 | 4 | 2 | 3 | 5 | 3 |
| [Resolve/Lookup](#resolvelookup)         | 2 | 3 | 3 | 3 | 3 | 3 | 2 | 3 |
| [Cache](#cache)                  | 2 | 3 | 3 | 3 | 3 | 3 | 2 | 3 |
| [Transform](#transform)              | 5 | 1 | 2 | 4 | 1 | 5 | 2 | 5 |
| [Derive/Compute](#derivecompute)         | 5 | 1 | 2 | 4 | 1 | 5 | 3 | 5 |
| [Aggregate](#aggregate)              | 4 | 2 | 3 | 3 | 2 | 4 | 4 | 4 |
| [Convert/Format](#convertformat)         | 5 | 1 | 2 | 2 | 1 | 5 | 2 | 5 |
| [Encrypt/Decrypt/Hash](#encryptdecrypthash)   | 4 | 2 | 3 | 2 | 5 | 4 | 2 | 4 |
| [Migrate/Evolve](#migrateevolve)         | 2 | 4 | 4 | 3 | 5 | 2 | 4 | 1 |
| [Validate](#validate)               | 5 | 1 | 5 | 4 | 2 | 5 | 4 | 5 |
| [Authorize/Authenticate](#authorizeauthenticate) | 4 | 2 | 5 | 5 | 5 | 3 | 4 | 1 |
| [Reconcile](#reconcile)              | 2 | 4 | 4 | 3 | 5 | 2 | 4 | 1 |
| [Notify/Publish](#notifypublish)         | 1 | 4 | 3 | 4 | 3 | 2 | 5 | 2 |
| [Consume/Subscribe](#consumesubscribe)   | 1 | 4 | 3 | 3 | 3 | 2 | 2 | 2 |
| [Route/Dispatch](#routedispatch)         | 2 | 3 | 3 | 4 | 3 | 3 | 4 | 2 |
| [Schedule/Enqueue](#scheduleenqueue)       | 1 | 4 | 3 | 3 | 3 | 2 | 3 | 2 |
| [Log/Trace](#logtrace)              | 1 | 2 | 2 | 3 | 4 | 2 | 2 | 1 |
| [Measure/Benchmark](#measurebenchmark)      | 2 | 2 | 2 | 3 | 3 | 2 | 2 | 2 |
| [Initialize/Construct](#initializeconstruct)   | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 |
| [Cleanup/Dispose](#cleanupdispose)        | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 |


## Core imperatives (source of truth)

1. All control flow MUST be in the same block.
2. Extract one level deep from the main block to maintain a single source of truth.
3. The units of abstraction are first-class functions:
    1. Get external state (api calls, cache reads, database queries)
    2. Set external state (api calls, database writes)
    3. Transform data (pure functions: map, reduce, filter, reshape)
    4. Validate data (pure or deterministic checks)
    5. I/O
4. Do not wrap more than one first-class function in a block.
    1. Repetition is acceptable if it preserves single-purpose blocks.
5. Optimize context in the main block. Avoid boundaries that hide decision logic.

## Architecture overview

1. One orchestrator block (the main block) contains all branching, sequencing, looping, retries, and error routing.
2. One-level-deep leaf functions perform single operations: get, set, transform, or validate.
3. Leaf functions do not call other project-defined functions. They may call platform/library/SDK primitives.
4. Data contracts are explicit in function signatures and return values. No implicit globals.

## Control flow policy

- Only the main block may:
    - Decide which branch to take.
        - Loop or retry operations.
        - Short-circuit the process.
        - Aggregate and route errors.
- Leaf functions are straight-line:
    - No business-driven branching based on domain rules.
    - Minimal local control only for resource hygiene (e.g., try/finally for a file handle) and not to alter business flow.

## First-class function taxonomy and constraints

- [Get](#get) external state
    - Input: lookup parameters as primitives (strings, numbers, IDs).
    - Output: all data as received. No control flow or business decisions, error handling, etc.
    - Request shaping/preparation happens in main (or via a pure [Transform](#transform)); leaves accept fully prepared inputs.
    - No caching policy decisions inside; caching behavior is decided in main.
    - No retries/backoff inside; retries live in main.
- [Set](#set) external state
    - Input: concrete payloads with all required fields.
    - Output: confirmation/IDs or error with enough context.
    - Request shaping/preparation happens in main (or via a pure [Transform](#transform)); leaves accept fully prepared inputs.
    - Must be idempotent or expose idempotency keys; idempotency strategy chosen in main.
    - No retries/backoff inside.
- [Transform](#transform) data
    - Pure, deterministic, no side effects.
    - No I/O, no clock reads, no randomness.
    - Do not catch and swallow errors; surface them.
- [Validate](#validate) data
    - Pure, deterministic checks.
    - Return either:
        - boolean + error list, or
        - structured Result type (ok/value or error/reasons).
    - No transformation beyond shaping an error report.
Note on I/O: In this taxonomy, I/O is not a separate first-class verb. All input/output concerns are represented by specific operations such as [Get](#get), [Set](#set), [Notify/Publish](#notifypublish), [Consume/Subscribe](#consumesubscribe), [Route/Dispatch](#routedispatch), [Schedule/Enqueue](#scheduleenqueue), [Log/Trace](#logtrace), [Measure/Benchmark](#measurebenchmark), [Initialize/Construct](#initializeconstruct), and [Cleanup/Dispose](#cleanupdispose). Choose one of these verbs; do not introduce a generic "I/O" leaf.

## Layering and extraction rules

- Exactly one level of extraction from main.
    - main (contains all control flow)
        - Leaf functions: `X::get()`, `Y::set()`, `Z::transform()`, `Q::validate()`
- Leaf functions do not call other leaf functions.
- Prefer inline implementations to extraction.
    - Only extract if a leaf function maps to a business concern or is re-used in more than one place.

### Extraction decision checklist
- Reused in more than one place?
- Performs I/O or depends on environment/clock?
- Maps to a clear business concern boundary?
- Exceeds ~10–15 lines or benefits from focused unit tests?
- Improves testability/observability when isolated?

If any answer is yes, extract; otherwise prefer inline in main.

## Data contracts

- All function parameters explicitly typed/shaped.
- All functions return either:
    - Value or structured error, or
    - Result object with discriminated union semantics (ok/error).
- No hidden mutation of inputs; leaf functions do not mutate input objects.

## Security and secrets

- Leaves receive clients/credentials via explicit parameters/deps; they do not read env vars or secret stores directly.
- Secrets management is centralized in main/bootstrap. Main constructs authorized clients and passes them in.
- Authorization decisions are explicit (see [Authorize/Authenticate](#authorizeauthenticate)); no hidden policy inside leaves.
- PII/logging: never log PII or secrets; apply redaction at the source. Use allow-lists for log fields.

## Error handling

Choose one error strategy per module/service and apply it consistently:

- Preferred: Leaf functions return a structured Result type; main orchestrator interprets it.

Main responsibilities:
- Decide retry, fallback, or fail based on `retryable` and policy.
- Aggregate validation errors and decide proceed vs abort.
- Map technical errors to user/upstream facing errors.

## Logging and observability

- Default: Enable minimal, operation-scoped technical logging in leaves (e.g., endpoint/resource, duration, attempt). Do not log business decisions in leaves.
- Main: Log business milestones, branch selection, retries/backoffs, and final outcomes.

## Concurrency, retries, and timeouts

- All concurrency orchestration lives in main (parallel fetches, throttling).
- Retries and backoff strategies are in main.
- Patterns owned by main:
  - Fan-out/fan-in: run independent leaves in parallel; aggregate Results; proceed on quorum/all-success per policy.
  - Bounded parallelism: limit concurrency to N; apply backpressure/queuing in main.
  - Error aggregation: collect per-leaf errors with context; decide cancel/continue based on policy.
  - Timeouts: set per-operation deadlines in main; pass via explicit parameters/deps.
  - Cancellation: main holds cancellation tokens and propagates them; leaves honor tokens and exit quickly.

## Transactions and compensation patterns

- Main starts/commits/rolls back transactions; leaves accept a transaction handle/context from main.
- Compose multiple `set` leaves atomically by passing the same transaction/context; leaves do not open/commit on their own.
- In distributed flows without transactions, main coordinates sagas/compensations; leaves provide idempotent `set` operations and explicit compensating actions where applicable.

## Idempotency and deduplication

- Main generates/provides idempotency keys (standard field: `idempotency_key`) and passes them to `set`/`publish`/`enqueue` leaves.
- Leaves must be idempotent when given a key, or explicitly expose how idempotency is achieved. No hidden dedup policy inside leaves.
- For publish/enqueue, include deduplication keys where supported; handle duplicates downstream according to policy owned by main.


## Determinism and side effects

- Pure leaves (e.g., [Transform](#transform), [Validate](#validate), [Convert/Format](#convertformat), [Encrypt/Decrypt/Hash](#encryptdecrypthash), [Aggregate](#aggregate)) are pure and deterministic: no I/O, no clock reads, no randomness.
- Impure leaves (e.g., [Get](#get), [Set](#set), [Notify/Publish](#notifypublish), [Consume/Subscribe](#consumesubscribe), [Route/Dispatch](#routedispatch), [Schedule/Enqueue](#scheduleenqueue)) are straight-line, single-operation side effects with no business branching or retries.
- No hidden mutation of inputs; leaves do not mutate input objects. Side effects are limited to their explicit external operation.

## Caching

- Cache key construction and freshness/TTL policy are decided in main.
- Invalidation decisions (when to evict/refresh) live in main; leaves do not decide.
- Prevent stampedes in main (single-flight, jittered TTLs, background refresh) — not inside leaves.
- Leaves may accept an explicit cache interface to read/write by key as directed by main, but must not implement cache policy internally.

## Code organization and naming

- Prefer inline for tiny, one-off pure transforms/validations.
- Extract leaves to their own file when any of the following is true:
  - Reused in >1 place
  - Maps to a clear business concern boundary
  - Impure operation (any I/O)
- Name leaves with a consistent verb pattern:
  - Pattern: `BusinessConcern::action()` (e.g., `Order::set()`, `LateCustomerOrders::get()`)
  - Language-specific guidance:
    - TypeScript/JavaScript: module exports function `actionBusinessConcern()` or named export within concern module.
    - Go: package `concern`, function `Action(ctx, ...)`.
    - Python: module `concern.py`, function `action(...)`.
    - Rust: module `concern`, function `action(...)` with explicit types.
- The main block is labeled `handle()`.
- Leaf functions are stored into their own directories by their action:
  - `set/`
  - `get/`
  - `validate/`
  - `transform/`

## Anti-patterns (and fixes)

- Anti-pattern: a helper that validates, transforms, and saves in one function.
    - Fix: split into `X::validate()`, `Y::transform()`, `Z::set()` and call them from main in sequence.
- Anti-pattern: a leaf function that retries or loops internally.
    - Fix: expose a single-attempt operation and put retries in main.
- Anti-pattern: transformation functions that read environment variables or current time.
    - Fix: pass environment/time in as parameters or move time-sensitive logic to main.
- Anti-pattern: utility modules where helpers call other helpers and hide decisions.
    - Fix: flatten to single-level leaves and pull decisions into main.

## Change management benefits

- New business rules: change main only; leaf functions remain stable.
- New data source or endpoint: replace a get/set leaf without touching control flow.
- New validation rule: add a validate leaf or extend existing validation, and adjust main’s decision.

## LLM generation checklist (what to output)

- Provide:
    - One main block that contains all control flow.
    - A flat set of leaf functions, each implementing exactly one of: [Get](#get), [Set](#set), [Transform](#transform), [Validate](#validate).
- Do not:
    - Nest helpers or create helper-to-helper calls.
    - Implement retries, loops, or branching in leaf functions.
    - Combine multiple first-class concerns in one function.
- Do:
    - Keep parameters explicit; avoid hidden global state.
    - Return structured results or throw domain-specific errors consistently.
    - Keep transforms and validations pure.
    - Accept repetition if it prevents mixed responsibilities.

## Review checklist

- Is all branching, looping, and error routing in main?
- Are all helpers leaf-level and single-purpose?
- Does any helper call another helper? If yes, flatten.
- Are retries/backoffs/timeouts set in main?
- Are data contracts explicit and pure functions side-effect-free?
- Are get/set operations free of business decisions?

This document is the implementation contract. If a change seems to require adding control flow outside main or nesting helpers, reconsider the design to preserve the single-block control flow and first-class function boundaries.
