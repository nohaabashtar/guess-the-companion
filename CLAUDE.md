# Guess Who (صحابي)

Bilingual (Arabic/English) guessing game. Each card tells one clue about a Companion of the Prophet ﷺ plus a hint; the player types or says the name, gets feedback, and sees a results screen at the end.

## Run it
Single static file, no build step. Open `index.html`, or serve it: `python3 -m http.server 8000`.
Microphone and speech APIs need `https://` or `localhost`.

## Current state
- 52 cards (26 Companions × 2: a short clue card and a story card), shuffled each game. Data lives in the `PEOPLE` array inside `index.html` (copy in `data/people.json`, editable list in `data/questions.xlsx`).
- Card shape: `{ar, en, arA[], enA[], hint:{ar,en}, sAr, sEn}`. `sAr`/`sEn` = the clue sentence, `arA`/`enA` = accepted answers.
- Answer matching: `nAr()` / `nEn()` normalise (diacritics, alef/ya/ta marbuta variants, honorifics, ibn/bin/al, doubled letters), then `isCorrect()` compares to the name and aliases in both languages. أبي/أبا count as أبو. One-letter typos (added, missing, changed or swapped letter) are accepted for answers of 4+ letters, but only if the typo isn't also within one letter of a different Companion (a Companion's own second card doesn't count) (`closeness()` / `dist()`).
- Home page (`#home`) lists the games: Companions · الصحابي (free, playable), قصص الأنبياء and الحيوان في القرآن (shown as locked, 🔒, no content or payment yet). `showHome()` / `showGame()` switch views; `[data-home]` buttons go back.
- UI: two-row horizontal grid of small pastel tiles (polka-dot front). Tapping a tile opens a larger card in an overlay ("stage") that flips to show the clue, hint, name box and mic button. Results screen lists every card with the player's answer.
- Design decisions made with the owner: pastel palette (per-card hue in `HUES`), polka-dot card fronts, no story numbers, front says only "Flip the card · اقلب البطاقة", hint hidden behind a "Hint · تلميح" button (tap to reveal), no "العربية" label above the Arabic clue, smaller cards.

## Web app notes
- Live app: https://guess-who-muslim.netlify.app/ (Netlify, linked to the GitHub repo `nohaabashtar/guess-who-muslim`; every push to `main` redeploys automatically, no build command, publish dir = repo root).
- Backup copy on GitHub Pages: https://nohaabashtar.github.io/guess-who-muslim/ (also built from `main`).
- To ship a change: edit `index.html`, commit, push to `main`.
- Voice input uses the browser Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) set to Arabic (`ar-SA`); the عربي/EN toggle and the help line under the mic were removed at the owner's request. Works in Chrome, Edge, Safari; not Firefox.
- Game progress is saved in `localStorage` (`gtc-state-v1`), so a refresh keeps the board.
- Fonts come from Google Fonts; self-host them if the app must work offline.

## Suggested next steps
- Split into `index.html`, `styles.css`, `app.js`, `data/people.json` (load with `fetch`).
- Add PWA files: `manifest.webmanifest`, icons, a service worker.
- Option: deal 10–15 random cards per game instead of all 26.
- Save progress/score history in `localStorage`.
- Content review: clues, hints and answers were written from general knowledge and have NOT been checked against hadith or sira sources. Have a qualified person review before public release.
