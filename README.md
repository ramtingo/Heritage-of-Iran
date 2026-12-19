# The Heritage of Persia — v10 (Hidden Trapdoor + Translation Notebook)

This update is based on the original cultural strategy game. It preserves the 31-province question bank, Connect Four-style board, AI and local Player vs Player mode, province discovery map animation, scoring and rules.

## Changes in v10

### Hidden trapdoor
- Trapdoor columns are no longer visually marked. All six columns look identical while the trapdoor is active.
- Every 3–4 complete rounds, one random non-full column secretly becomes a trapdoor for one complete round (both players' turns).
- A correct answer in that column still earns 1 Honour, but the marker falls through instead of being placed.
- The AI does not know which column is the trapdoor and can fall through it too.

### Translation Tip and Translation Notebook
- During a question, players can highlight a word or sentence in the text box, or edit the text directly.
- Players with at least 5 Honour can request an instant Persian translation. The cost is charged only if the translation succeeds.
- Players with insufficient Honour can save the selected word or sentence for the end of the match.
- At game over, the Translation Notebook lists saved items and can translate them into Persian without spending Honour.
- Saved items are kept for the current match only and are cleared when a new game starts.
- Translation uses the MyMemory service and requires an internet connection. Service availability and request limits may vary.
- Translations do not reveal the correct multiple-choice answer.

## Original features retained
- 31 provinces with 10 cultural heritage questions each (310 total).
- Player vs AI with Easy, Medium and Hard AI difficulty.
- Local Player vs Player (pass-and-play).
- Honour scoring and Connect Four-style winning condition.
- Iran map animation on correct answers, with province markers.
- Province directory, home screen and rules tab.

## Run locally
Open `index.html` in a modern browser. Translation requires internet access; the rest of the game works locally.

## Important note
The 310 cultural questions are retained from the existing prototype. This update does not claim that all question facts have been independently fact-checked.
