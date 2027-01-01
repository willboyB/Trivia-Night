# Family Trivia Night (GitHub Pages version)

## Put it online
1. Create a public repository on GitHub.
2. Choose Add file, then Upload files, and upload every file in this folder (unzipped), all in the same place.
3. Open Settings, then Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute or two the page shows the web address of your game.

## Home screen icon
`favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `manifest.json` set the site's icon. Keep them next to `index.html`. On an iPhone: Share, then Add to Home Screen. On Android: the browser menu, then Add to Home screen. A shortcut you already have keeps its old picture, so remove it and add it again.

## Look
The 90s platformer theme is all inside `index.html`: colors and letters are at the top of the file, and the pixel art is in the section named `pixel art`.

## Video game music
These are music cards with `"genre":"Video game"`. `title` is the game and `artist` is the company, so the page asks for the game and company. `track` and `performer` show after the reveal.

## Update the cards
Upload a new `cards.json` over the old one. Reload the game after GitHub finishes publishing.

## cards.json
One section each for `music`, `movie` and `tv`:
- `cards`: every card. `id` is the Spotify track ID (music) or YouTube video ID (movie, tv).
- `decks`: named lists of card ids. An "All cards" deck is added automatically.
- To remove a dud for good, delete its card line. Check commas: the last item in a list has none.

Card fields: music `id,title,artist,year,genre,level` (optional `streams,note,album,singleFirst`); movie `id,title,year,speaker,cast,genre,level`; tv `id,title,year,seasons,cast,type,level`.

Optional on a tv theme song: `spotify` (Spotify track ID). The card then opens in Spotify instead of YouTube; remove it to go back to YouTube. `spotifyCover: true` marks tracks that are cover versions. Keep `id` as the YouTube video ID. A theme song with no YouTube video can use its Spotify track ID (22 characters) as `id` instead.

## Tabs
- All Trivia, Music, Movies and TV Shows each have "Just play" and "Keep score".
- Deck Editor: pick a category, then "Request New" (writes a request to paste to Claude) or "Build from Library" (makes a deck now from `cards.json`). Your decks are listed below the settings.

## Player groups and played cards
"Playing: ..." under the tabs opens the groups. A card is marked as played for every ticked group when its answer is revealed. "Skip played cards" leaves those cards out of the Just play decks, All Trivia, Keep score and Build from Library. Build from Library can also make one deck from every unplayed card. Lists are saved in that browser only (localStorage `groups:v1`).
A share code looks like `FTN1~name~` followed by 5 letters per played card. Each 5 letters is a hash of `music:ID`, `movie:ID` or `tv:ID`. To decode it, run the `mini` function in index.html on every card in cards.json and match.

## Check clips
Deck Editor, Movies or TV Shows, then "Check clips". Watch each quote clip and keep it, set where it starts, or reject it. Choices are saved in that browser. "Copy results" makes a list to paste to Claude.
Optional on a YouTube card: `start` (seconds). The clip then opens at that point.

## Build from Library
It uses these extra details:
- music: `explicit` (true/false), `oneHit` (true/false)
- movie: `rating` (G, PG, PG-13, R)
- tv: `genre` (Sitcom, Drama, Family/kids, Animation, Sci-fi/fantasy, Crime, Reality/game), `rating` (TV-G, TV-PG, TV-14, TV-MA)

Include all of these on every new card. A movie or TV card with no rating is used only at the highest rating setting. The starting ratings and flags are estimates, so check any that matter.

## For Claude
Keep existing cards and decks when adding new ones. Never make up an ID: find each clip by web search. Return the full `cards.json`.

## What this version does not do
No AI deck generation and no syncing between devices. Scores, duds, saved decks and leaderboards stay in each browser. Answers are readable by anyone who opens `cards.json`.
