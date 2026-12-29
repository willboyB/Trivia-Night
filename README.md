# Family Trivia Night (GitHub Pages version)

## Put it online
1. Create a public repository on GitHub.
2. Choose Add file, then Upload files, and upload `index.html`, `cards.json` and this file (unzipped).
3. Open Settings, then Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute or two the page shows the web address of your game.

## Update the cards
Upload a new `cards.json` over the old one. Reload the game after GitHub finishes publishing.

## cards.json
One section each for `music`, `movie` and `tv`:
- `cards`: every card. `id` is the Spotify track ID (music) or YouTube video ID (movie, tv).
- `decks`: named lists of card ids. An "All cards" deck is added automatically.
- To remove a dud for good, delete its card line. Check commas: the last item in a list has none.

Card fields: music `id,title,artist,year,genre,level` (optional `streams,note,album,singleFirst`); movie `id,title,year,speaker,cast,genre,level`; tv `id,title,year,seasons,cast,type,level`.

## For LLMs generating more cards:
Keep existing cards and decks when adding new ones. Never make up an ID: find each clip by web search. Return the full `cards.json`.

Users: upload the existing json file and have the model append it with the new request.

## What this version does not do
No AI deck generation and no syncing between devices. Scores, duds, saved decks and leaderboards stay in each browser. Answers are readable by anyone who opens `cards.json`.
