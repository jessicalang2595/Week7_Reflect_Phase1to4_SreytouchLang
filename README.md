# Contribution 3: `Extract conversation WebSocket event interpretation`

**Contribution Number:** 3  
**Student:** Sreytouch Lang (Jessica)  
**Issue:** [OpenHands/OpenHands#15061](https://github.com/OpenHands/OpenHands/issues/15061)  
**Status:** Phase I Complete

> **Claimability note (as of July 21, 2026):** Issue `#15061` is **open**, assigned to **`jessicalang2595`**, and I did not find a linked open pull request from another contributor in the public issue timeline when I reviewed it. My public interest comment is on the issue, and a maintainer assigned it to me on **July 6, 2026**.

**Phase I checklist completed:** posted a substantive introduction comment on the issue, verified that my public fork exists under my GitHub account, reviewed the main frontend WebSocket files named in the issue, confirmed the project is active with usable setup docs, and completed this Contribution README with a concrete Phase II plan.

---

## Submission Evidence

- **Selected issue:** [OpenHands/OpenHands#15061 — "Architecture: extract conversation WebSocket event interpreter"](https://github.com/OpenHands/OpenHands/issues/15061)
- **My issue comment:** [jessicalang2595 comment on #15061](https://github.com/OpenHands/OpenHands/issues/15061#issuecomment-4897639237)
- **Maintainer assignment comment:** [assignment confirmation on July 6, 2026](https://github.com/OpenHands/OpenHands/issues/15061#issuecomment-4898477874)
- **My fork:** [jessicalang2595/OpenHands](https://github.com/jessicalang2595/OpenHands)
- **Week 7 submission repo:** [Week7_Reflect_Phase1to4_SreytouchLang](https://github.com/jessicalang2595/Week7_Reflect_Phase1to4_SreytouchLang)
- **Project docs reviewed:** [OpenHands README](https://github.com/OpenHands/OpenHands/blob/main/README.md) and [OpenHands CONTRIBUTING.md](https://github.com/OpenHands/OpenHands/blob/main/CONTRIBUTING.md)

---

## Why I Chose This Issue

I chose this issue because it lines up closely with my strongest frontend debugging skills: React, TypeScript, event-driven control flow, and testability work around large context providers. The issue is not about adding a brand-new visible feature; it is about creating a cleaner seam around complex event interpretation, which is the kind of refactor that improves reliability and makes future behavior changes safer.

**Skill match:** this work lives in WebSocket event handling, provider logic, test structure, and side-effect orchestration. Those are areas where I am comfortable reading dense existing code, tracing behavior across stores and services, and isolating logic into smaller units.

**Learning goal:** I want to get better at extracting pure interpreters and effect models from large React providers. That is valuable because it makes event semantics easier to test without mounting a whole provider stack.

**Understanding:** I understand why this issue matters. When one provider owns transport, parsing, store updates, browser/terminal effects, cache invalidation, and error banners all in one place, small behavior changes become harder to test and reason about. Breaking that into a pure interpreter plus thin adapters makes future maintenance safer.

---

## Understanding the Issue

### Problem Summary (2–4 sentences)

The OpenHands conversation WebSocket provider currently mixes transport concerns with event interpretation and side effects inside one very large React context implementation. It parses message frames, classifies events, updates multiple stores, handles planning-file behavior, invalidates cache, and surfaces error banners in the same provider flow. That matters because the event semantics are expensive to test when they only exist behind a full provider mount, and duplicated handler logic makes regressions easier to introduce. I chose this issue because it is a strong match for frontend architecture work I enjoy and because the benefits of a pure interpreter are concrete and testable.

### Expected Behavior (after the refactor)

- Event interpretation should live in a pure, framework-free module that can be unit-tested directly.
- The provider should act as a thin transport adapter that parses frames, invokes the interpreter, and applies effects.
- Main and planning WebSocket message paths should share the same interpretation logic rather than duplicating large handler bodies.
- Existing user-visible behavior should remain the same after the refactor.

### Current Behavior

1. `frontend/src/contexts/conversation-websocket-context.tsx` owns transport, parsing, store writes, cache invalidation, optimistic cleanup, browser/terminal side effects, and error handling.
2. The provider has separate large message handlers for main and planning connections, which creates duplication in event parsing and side-effect application.
3. The most realistic test surface today lives in coarse provider-mounted tests, which makes small semantic changes more expensive to verify.
4. The lack of a pure interpreter seam means behavior is coupled tightly to React context, stores, and service wiring.

### Affected Components (specific files/modules likely involved)

- `frontend/src/contexts/conversation-websocket-context.tsx`
- `frontend/__tests__/conversation-websocket-handler.test.tsx`
- a new interpreter/effects module extracted from the provider
- `frontend/src/hooks/mutation/conversation-mutation-utils.ts` only as needed at adapter call sites

### Why This Issue Is Appropriately Scoped

OpenHands is an active project with recent repository activity within the last week as of **July 21, 2026**, plus public setup and contribution documentation. This issue is scoped to a known provider implementation and a narrow architectural goal: extract interpretation logic into a pure module and reduce duplication between main and planning message paths.

### Concrete Acceptance Criteria — what "fixed" looks like

1. A pure conversation-event interpreter exists and can be tested without mounting the provider.
2. `conversation-websocket-context.tsx` shrinks into a thinner transport-and-adapter layer.
3. Main and planning message flows share the same interpretation logic instead of duplicating large handlers.
4. Targeted unit tests cover emitted effects for representative event sequences.
5. Existing user-visible conversation behavior remains unchanged after the refactor.

---

## Reproduction Process

### Environment Setup

For Phase I, I focused on understanding the issue and scoping the code path rather than claiming implementation before the design is confirmed. I reviewed the issue thread, the current provider and test files on `main`, and the repository README and CONTRIBUTING docs.

OpenHands documents a setup path that uses:

- Docker
- Python 3.12
- Node.js 22+
- Poetry 1.8+
- the repository README and CONTRIBUTING workflow for local setup and tests

### Steps to Confirm the Refactor Target

1. Open `frontend/src/contexts/conversation-websocket-context.tsx` on current `main`.
2. Trace how incoming WebSocket frames are parsed and routed for the main and planning connections.
3. Identify which side effects are mixed into those handlers, such as store mutations, terminal output, planning-file updates, cache invalidation, and error banners.
4. Review `frontend/__tests__/conversation-websocket-handler.test.tsx` to see how much setup is currently required to exercise those semantics.

### Findings

The issue is real and still valuable. The provider remains large, the interpretation logic remains coupled to side effects and store wiring, and the duplicated main/planning message handling makes the refactor target concrete rather than speculative. That makes this a good Phase I issue because the architectural cleanup is bounded and has a clear testability payoff.

---

## Solution Approach

### Analysis

This is an architecture and testability problem more than a user-interface bug. The main problem is that message semantics and framework-side effects live together in a large provider instead of being separated by a pure decision layer.

### Proposed Solution

Extract a pure interpreter with a shape like `(event, context) => Effect[]`, then make the provider responsible only for transport, parsing, and applying those effects through existing stores and services. Use connection role as a parameter so main and planning handlers can share the same interpretation core.

### Implementation Plan (UMPIRE, adapted)

**Understand:** the provider should move from "do everything here" to "interpret here, apply effects at the edge."

**Match:** reuse the existing provider tests as a behavioral reference, but move event semantics into smaller interpreter tests rather than inventing a new behavior model from scratch.

**Plan:**
1. Confirm the interpreter shape with maintainers because the issue is labeled `Needs Design`.
2. Identify the duplicated responsibilities shared by the main and planning handlers.
3. Extract a framework-free interpreter plus a small effect union.
4. Keep the provider as a thin adapter that applies effects through existing stores, services, and cache helpers.
5. Add focused unit tests built from representative event sequences.

**Implement:** Phase II will narrow the first extraction boundary and document the highest-value event cases to cover first.

**Review:** verify that the interpreter is pure, the provider is simpler, and no user-visible behavior changed.

**Evaluate:** run targeted tests against the interpreter and smoke-test the provider wiring afterward.

---

## Testing Strategy

### Unit Tests

- [ ] Interpreter returns the expected effect list for representative incoming event types
- [ ] Main and planning message paths share the same interpretation logic where appropriate
- [ ] Error conditions emit the expected banner or failure effects
- [ ] Terminal, planning-file, and optimistic-message cases are covered with targeted inputs

### Integration Tests

- [ ] The provider still handles frame transport and effect application correctly after the extraction
- [ ] Existing provider-mounted tests remain valid for smoke coverage

### Manual Testing

Exercise a conversation flow after the refactor and confirm that ordinary message handling, planning updates, and visible error behavior still match the current app behavior.

---

## Pull Request

**PR Link:** To be added in Phase IV.

**Planned PR summary:** extract a pure conversation-event interpreter from the large WebSocket provider, reduce duplicated handler logic, and add focused unit tests for the emitted effects.

**Maintainer Feedback:** the issue already includes a maintainer assignment response; any design guidance during implementation will be recorded here in later phases.

**Status:** Phase I complete, ready for Phase II investigation and design confirmation.

---

## Learnings & Reflections

### Technical Skills Gained

This issue already pushed me to think more concretely about how to separate event semantics from React context wiring. I also got more practice identifying where duplicated handler logic is a good extraction signal rather than just a code-style complaint.

### Challenges Overcome

The main Phase I challenge was avoiding a stale or invalid issue choice. I resolved that by checking for a real public comment from my account, a maintainer assignment response, a public fork, and a current code path that still matches the issue description before treating it as a valid contribution target.

### What I'd Do Differently Next Time

I would capture the first-pass event/effect model earlier in my notes so the Phase II plan starts from a more explicit interpreter boundary. I would also verify issue timeline details immediately before submission every time, because open-source issue state can change quickly.
