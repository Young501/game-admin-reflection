# Engineering tickets · Game Admin

[Project reflection](README.md)

**Record type** · Retrospectively documented engineering work. The ticket identifiers were created for this portfolio. Delivery labels reflect the available evidence. Acceptance criteria describe expected results for a synthetic replay unless the verification notes record a historical result.

Game Admin owns staff editing and publication. Trait Detective consumes published research in the lobby.

## GAMEADM-01 · Publish research resources from the staff console

**Merged · Deployment unverified**

**Problem**

Staff needed to create and update game research material while choosing when players could see it.

**My contribution and design decision**

I implemented a research manager with a validated title and link, optional artwork, game and organisation association, priority and publication state. Saving a draft allows staff to review an entry independently of player visibility.

**Acceptance criteria**

- A staff editor can create and reopen a synthetic draft. The corresponding game view only receives published material.
- Publishing the eligible item makes it discoverable in the player lobby with the configured title, image and link.
- A missing required attribute or invalid link yields validation feedback without publishing.

**Verification and status**

The staff research change merged, alongside a separately merged player-side integration in Trait Detective.

## GAMEADM-02 · Select content packs for an organisation

**Merged · Deployment unverified**

**Problem**

Staff configuring an organisation needed to associate it with packs while staying in the correct game context.

**My contribution and design decision**

I changed organisation pack selection in Game Admin to handle the relevant pack choices. That configuration workflow remained distinct from creating an individual card inside a specific game.

**Acceptance criteria**

- Select an eligible pack for a synthetic organisation, save the record and reopen it to confirm the selection persists.
- Switch game context and confirm the displayed pack choices correspond to that game’s configuration.
- Existing selections remain readable when reviewing a previously configured organisation.

**Verification and status**

The organisation settings change is recorded in an authored commit. The replay defines the review checks.

## GAMEADM-03 · Add image upload and card tooling for additional games

**Implemented · Deployment unverified**

**Problem**

Game coverage grew beyond the existing card editor. Staff needed consistent image handling and familiar editing controls for different card categories.

**My contribution and design decision**

I built an image upload component and added card forms, managers, tables and pack filtering for additional game types. I used common interaction patterns with game-specific card categories and service behaviour.

**Acceptance criteria**

- In a supported synthetic game, create or edit an eligible card and attach an example image.
- Reopen the card and confirm the expected image and attributes are displayed.
- Changing from one game’s card editor to another shows that game’s categories and available operations.

**Verification and status**

The authored cross-game editor and image upload commit records the work. Its history notes limited initial testing. The scenarios here define a review matrix.

## GAMEADM-04 · Keep card creation in the selected game and pack

**Implemented · Deployment unverified**

**Problem**

A pack choice from one editor could affect card creation in a different game. Some card types also presented creation controls for operations that were unavailable.

**My contribution and design decision**

I corrected the game-specific pack creation paths and made unavailable creation controls explicit. I reviewed them in the affected game editors so the current game, eligible pack and card action were clear together.

**Acceptance criteria**

- Switch among synthetic editor contexts and create an eligible card. Verify it is associated with the intended game and pack.
- Filtering by pack in one game does not result in an unrelated pack being carried into another game’s form.
- An unavailable card-creation action is visibly disabled and does not submit.

**Verification and status**

The follow-up authored commit records pack and creation-control changes. Full rollout and cross-game regression coverage remain unconfirmed.

## GAMEADM-05 · Expose pack assignment and filtering in the Trait Detective card editor

**Merged · Deployment unverified**

**Problem**

Editors viewing Trait Detective cards needed to tell which pack each card belonged to and use the current pack when adding another card.

**My contribution and design decision**

I added pack data to the card form and table, introduced a pack filter and carried the active eligible pack into creation. That linked browsing and creation in the single-game editor before the tooling was extended to other games.

**Acceptance criteria**

- Filter synthetic cards by one pack and confirm the table limits records accordingly.
- Create a card from the filtered view and verify the eligible pack is preselected.
- Open a card from another pack directly and confirm the form reflects its stored pack.

**Verification and status**

The authored Trait Detective editor commit contains the selector, table and service changes.

## GAMEADM-06 · Edit an expansion pack and keep its card operations game-scoped

**Implemented · Deployment unverified**

**Problem**

Changing a pack or acting on its cards requires the staff tool to resolve the right game and schema rather than treating packs as global labels.

**My contribution and design decision**

I added a validated update path for expansion-pack metadata and updated pack-aware card service behaviour. The service uses the pack’s own game context when resolving game-specific operations. Errors stay visible to the editor.

**Acceptance criteria**

- Update a synthetic pack and reopen it to confirm the saved metadata.
- An invalid edit leaves the previous pack metadata in place and shows an error.
- Operate on a pack in one game and verify cards associated with another game are unaffected.

**Verification and status**

Authored pack-dialog and service changes provide implementation evidence. Wider release is unconfirmed.

## GAMEADM-07 · Map editor card categories onto pack compatibility

**Implemented · Deployment unverified**

**Problem**

Two game editors used UI category identifiers that did not match the stored pack schema. An apparently empty pack picker could therefore be the result of a category mismatch.

**My contribution and design decision**

I mapped editor card types to the stored categories before filtering, and required the pack’s game to match the current editor. This kept both the game and supported card type part of eligibility.

**Acceptance criteria**

- A supported Quest Detective category finds an eligible pack even when the editor’s internal label differs.
- A pack from a different game does not become eligible just because it supports a similarly named card type.
- A pack restricted to other categories stays out of the picker.

**Verification and status**

The authored fixes to the two newer game editors explicitly add category mapping and game filtering.
