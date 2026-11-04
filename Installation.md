# First Time Setup

## Requirements

Death Tracker requires **Draw Steel: CTLib** 2.0.0 or newer, **socketlib** 1.1.3 or newer and **libWrapper** 1.12.0 or newer, and Foundry offers to install all three alongside it. CTLib holds the code the Combat Tools family of modules shares, socketlib lets players' actions reach the Director's client, and libWrapper lets Death Tracker step into squad damage and defeated tokens.

It runs on Draw Steel 1.1 and Draw Steel 1.2.

**[Draw Steel: Target Damage](Target-Damage-Integration)** is recommended on Draw Steel 1.1 only. Leave it off on Draw Steel 1.2, which has its own apply buttons for each target. **Draw Steel: Combat Tools** is recommended but not needed.

## Settings

Once the module is enabled in your world, open **Settings > Module Settings > Draw Steel: Death Tracker**. Everything that handles a death is on by default. The death marker, the Director's picking options and the cleanup choices start off, so those are the ones worth a look. The full list is in the [Settings Reference](Settings-Reference).

## Macros

Death Tracker's macros are in its compendium: **Power Word: Kill**, **Raise Dead** and **Revive All**. Drag the ones you want onto your hotbar. See the [Macro Reference](Macro-Reference).

## Notes

- Death handling requires the Director to be logged in to run.
- Death Tracker only handles tokens that are part of an active combat.
