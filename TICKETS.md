# Engineering tickets · Game Admin

[Project reflection](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

Game Admin owns staff editing and publication. Trait Detective consumes published research in the lobby.

## Start here — selected engineering decisions

- [GAMEADM-01 — Publish research resources from the staff console](#gameadm-01)
- [GAMEADM-04 — Keep card creation in the selected game and pack](#gameadm-04)
- [GAMEADM-05 — Expose pack assignment and filtering in the Trait Detective card editor](#gameadm-05)
- [GAMEADM-07 — Map editor card categories onto pack compatibility](#gameadm-07)

---

<a name="gameadm-01"></a>

## GAMEADM-01 · Publish research resources from the staff console

**Merged**

**Problem**

Staff needed to create and update game research material while choosing when players could see it.

**My contribution / approach**

I implemented a research manager with a validated title and link, optional artwork, game and organisation association, priority and publication state. Saving a draft allows staff to review an entry independently of player visibility.

**Acceptance criteria**

- A staff editor can create and reopen a synthetic draft. The corresponding game view only receives published material.
- Publishing the eligible item makes it discoverable in the player lobby with the configured title, image and link.
- A missing required attribute or invalid link yields validation feedback without publishing.

**Evidence and scope**

The staff research change merged, alongside a separately merged player-side integration in Trait Detective.

<a name="gameadm-02"></a>

## GAMEADM-02 · Select content packs for an organisation

**Merged**

**Problem**

Staff configuring an organisation needed to associate it with packs while staying in the correct game context.

**My contribution / approach**

I changed organisation pack selection in Game Admin to handle the relevant pack choices. That configuration workflow remained distinct from creating an individual card inside a specific game.

**Acceptance criteria**

- Select an eligible pack for a synthetic organisation, save the record and reopen it to confirm the selection persists.
- Switch game context and confirm the displayed pack choices correspond to that game’s configuration.
- Existing selections remain readable when reviewing a previously configured organisation.

**Evidence and scope**

The organisation settings change is recorded in an authored commit. The replay defines the review checks.

<a name="gameadm-03"></a>

## GAMEADM-03 · Add image upload and card tooling for additional games

**Implemented**

**Problem**

Game coverage grew beyond the existing card editor. Staff needed consistent image handling and familiar editing controls for different card categories.

**My contribution / approach**

I built an image upload component and added card forms, managers, tables and pack filtering for additional game types. I used common interaction patterns with game-specific card categories and service behaviour.

**Acceptance criteria**

- In a supported synthetic game, create or edit an eligible card and attach an example image.
- Reopen the card and confirm the expected image and attributes are displayed.
- Changing from one game’s card editor to another shows that game’s categories and available operations.

**Evidence and scope**

The authored cross-game editor and image upload commit records the work. Its history notes limited initial testing. The scenarios here define a review matrix.

<a name="gameadm-04"></a>

## GAMEADM-04 · Keep card creation in the selected game and pack

**Implemented**

**Problem**

A pack choice from one editor could affect card creation in a different game. Some card types also presented creation controls for operations that were unavailable.

**My contribution / approach**

I corrected the game-specific pack creation paths and made unavailable creation controls explicit. I reviewed them in the affected game editors so the current game, eligible pack and card action were clear together.

**Acceptance criteria**

- Switch among synthetic editor contexts and create an eligible card. Verify it is associated with the intended game and pack.
- Filtering by pack in one game does not result in an unrelated pack being carried into another game’s form.
- An unavailable card-creation action is visibly disabled and does not submit.

**Evidence and scope**

The follow-up authored commit records pack and creation-control changes. Full rollout and cross-game regression coverage remain unconfirmed.

<a name="gameadm-05"></a>

## GAMEADM-05 · Expose pack assignment and filtering in the Trait Detective card editor

**Merged**

**Problem**

Editors viewing Trait Detective cards needed to tell which pack each card belonged to and use the current pack when adding another card.

**My contribution / approach**

I added pack data to the card form and table, introduced a pack filter and carried the active eligible pack into creation. That linked browsing and creation in the single-game editor before the tooling was extended to other games.

**Acceptance criteria**

- Filter synthetic cards by one pack and confirm the table limits records accordingly.
- Create a card from the filtered view and verify the eligible pack is preselected.
- Open a card from another pack directly and confirm the form reflects its stored pack.

**Evidence and scope**

The authored Trait Detective editor commit contains the selector, table and service changes.

<a name="gameadm-06"></a>

## GAMEADM-06 · Edit an expansion pack and keep its card operations game-scoped

**Implemented**

**Problem**

Changing a pack or acting on its cards requires the staff tool to resolve the right game and schema rather than treating packs as global labels.

**My contribution / approach**

I added a validated update path for expansion-pack metadata and updated pack-aware card service behaviour. The service uses the pack’s own game context when resolving game-specific operations. Errors stay visible to the editor.

**Acceptance criteria**

- Update a synthetic pack and reopen it to confirm the saved metadata.
- An invalid edit leaves the previous pack metadata in place and shows an error.
- Operate on a pack in one game and verify cards associated with another game are unaffected.

**Evidence and scope**

Authored pack-dialog and service changes provide implementation evidence. Wider release is unconfirmed.

<a name="gameadm-07"></a>

## GAMEADM-07 · Map editor card categories onto pack compatibility

**Implemented**

**Problem**

Two game editors used UI category identifiers that did not match the stored pack schema. An apparently empty pack picker could therefore be the result of a category mismatch.

**My contribution / approach**

I mapped editor card types to the stored categories before filtering, and required the pack’s game to match the current editor. This kept both the game and supported card type part of eligibility.

**Acceptance criteria**

- A supported Quest Detective category finds an eligible pack even when the editor’s internal label differs.
- A pack from a different game does not become eligible just because it supports a similarly named card type.
- A pack restricted to other categories stays out of the picker.

**Evidence and scope**

The authored fixes add category mapping and game filtering.
