---
name: typed-code-review
description: Review typed-language code — Rust first, and the same principles for OCaml, Haskell, Scala, Kotlin, Swift, and strict TypeScript — for invariants pushed into the type system and other high-value practices. Use when asked to review, critique, or audit code in a statically typed language.
---

# Typed code review

Review typed-language code for one thing above all:

> **An invariant the type system could hold, but does not, is a bug waiting to be
> written.**

`rust-development` is how to *write* this code. This is how to *read* it. Reviewing
is read-only: report findings, do not edit unless asked to fix.

## The thesis: push invariants into the type system

For every invariant the code relies on, ask **where it lives**. Preference order,
strongest first:

1. **The type system** — invalid values cannot be constructed, enforced at the boundary.
2. **A validating constructor** — private representation, one way in.
3. **A runtime check on every use** — re-validated, and forgettable.
4. **A comment, a name, or a convention** — not enforced at all.

Flag anything at level 3 or 4 that could move to 1 or 2. Level 4 is the highest-value
finding: it is silent, and it *will* be violated. State the target type, not the complaint.

## Make illegal states unrepresentable

- **Sum types over flags.** `struct { addr: String, connected: bool }` is four states,
  one of which — connected, no stream — is nonsense. Model it as an enum.
- **Enums over sentinels.** `-1`, `0`, `""`, `"N/A"`, and null standing for "none" or
  "unknown" become `Option` or an explicit variant.
- **Newtypes over primitives.** IDs, units, money, percentages, always-absolute paths,
  byte counts: distinct types stop one being exchanged for another and give a single
  place to hold the invariant.
- **Non-empty and bounded collections.** A list that must never be empty should be a
  type that cannot be empty (`NonEmpty`, a first-element-plus-rest), so callers need
  no `unwrap`.
- **Phantom types and const generics** for units and sizes where they buy real safety,
  not decoration.

## Make implicit state machines explicit

A phase tracked by loose fields is a state machine nobody can see. Spot it by these
tells, then give it a type:

- several booleans that change together (`started`, `done`, `aborted`) — 2^N states
  for a handful of legal ones;
- a `String` or `u8` status compared against magic values in many places;
- fields meaningful only in some phases, held as `Option` or a sentinel and `unwrap`ped
  because "the phase says so";
- guards like `if !self.initialized { return Err(...) }` repeated across methods;
- transitions spread over many methods, each free to be forgotten or misplaced.

Make it explicit:

- **One enum, one variant per state.** Data that exists only in a phase lives in that
  variant, which deletes the parallel `Option` fields and the panics that read them.
  `struct Job { status: String, result: Option<Output>, error: Option<String> }`
  becomes `enum Job { Pending, Running(..), Done(Output), Failed(String) }`.
- **One chokepoint for legality.** A transition function
  (`fn on(&self, event: Event) -> Result<Job, InvalidTransition>`) or an
  allowed-transition table keeps "which moves are legal" in one exhaustively matched,
  single-place-tested function instead of scattered conditionals. Illegal edges return
  a typed error; they do not panic.
- **Compile-time ordering only when ordering is the invariant.** Typestate
  (`Conn<Disconnected>` vs `Conn<Connected>`, so `send` does not exist before
  `connect`) turns an illegal call order into a type error. Use it when call order is
  the contract; otherwise the runtime transition function is simpler and enough.
- **Derive state you already store.** If a phase is recoverable from other data, do not
  keep a second copy that can disagree — derive it, or make the machine the single
  source of truth.

State machines cost ceremony. Justify one when there are genuinely several legal states,
illegal transitions, or phase-dependent data; a lone boolean with one clear meaning is
not a machine.

## Parse at the boundary; pass validated types inward

- Convert untrusted bytes, strings, and JSON into domain types at the edge, once, and
  pass the refined type inward. Interior code should not re-parse.
- Express "parse, don't validate": `TryFrom`/`FromStr`/a fallible constructor returns
  the refined type, not a `bool` the caller may ignore.
- Keep the inner field private. If callers can build the type without going through
  validation, the invariant is decorative.
