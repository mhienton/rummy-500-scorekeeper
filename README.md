# Rummy 500 scorekeeper

A one-page score keeper for Rummy 500. Open it on a phone and pass it around the table.

**Play it:** https://mhienton.github.io/rummy-500-scorekeeper/

## What it does

- Score each hand by typing totals, tapping in cards, taking a photo of the cards, or saying the scores out loud
- Running totals to 500, with the winner named automatically (higher score wins if two players pass 500 in the same hand)
- Score sheet with edit and undo, dealer rotation, a "went out" marker, and stats from past games
- House rules: number cards worth 5 or face value, ace values, jokers, winning score, going-out bonus, and Matt mode

## Photo scoring

Reading cards from a photo uses Claude and needs a Claude API key from console.anthropic.com. Enter it in the page under **House rules → Photo scoring**. The key is saved only in that browser and sent only to Anthropic. Never put a key into this repository. Without a key, everything else still works.

## Notes

- Each phone keeps its own games in its browser.
- Voice entry uses the browser's speech recognition and works in Chrome and most iPhone browsers.
- The whole app is `index.html`, with no build step.
