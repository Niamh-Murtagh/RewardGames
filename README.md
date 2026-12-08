# Reward Games

A set of quick, NYT-style word games for the Reward team, themed around pay, benefits, P&C and Primark (Penneys). It is a single `index.html` file with no dependencies, so it runs anywhere and is easy to host on GitHub Pages.

## The games

| Tab | What it is | How it's scored |
|---|---|---|
| **Wordle** | Guess the P&C word of the day in six tries. The word changes daily. | Fewest guesses wins. A "Practice" button gives extra words, but practice games aren't saved. |
| **Connections** | Sort 16 terms into four hidden groups. You have four mistakes. | Fastest solve wins. Mistakes are recorded too. |
| **Mini** | A 5×5 mini crossword with P&C and retail clues. | Fastest solve wins. Using **Reveal** means no time score. |
| **Obscure** | Three rounds of 30 seconds. Name as many answers as you can for a theme. The rarer the answer, the more points it scores. | Highest total over three rounds wins. |
| **Scores** | Leaderboards for each game. | Tap a name to see their answers. |

Obscure accepts alternative wordings, plurals and small typos, so "gender pay gap reports" counts as "Gender pay gap reporting". Each person appears on a leaderboard once, with their best result.

## Quick start

1. Download or clone this repo.
2. Open `index.html` in a browser. It works straight away.

Until you connect a database (see below), scores are saved only in the player's own browser.

## Publishing on GitHub Pages

1. Put `index.html` and this `README.md` in a GitHub repository, with `index.html` in the root.
2. Go to **Settings → Pages**.
3. Set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After a minute or two, your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Setting up the shared leaderboard

GitHub Pages can't store data, so the leaderboard uses a free Firebase Realtime Database. The page talks to it directly, so no extra libraries are needed.

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com). You can skip Google Analytics.
2. Go to **Build → Realtime Database → Create database** and start in **locked mode**.
3. On the **Rules** tab, paste the rules below and click **Publish**:

```json
{
  "rules": {
    "scores": {
      "$game": {
        ".read": true,
        "$id": {
          ".write": "!data.exists()",
          ".validate": "newData.hasChildren(['name','score','ts']) && newData.child('name').isString() && newData.child('name').val().length<=20 && newData.child('score').isNumber() && newData.child('score').val()<=2000"
        }
      }
    }
  }
}
```

These rules let anyone read scores and add new ones, but nobody can edit or delete an existing entry from the page. Scores must have a name of 20 characters or fewer and be 2,000 or less.

4. Copy the database URL from the **Data** tab. It looks like `https://your-project-default-rtdb.europe-west1.firebasedatabase.app`.
5. In `index.html`, find this line near the top of the script and paste your URL between the quotes:

```js
const BACKEND={url:""};
```

6. Commit and push. The Scores tab will now show everyone's results.

### Checking it works

- Open `<your database URL>/scores/mini.json` in a browser. You should see `null` before any scores exist. "Permission denied" means the rules haven't been published.
- Finish a game, save a score under a test name, and check it appears in the Scores tab and in the Firebase **Data** tab.
- You can delete test entries from the Firebase console.

## Editing the content

Everything you'll want to change is in the script in `index.html`. Look for the `LEADERBOARD` and `CONTENT` comment blocks.

- **`WORDLE_WORDS`**: a list of five-letter words in capitals. The daily word is picked by date, so adding or removing words changes which word appears on which day. Any five letters are accepted as a guess, with no dictionary check.
- **`CONNECTIONS`**: four groups, each with a name and four words. Words are shown in capitals.
- **`CROSSWORD`**: a 5×5 `grid` (use `#` for a black square) plus `across` and `down` clues keyed by clue number. The letters must interlock correctly, and the numbers follow standard crossword numbering from top left.
- **`OBSCURE`**: the themes for the Obscure game. Each answer looks like this:

```js
["Department target", 85, ["team target bonus", "team bonus"]]
//  accepted name      points (1-100)   other wordings that also count
```

Points run from 1 (everyone says it) to 100 (almost nobody does). Answers worth 60 or more are highlighted as rare finds. Each game picks three themes at random from the list. To make a theme appear every time, move it to the start of the list and adjust `oNew()`.

If you change the Connections or Mini puzzles, old times on the leaderboard won't be fair to compare. To start with a clean board, change the game name in the `saveScore("connections", ...)` or `saveScore("mini", ...)` call and the matching `lbGame` button name in the Scores section.

## Things to know

- **Not tamper-proof.** The database URL is visible in the page, so a technical user could add a fake score. The rules limit how high a score can go, but it's designed for a friendly team game, not a prize competition.
- **Public by default.** GitHub Pages sites are public to anyone with the link unless your organisation uses a private Pages setup. Anyone with the link could see the game and the leaderboard.
- **Names are stored.** Names and Obscure answers are saved in a Firebase database. Check this fits your company's data policy, and consider asking people to use nicknames.
- **One daily Wordle score per device.** The Wordle score is saved once per day per browser. Clearing browser data lets someone save again.
- **Time cap.** Times are capped at 33 minutes 19 seconds (1,999 seconds) to stay within the database rules.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| "Couldn't reach the leaderboard" when saving | Rules not published, or the database URL is wrong. Check the URL test above. |
| "Couldn't load the leaderboard right now" | Same causes. Open the browser console (F12) for the exact error. |
| Scores appear only on one device | `BACKEND.url` is empty, so scores are saved locally. |
| A typed answer isn't accepted in Obscure | Add it to that answer's list of accepted wordings. |

## Files

- `index.html`: the whole site (HTML, CSS and JavaScript).
- `README.md`: this file.
