# Target Damage Integration

**Draw Steel 1.1 only.** On Draw Steel 1.2, the system puts a section for each target in the chat message with its own apply buttons, so leave Target Damage off there. Death Tracker works with those sections itself; see [On Draw Steel 1.2](#on-draw-steel-12).

On Draw Steel 1.1, Death Tracker works alongside **Draw Steel: Target Damage**, which applies an ability's damage from a message in chat. It is recommended rather than required.

## Death and Undo

When applied damage kills a target, Death Tracker processes the death as usual. Undoing that damage from the target's box also revives the token, restoring it exactly as it was rather than leaving a defeated token with its stamina back.

By default only the Director can undo a death this way. **Players Can Undo Deaths Their Owned Actors Caused** hands the undo button to players as well.

Other modules can undo a death the same way, through the services on the [Module API](Module-API#undoing-a-death) page.

## On the Message

- A target that has died drops out of the message, so the rows left are the ones still in the fight.
- An undo button that would bring someone back says who, and hovering it shows where they fell.
- The Director gets a footer on the message to settle waiting deaths now, or to release a death picker another user is holding.

## On Draw Steel 1.2

- Undoing damage that killed a creature, with the undo button beside the system's apply button, also revives it. Who can press that undo follows [Draw Steel: CTLib](https://github.com/TheGenieOfTheCode/draw-steel-ctlib/wiki/Apply-and-Undo), and as on 1.1, a player can undo damage on a defeated target only with **Players Can Undo Deaths Their Owned Actors Caused** on.
- Damage applied to a minion in a squad from its section is reported to Death Tracker, so the minions that were hit are the ones that die.
- While a death picker is open, the system's apply damage buttons are locked, the same as Target Damage's on 1.1.

## Related Pages

- [Death Notifications](Death-Notifications)
- [Settings Reference](Settings-Reference)
