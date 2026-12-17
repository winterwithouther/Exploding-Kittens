# Exploding Kittens — Roblox Requirements

Status: Draft v0.1 | Target: private, non-commercial Roblox experience

## Scope and design decisions

- Preserve original base-game mechanics; introduce exclusive cards with unique abilities through an extensible rules engine.
- Base game is the initial ruleset; custom cards are enabled through configurable deck presets. Their exact abilities and balance remain to be designed.
- Proposed: 2–5 players, 3D tables with private 2D hands, desktop first with mobile support before final completion, server-authoritative Luau, Rojo and Git.
- Private play is the intended deployment; no public launch, monetization or ranked matchmaking required. Private use does not itself grant rights to third-party assets.
- Exact edition, deck counts, optional combinations, timing policies and presentation remain provisional until agreed and documented.

## Functional requirements (FR)

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| FR-01 | Card registry and deck engine | Configurable card definitions, unique instance IDs, deck presets, shuffle, draw, discard, insertion and hand transfers; no duplicated or lost cards. | MVP |
| FR-02 | Match setup | Validate player count, deal edition-correct starting hands and Defuses, insert player-count-minus-one explosive cards, shuffle and select first player. | MVP |
| FR-03 | Turn management | Allow legal card plays before drawing; drawing normally ends one turn; track outstanding turns, turn order, skips, attacks, elimination and victory. | MVP |
| FR-04 | Original card effects | Implement Exploding Kitten, Defuse, Attack, Skip, Nope, Favor, Shuffle, See the Future and standard Cat Cards according to chosen base rules. | MVP |
| FR-05 | Defuse and elimination | Drawing an explosive triggers private reinsertion choice if a Defuse is available; otherwise eliminate player. Resolve timeout and cleanup without exposing insertion position. | MVP |
| FR-06 | Reactions and combinations | Support eligible out-of-turn Nope and counter-Nope chains; enforce selected edition's combo rules and non-cancellable actions. | MVP |
| FR-07 | Exclusive cards | Register original cards with declared targets, timing, cancellation eligibility, effect handlers and tests; enable/disable via presets without altering base rules. | Core extension |
| FR-08 | Multiplayer networking | Validate requests against server-side state, ownership, turn and pending action; deliver public snapshots and player-specific private updates; reject stale/duplicate requests. | MVP |
| FR-09 | Lobby and table lifecycle | Join/leave seats, ready up, countdown, start, finish, cleanup and rematch; isolate independent tables. | Alpha |
| FR-10 | Gameplay UI | Private hand, card inspection/selection, draw/play controls, opponent counts, deck/discard display, turn indicator, timer, targeting, reaction and reinsertion prompts, event log and results. | MVP |
| FR-11 | AFK/disconnect handling | Apply documented timeout and departure policies at every pending state; no stalled matches; resolve winner or cancellation appropriately. | MVP |
| FR-12 | Spectating | Eliminated players can observe public match state without seeing private hands or acting. | Alpha |
| FR-13 | 3D environment | Lobby, tables, seats, camera transitions, card models and clear visual representation of public actions. | Alpha |
| FR-14 | Art and audio | Card faces/backs, deal/draw/play animations, cartoon explosions, Defuse/victory effects, sound and optional music. | Alpha |
| FR-15 | Tutorial and settings | Card reference, onboarding, sound controls, reduced motion and readable feedback. | Alpha |
| FR-16 | Persistence | Versioned player statistics/settings; robust load/save; no current-match persistence initially. | Optional |
| FR-17 | Progression and cosmetics | Optional XP, levels, earned currency, card backs, effects and cosmetic inventory; no paid gameplay advantage. | Optional |
| FR-18 | Diagnostics | Structured match/action/error logs and basic balancing metrics; avoid logging secrets unnecessarily. | MVP |
| FR-19 | Private deployment | Configure private access for authorized testers/friends and verify permissions before playtesting. | Final |

## Non-functional requirements (NFR)

| ID | Requirement | Acceptance criteria |
|---|---|---|
| NFR-01 | Security | Server owns all authoritative state; validate remote payloads, permissions, state revisions and rate limits. |
| NFR-02 | Information privacy | Never replicate full deck order or opponents' hands; future-card reveals and reinsertion choices go only to entitled players. |
| NFR-03 | Fairness | Server-controlled unbiased shuffle; seeded RNG available in tests; same rules apply to all players. |
| NFR-04 | Reliability | AFK, disconnect, invalid actions and simultaneous reactions do not leave matches stuck. |
| NFR-05 | Performance | Target 30+ FPS on supported devices; profile client UI and server workload; no needless per-frame networking. |
| NFR-06 | Responsiveness | Prompt local feedback; server acknowledgements/rejections and snapshot recovery prevent UI divergence. |
| NFR-07 | Isolation | Multiple table matches cannot access or mutate each other's state. |
| NFR-08 | Maintainability | Typed Luau where practical; modular rules, networking, UI and persistence; documented interfaces. |
| NFR-09 | Extensibility | Add exclusive cards using registry/effect interfaces without rewriting core turn engine; new timing primitives require explicit design and tests. |
| NFR-10 | Testability | Pure rules modules, injected RNG/clock, unit tests, randomized invariant tests and multi-client Studio integration tests. |
| NFR-11 | Compatibility | Desktop keyboard/mouse initially; mobile touch and responsive layout before final completion. |
| NFR-12 | Accessibility | Readable text, non-color-only indicators, reduced motion and audio controls. |
| NFR-13 | Data integrity | If persistence is enabled, version records, handle failures safely and make reward processing idempotent. |
| NFR-14 | Observability | Log meaningful state transitions, rejected requests and exceptions with match identifiers. |
| NFR-15 | Development workflow | Rojo-managed source, Git versioning, documented setup, Studio verification and scoped Conventional Commits. |

## Architecture baseline

- Server: match/table lifecycle, card/deck/hand operations, turn engine, effect resolver, reaction handling, remote validation and optional persistence.
- Client: UI controllers, input, camera, rendering and animations; no authoritative game logic.
- Shared: public types, card metadata, protocol definitions and utilities; no hidden match state.
- Match states: Waiting, Countdown, Setup, Playing, ResolvingAction, ReactionWindow, AwaitingChoice, DefuseRequired, Finished, Cancelled, Cleanup.
- Serialize authoritative actions per match; track action and state revisions; keep pending decisions explicit.

## Open decisions

Exact original edition and optional combinations; exclusive card designs; reaction/turn time limits; timeout and disconnect policies; first-player policy; visual style; persistence and cosmetics scope; final game name. These are not finalized by this document.
