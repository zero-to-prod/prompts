# Design Document: Single-block control flow with first-class functions

## Purpose

Provide concrete rules and patterns for writing code where all control flow lives in one place, supported by single-purpose, first-class functions. Optimize context density and changeability by keeping the business story in one block and keeping helper functions shallow, leaf-only, and single-purpose.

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

- Get external state
    - Input: lookup parameters as primitives (strings, numbers, IDs).
        - Provide a callback to modify the request before sending.
    - Output: all data as received. No control flow or business decisions, error handling, etc.
    - No caching policy decisions inside; caching behavior is decided in main.
    - No retries/backoff inside; retries live in main.
- Set external state
    - Input: concrete payloads with all required fields.
        - Provide a callback to modify the request before sending.
    - Output: confirmation/IDs or error with enough context.
    - Must be idempotent or expose idempotency keys; idempotency strategy chosen in main.
    - No retries/backoff inside.
- Transform data
    - Pure, deterministic, no side effects.
    - No I/O, no clock reads, no randomness.
    - Do not catch and swallow errors; surface them.
- Validate data
    - Pure, deterministic checks.
    - Return either:
        - boolean + error list, or
        - structured Result type (ok/value or error/reasons).
    - No transformation beyond shaping an error report.
- I/O
    - Pure, deterministic, no side effects.
    - No transformation beyond shaping an error report.

## Layering and extraction rules

- Exactly one level of extraction from main.
    - main (contains all control flow)
        - Leaf functions: `X::get()`, `Y::set()`, `Z::transform()`, `Q::validate()`
- Leaf functions do not call other leaf functions.
- Prefer inline implementations to extraction.
    - Only extract if a leaf function maps to a business concern or is re-used in more than one place.

## Data contracts

- All function parameters explicitly typed/shaped.
- All functions return either:
    - Value or structured error, or
    - Result object with discriminated union semantics (ok/error).
- No hidden mutation of inputs; leaf functions do not mutate input objects.

## Error handling

- Leaf functions:
    - Either throw domain-specific errors or return Result types; be consistent across the module.
- Main:
    - Catches and decides retry, fallback, or fail.
    - Aggregates validation errors and decides whether to proceed or abort.
    - Maps technical errors to user-facing or upstream-facing errors.

## Logging and observability

- If asked for:
    - Leaf functions: log minimal, operation-scoped technical details (e.g., endpoint, duration). Do not log business decisions.
    - Main: log business milestones, decisions, branch selection, retries, and final outcomes.

## Concurrency, retries, and timeouts

- All concurrency orchestration lives in main (parallel fetches, throttling).
- Retries and backoff strategies are in main.

## Caching

- Cache key construction and freshness policy are decided in main.
- Leaf getters can accept an explicit cache interface if needed, but must not implement cache policy internally.

## Code organization and naming

- Leaf functions are first-class citizens. They must have their own file.
- Name leaf functions by with a consistent pattern using public static verbs:
    - Example naming conventions:
        - `UserName::validate()`
        - `CustomerName::validate()`
        - `LateCustomerOrders::get()`
        - `Order::store()`
    - Pattern: `BusinessConcern::action()`
- The main block is labeled `handle()`.
- Leaf functions are stored into their own directories by their action:
    - `store()`
    - `get()`
    - `validate()`
    - `transform()`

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
    - A flat set of leaf functions, each implementing exactly one of: get, set, transform, validate.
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
