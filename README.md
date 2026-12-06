# Game Admin — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on Game Admin, the staff application behind several of the company’s games. The company keeps its commercial source code private. This reflection covers my work on publishing research to player lobbies and making card and content-pack management behave consistently across games.

[Engineering tickets](TICKETS.md)

## My Contributions

- Built the staff research-management workflow, including validation, optional artwork and draft and published states.
- Updated organisation pack selection and extended game-specific card management, including an image upload component.
- Added pack display and filtering in the Trait Detective card editor and reused the eligible pack when opening a creation form.
- Corrected cross-game creation by matching both the game and the stored card category. Added an expansion-pack update path and made unavailable creation states explicit.

## Overview

Game Admin was a staff application for managing resources and content across several game experiences. My contributions covered research publication, organisation pack selection and tooling for game-specific cards and images.

## Business Challenge

The team needed a staff workflow for publishing player-facing links and maintaining cards across distinct games. When editors moved between games, available pack options needed to reflect the new context.

## Tech Stack

React, React Router, TypeScript, Firebase, Zod and Vite.

## System Architecture

```mermaid
flowchart LR
    E[Staff editor] --> R[Research manager] --> F[Research records and artwork]
    F --> L[Player lobby reads published items]
    E --> C[Game-specific card editor] --> P[Cards, packs and images]
```

## Engineering Decisions

I put publishing into the staff application and kept player access in the relevant game. Research entries carried a game and a publication state. The card tools reused common interaction patterns while preserving the categories and pack choices required by each game.

## Technical Challenges

Updating several editors made shared components useful and exposed assumptions about which game or pack was selected. I corrected the affected creation and filtering paths and used an explicit disabled state for creation options outside the available feature set.

## Outcomes

**Merged.** Staff could maintain and publish research entries, and the Trait Detective lobby integrated published resources.

**Implemented.** Authored changes cover card filtering, default pack selection, cross-game category matching and expansion-pack editing. Rollout of the individual editor changes is unverified.

## Reflection

- **Codify what each editor can list and create.** I would use two games with overlapping categories to check that eligible packs match both the game and the stored category. A second test would verify that filtering changes the list and its pagination while the global total and an existing card’s saved pack stay intact.
- **Specify failure handling across records and images.** A title edit should keep the current image. If an upload succeeds but the record write fails, the orphan should be identifiable for cleanup. I would test these failure points and retryable deletion, then verify that only eligible published entries reach the player lobby.