- **Derived `Deserialize`, `Default`, and widening `From` bypass constructors.** The
  type upholds its invariant in Rust; serde will still build an invalid one. Look for
  `#[serde(try_from = "T")]`, a private `Default`, or `TryFrom` impls. A
  `#[derive(Deserialize)] struct Percent(u8)` accepts `200`; `try_from` does not.
- Do not re-validate a value a validated type already guarantees.

## Invariants types cannot hold — encapsulate them

Some invariants are relational: "this slice is sorted", "keys are unique", "a <= b",
"weights sum to 100". No single type states them without heavy machinery. Then require:

- one validating constructor that establishes the invariant,
- a private representation,
- mutation that preserves it, or no mutation at all,
- the invariant documented on the type as a precondition others may rely on.

An invariant on a `pub` field, or reachable through `&mut`, is not an invariant.

## Escape hatches that leak invariants

Each of these is sometimes correct and each is where a type guarantee dies. Flag the
ones with no stated reason:

- `as` casts (narrowing, sign, float→int), `transmute`, raw pointers, and `unsafe`
  without a complete safety argument.
- `unwrap`, `expect`, `panic!`, direct indexing/slicing, and unchecked arithmetic on
  recoverable production paths.
- A `Default` that yields a semantically invalid value, or a `From` that widens
  without checking.
- `dyn Trait`, `Any`, `serde_json::Value`, and reflection where a typed enum belongs.
- Public fields, over-broad visibility, and `clone`/`to_string`/`.into()` that throw
  away the type's identity or hide an ownership design problem.

## Errors, totality, control flow

- `Result` for failure, `Option` for genuine absence. Define errors where callers can
  act on them; keep them typed rather than `Box<dyn Error>` in library APIs.
- Prefer total functions. Use `get`, `strip_prefix`, `split_first`, and pattern
  matching instead of indexing; `checked_*`/`saturating_*` instead of overflow.
- Require exhaustive `match`. A `_ =>` arm over a type you own silently swallows
  variants added later — call it out in security- or correctness-critical code.
- Prefer `let ... else` and early returns over nesting; make the impossible branch
  unrepresentable rather than unreachable.

## Traits, ownership, concurrency

- Traits are contracts; impls must be lawful: `Eq` consistent with `Hash`, `Ord`
  consistent with `Eq`, `PartialEq` reflexive. `Deref` is not inheritance.
- Derive traits deliberately, not mechanically. A `Clone` on a capability, or a
  `Copy` on something with identity, is a design statement worth challenging.
- Borrow instead of cloning; clone only across an ownership boundary or to take a
  snapshot. Interior mutability (`RefCell`, `Mutex`) is a claim about aliasing —
  check the claim holds.
- Concurrency invariants belong in the type system too: `Send`/`Sync` bounds, a
  `Mutex<T>` newtype that locks the data with its invariant. Two separately locked
  fields cannot share an invariant.

## Tests as executable invariants

- The strongest test of a type-level invariant is a property that the invalid value
  cannot be constructed, or a round trip: `decode(encode(x)) == x`.
- Prefer property tests over example tests for parsers, codecs, and validated types.
- A test that an invalid input is rejected proves the constructor is the only door.

## How to review

- Read the whole change set plus enough surrounding code to know what invariants are
  *supposed* to hold. Do not invent invariants the domain does not have — ask.
- Prioritize by blast radius: boundary parsing, persistence, and public API before
  internal helpers.
- For each finding give the exact location, the invariant at stake, how it can break,
  and the **smallest** type-level fix. A staged fix (add the type at the boundary now,
  thread it inward later) beats a demanded rewrite.
- A type-level fix must leave the API simpler than the runtime check it replaces. If
  it only adds generics and ceremony, keep the check and say so.
- Separate must-fix (an invalid state is reachable), should (an invariant held only by
  convention), and nitpick (style). Never bury the first in the third.
- Note briefly what is already well modeled.

## Report

Findings, most severe first:

```text
<file:line> — <severity> — <the invariant> — <how it breaks> — <smallest type-level fix>
```

`severity`: `BUG` (an invalid state is reachable today) · `LEAK` (an invariant held
only by a convention or a runtime check that a type could carry) · `NIT`.

End with what you did not review, and any invariant you could not determine from the
code alone.
