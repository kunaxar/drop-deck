# Drop Deck

A personal party DJ in one page. Two YouTube players (deck A and deck B), a catalogue of songs each with a saved hook window, and a sequence mode that plays only the hooks and crossfades between them.

Personal use only. No accounts, no server, no analytics, no build step. Everything you save stays in this browser on this device.

## Use

1. Open the page. Paste a YouTube link and tap **Add**.
2. Press **Play**. The song starts at its hook if it has one, otherwise from the top.
3. Tap **Mark in** at the drop, **Mark out** where the hook should leave. Drag the two handles on the bar to trim.
4. With **Hooks** selected, the app plays hook → crossfade → next hook, around the catalogue, and keeps going.

- **Full songs** plays whole tracks, still crossfading into the next one.
- **Shuffle** picks the next song at random.
- **Crossfade** sets how many seconds the two decks overlap.
- Tapping a row plays that song now; the ✕ removes it.

## How it works

- `index.html` is the whole app. YouTube IFrame API, two players, one hidden behind the other, volume ramps done in JS.
- The next song is pre-cued on the idle deck, so a handoff is a fade rather than a reload.
- Hook windows, crossfade length, mode and shuffle are saved in `localStorage` under `dropdeck.v1`.
- Songs that block embedding are flagged and skipped in the sequence.
- Audio and video come from YouTube's own player. Nothing else leaves the device.

Personal, non-commercial use. Not built to be sold or run in venues.
