# Game Admin — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on Game Admin, the staff application behind several of the company’s games. The company keeps its commercial source code private. This reflection covers my work on publishing research to player lobbies and making card and content-pack management behave consistently across games.

**Player-facing counterpart:** [Detective Games](https://github.com/Young501/detective-games-reflection) · [Engineering work log](TICKETS.md) — [GAMEADM-01](TICKETS.md#gameadm-01), [GAMEADM-04](TICKETS.md#gameadm-04), [GAMEADM-05](TICKETS.md#gameadm-05), [GAMEADM-07](TICKETS.md#gameadm-07).

## My role

I built the staff research-management workflow, including validation, optional artwork and publication states. I contributed organisation pack selection, image upload and game-specific card tooling; I also corrected default pack selection, filtering and compatibility across different game editors.

**Stack:** React, React Router, TypeScript, Firebase, Zod and Vite.

## Design decisions

```mermaid
flowchart TD
    E[Staff editor] --> R[Research manager]
    R --> D[(Draft or published records)]
    D -->|Published for game| L[Player lobby]
    E --> C[Card editor]
    C --> M[Map editor category]
    M --> F[Filter by game and category]
    F --> P[Eligible content packs]
    C --> I[Image and card record]
```

### Separate publication from player consumption

A staff member must be able to review a draft before it becomes visible. I put editing and publishing in the staff application while the player lobby consumes the published records. This gives the business a distinct content lifecycle instead of coupling edits directly to the player experience.

### Reuse the editor, not the assumptions

A content pack groups game-specific cards. A category identifier in one editor did not always match the stored category used for pack compatibility. I corrected the mapping before filtering and kept both the game and card category in eligibility. Otherwise an empty picker could incorrectly suggest that a pack does not exist, or expose choices belonging to another game.

Shared interactions reduced duplicated UI work, but the differences between games needed to remain explicit. I also made unsupported creation states visible rather than presenting a control that could not perform its action.

### Keep list filters and totals independent

The card list and its global count answer different questions. The count once inherited the selected pack filter, so the page displayed a filtered count under its overall-total label. I separated the count query from the list filter. The editor also needed to preserve an existing card’s saved pack while using an eligible default when creating a new card.

## Outcome

The research publishing work and related player lobby integration are recorded as merged. Card and pack improvements are implementation work; production rollout is not asserted.

## Reflection

If the game catalogue grew, I would move compatibility rules into a small, explicit domain mapping shared by the relevant editors rather than letting each screen translate categories independently. I would keep game-specific differences visible instead of trying to build a generic editor that hides all product rules.

I would also treat image upload and record persistence as separate operations with a defined failure and cleanup strategy. The important design question is what happens when one succeeds and the other fails. The approach would need to preserve existing artwork during edits and distinguish unfinished uploads from media still referenced by a record.
