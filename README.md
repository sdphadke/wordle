# Wordle Solver

Enter the guesses you have already played and the colours Wordle gave back. The
solver shows every word still in play and ranks which guess narrows the field
fastest.

**Live:** https://sdphadke.github.io/wordle/

## How to use it

1. Type a five-letter word. It lands in the next open row.
2. Click each tile to cycle it gray → yellow → green until the row matches what
   Wordle showed you.
3. The field on the right shrinks to the words that are still possible, and the
   list on the left ranks the best next guesses.

Use the pencil beside a row to jump back and retype it. Arrow keys move between
rows; Backspace deletes; Enter starts the next row.

**Rating** is out of 10. It measures how evenly a guess splits the words still
in play — a 10.0 means every remaining word would come back with a different
tile pattern, so one more guess settles it. The dot beside a word means it could
itself be the answer.

**Hard mode** limits the suggestions to guesses that reuse every green and
yellow you have been shown, matching the NYT rule. It starts off.

## Running it locally

The page reads the word list at runtime, which browsers block over `file://`,
so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 8123
```

Then open `http://localhost:8123`.

## What is in here

- `index.html` — the whole app. No build step, no dependencies.
- `nyt-wordle-allowed-guesses-2026-03-06.txt` — the 14,855 guesses NYT accepts,
  fetched at load.

## Notes

The word list is the full set of *allowed guesses*, not the smaller set of words
that are ever chosen as answers. That makes the field larger than a purist
solver's and lets obscure entries appear as candidates, but it never rules out a
real answer, and it means any word Wordle accepts can be entered as a guess.
