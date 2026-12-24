# Spelling Bee Solver

Finds every answer to a Spelling Bee puzzle, the pangrams and the points, or just gives you the hints grid.

1. Go here: https://bracketdash.github.io/spelling-bee/
2. Type the seven letters into the hive, the center one first, then the others in any order. Each letter moves you on to the next cell, and Backspace goes back. You can also paste all seven at once, such as `TAILNOR`.
3. Once the hive is full, the answers appear, best first: the pangrams (words that use all seven letters) at the top, with the points each word scores. They can also be listed A to Z or longest first.
4. Rather not see the answers? Switch to **Hints** for the grid the paper prints: how many words start with each letter at each length, and how many start with each pair of letters. Type or paste the words you've found, and they come off the counts, so you can see what's left.

**Random puzzle** makes a new hive from a common seven-letter word, with no S (the real game never uses one) and a center letter that gives 20 to 60 answers. The hive, the view and the words you've found are saved in your browser.

## Words and points

An answer has 4 letters or more, uses only the hive's letters (each as often as you like), and always uses the center one. A 4-letter word scores 1 point; longer words score 1 point a letter, and a pangram scores 7 more.

Words come from the ENABLE word-game list (about 173,000 words, no names), which comes with AnnaGram. The real game leaves out obscure words, so the app lists only the common ones (those among the 46,000 most used words) as answers, and tucks the rest under "rarer words": they may or may not count. Rude words are left out, as they are in the game.

## How it works

Each word in the list is turned into a set of letters once, stored as a number with one bit for each letter. A word fits the hive when its letters are all among the hive's seven and include the center one, which takes two quick checks per word, so all 173,000 words take about a millisecond.

## Built with

[Playset](https://bracketdash.github.io/playset/) draws the page: its stylesheet, the help window and the light / dark / system switch. Its utils plugin saves the hive and shuffles the letters for a random puzzle, and [AnnaGram](https://bracketdash.github.io/anna-gram/), a word library that plugs into Playset, brings the ENABLE list and the `common` list of the most used words. All of it loads from jsDelivr, so the folder is just the page, `app.js` (the page's code), `bee.js` (the rules, the search and the hints) and `styles.css`. Open `index.html` straight from disk, or see it live.

Tests: `npm install`, then `npm test`. `tests/bee.test.js` checks the answers against the rules written out plainly over the whole word list, the points, the hints grid with words found, and random puzzles. `tests/page.test.js` checks that `index.html` asks for the newest copy of each file. Run `npm run stamp` after changing one, so nobody's browser mixes the new page with an old file it had saved.
