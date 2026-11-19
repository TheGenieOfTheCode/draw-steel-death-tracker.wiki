# Death Notifications

When an NPC or object token reaches 0 stamina, Death Tracker takes over from the system's default behavior and handles the defeat entirely.

## What Happens on Defeat

1. The defeated condition and overlay are applied.
2. The token stays on the battlefield and in the combat tracker, marked defeated. It keeps its squad and captaincy, and never gets a turn.
3. A skull tile appears beneath the token (if the Death Marker setting is enabled).
4. The token's Stamina bar is hidden.
5. A chat message is posted with an **Undo** button.

Multiple deaths within 200ms are batched into a single chat message with one shared Undo button.

> **Visual coming soon**

## Undo

Clicking **Undo** in the chat message reverses the defeat fully:

- Stamina is restored.
- The defeated condition and overlay are removed.
- The token is no longer marked defeated in the combat tracker, and gets back the activations it had left.
- The Stamina bar is restored.
- The skull tile is removed.

Hovering over the Undo button highlights the token's pre-death position on the canvas as a reminder of where it was.

## Hiding Defeated Tokens

The **Hide Defeated Tokens** button in the token controls hides defeated tokens from the map, from the combat tracker, and from the Draw Steel Combat Tracker's dock if you use it. It only changes your own view; everyone chooses for themselves.

A defeated creature stays shown while it carries an active effect with the `draw-steel-death-tracker.keepVisible` flag, for modules whose creatures still matter after they fall. The map updates as soon as such an effect is added or removed.

## Minion Deaths

When a minion squad takes enough damage to drop one or more minions:

- Death Tracker calculates how many minions should die based on the squad's remaining stamina.
- Each minion is defeated individually using the same per-token process above.
- The squad's stamina is corrected to reflect the deaths.
- A defeated minion takes no squad damage, so damage aimed at one can't defeat a minion that is still standing.

When a minion dies outside the squad's Stamina pool, through [Power Word: Kill](Power-Word-Kill) or by deleting its token, the pool drops to what the minions still standing can hold, if it was above that. A squad of four minions with 5 Stamina each and a pool of 17 that loses one to Power Word: Kill keeps 15, what three minions can hold. This needs **Clean Up Orphaned Combat Tracker Entries**, which is on by default.

## The Death Picker

While a death picker is open, the apply damage buttons are locked, so nothing lands before the deaths are settled. If the picker is still open after 15 seconds, the Director is whispered a chat message with two buttons: **Settle Deaths Now** stops waiting for the rest of the damage and settles the squad's deaths now, and **Release the Death Picker** closes any open death picker and unlocks damage for everyone.

## Dying Escalation

For NPCs using the Dying condition (rather than instant defeat), Death Tracker automatically escalates Dying 1 to Dying 2 to Dead per Draw Steel rules, skipping the manual steps.

## Condition and Effect Cleanup

When a token dies:

- If you use Draw Steel: Combat Tools, any **Frightened** or **Taunted** conditions that listed the dying token as their source are automatically removed from all other tokens.
- The Health Estimate module (if installed) will correctly show "Dead" on the defeated token.

## Settings

| Setting | What It Does |
|---|---|
| Alternative Minion Defeat UI | Replace the system's defeat dialog with Death Tracker's |
| Show Death Marker | Show a skull tile under defeated tokens |
| Death Marker Icon | File path for the skull tile image (with live preview) |
| Clear Defeated Tokens at Combat End | Clear the fallen off the map when the encounter ends |
| Clean Up Orphaned Combat Tracker Entries | Remove combat entries for deleted tokens and actors automatically |

The full list is in the [Settings Reference](Settings-Reference).

## Notes

- Death Tracker only handles tokens that are part of an active combat. Tokens outside combat are handled by the system normally.
- Retainers and Draw Steel 1.2 companions are excluded from death animations and are treated like heroes: at 0 Stamina they go Dying, as the system rules.
