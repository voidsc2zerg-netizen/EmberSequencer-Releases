# EmberSequencer (ESQ)

**A rotation sequencer for World of Warcraft Forever.**

EmberSequencer lets you place a series of abilities on a single key and work through them one key press at a time, with a clear interface designed to be easy to use.

> **Status:** Test version. See [Known limitations](#known-limitations).

## Features

- **One key, one sequence** – each key press performs one step of your sequence.
- **Optional "advance only on success" mode** – when you turn it on, the sequence moves on only when the ability has actually succeeded.
- **AI-assisted setup** – create or improve a sequence with an AI assistant of your choice: copy the request, paste it into the AI, paste the answer back into ESQ.
- **Extra abilities** – put situational abilities on their own keys without moving the sequence forward.
- **Key conflict checks** – ESQ tells you when a key is already in use and asks before taking it over.
- **Channel protection, pet attack, pause and restart options** for finer control.
- **Sequence versions and favorites** to keep your setups organised.
- **Languages:** German and English.

## You stay in control

ESQ does not play for you. Nothing happens without your key press. The addon does not send data anywhere; the AI step is a manual copy and paste done by you.

## Requirements

- World of Warcraft Forever (Interface 16001)
- Not intended for Retail

## Installation

Download the ZIP file from the **Releases** page (not "Source code").

The ZIP contains two addon folders:

- `EmberSequence` – the sequencer (required)
- `EmberSequence_Analyzer` – an optional dungeon analysis module; it needs `EmberSequence` in the same version

Close the game, extract the ZIP and copy the addon folders into the `Interface\AddOns` folder of your WoW Forever installation.

## Known limitations

- Tested in game only with a low-level Warlock. Other classes are untested.
- The English translation is still incomplete.
- ESQ still lets you assign Alt, Ctrl or Shift on their own, but they have no effect in game. Use them together with another key. This will be fixed in the next update.

## Feedback

Please report problems through the Issues page. Include your class, level, the ESQ version (shown by `/esq status`) and, if possible, a screenshot.

## License

Copyright (c) 2026 voidsc2zerg. All rights reserved.

You may download and use this addon for personal play. Copying, modifying or redistributing it or its code requires prior written permission. See [LICENSE](LICENSE).

---

*EmberSequencer is a fan-made addon and is not affiliated with or endorsed by Blizzard Entertainment.*
