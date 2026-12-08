# Paper

A light theme like warm paper: an off-white ground, dark brown-gray ink, and muted, print-like ANSI colors.

## The file

`themes/paper.json`, the terminal's colors only:

- background `#fbf7ee`, foreground `#33302a`, selection `#e3dcc8`, cursor `#33302a`
- ANSI 0 to 7: `#33302a` `#b5392f` `#3f7a3a` `#8a6410` `#2f62b3` `#7d48a8` `#1f7279` `#6f6a5e`
- ANSI 8 to 15: `#8c8678` `#cf4a3f` `#4c8f46` `#a0761a` `#3b74cc` `#9257c0` `#29868e` `#1f1d19`

## How it should feel

- Every color is dark enough to read on the cream ground: yellow is a deep ochre, cyan a teal.
- The selection is a darker cream, never blue.
- Bright colors (8 to 15) are one step stronger, and white (15) is near black, since this is a light theme.

## Check

`git status`, `git diff` and a test run's output all read on the cream ground in daylight.
