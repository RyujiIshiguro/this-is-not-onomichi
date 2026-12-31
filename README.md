# This is not Onomichi

A 2026 archive that starts from what my calendar got wrong, and then asks about yours.

**Live page:** https://ryujiishiguro.github.io/this-is-not-onomichi/

![A wide photo of the Kintai Bridge under the words "This is not Onomichi"](shots/cover.jpg)

Made for the DEV New Year Challenge, "Build Your 2026 Archive".

## What is in it

- **A guessing game.** Eight real calendar entries. Three did not go as written.
- **A chart of the year.** Calendar entries per day, with wake-ups and lunches picked out, above the messages I sent to AI assistants.
- **A place for yours.** Type one plan, or open an `.ics` file. The page picks up to eight past entries from 2026 and asks what became of them.

The page is in English and Japanese.

## Run it

Open `index.html`. There is no build step, no framework and no dependency apart from two Google Fonts.

## Your calendar file

It is read by JavaScript in your browser. The page has no server and makes no request with it. The reader handles folded lines, UTC times and cancelled events. It does not expand repeating events.

## The data

The numbers in `index.html` are daily counts only: 984 calendar entries, 6,095 messages to Gemini and 11,221 messages to Claude. The message counts cover only chats that still exist in my history. The eight entries in the game are shortened. Other people, my research and my job search are left out.

## Licence

Code: MIT, see `LICENSE`. The photos in `ph/` and `shots/` are mine and are not covered by it. Please ask before you reuse them.

Built with Claude.
