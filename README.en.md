[日本語](README.md)

# Don't Push The Button

A browser-only game with a single button that you must not push. No server involved.

**Play here: https://kurimob-cmd.github.io/DontPushTheButton/** (source: [index.html](index.html))

## How to play

1. Do not push the button
2. Every press changes what the button says to you
3. Past 40 presses the button starts running away, at 50 you reach "the end", and fake buttons appear along the way
4. How many presses is the real end? Push and find out. Your count and title are saved in the browser, so you can continue later
5. Toggle Japanese / English with the button in the top-right corner

## How it works

- A single `index.html`. State (count, lifetime total, title, language) lives in localStorage
- Sound effects are generated with WebAudio (no audio files)

Related apps: [CalcMaster](https://github.com/kurimob-cmd/CalcMaster) (arithmetic practice) / [KanjiMaster](https://github.com/kurimob-cmd/KanjiMaster) (kanji reading practice)
- When a new version is available, an update notice appears at the bottom of the page. Tap "Update" to switch to the latest version.
