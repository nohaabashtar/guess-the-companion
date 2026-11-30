# Guess Who · صحابي

A bilingual (Arabic/English) card game: flip a card, read the clue, and guess the Companion of the Prophet ﷺ by typing or saying the name.

## Play
**https://guess-the-companion.netlify.app/**

Works on phone and desktop. Voice input works in Chrome, Edge and Safari (not Firefox).

## Hosting
- **Netlify** (main link): connected to this GitHub repo. Every push to `main` redeploys automatically in about a minute. No build command, publish directory is the repo root.
- **GitHub Pages** (backup copy): https://nohaabashtar.github.io/guess-the-companion/, also rebuilt from `main`.

## Make a change
1. Edit `index.html` (all the game code and the card data live in this one file).
2. Commit and push to `main`.
3. Netlify updates the live site on its own.

To try it locally, open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and go to http://localhost:8000.

## Files
- `index.html`: the whole game (styles, script, and the `PEOPLE` card list).
- `data/questions.xlsx`: editable list of the questions and answers (also `data/people.json`).
- `CLAUDE.md`: project notes and next steps.
