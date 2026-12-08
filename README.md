# Dav's Team Picker

A one-page tool for splitting a group of players into two sides for a kickabout.

1. Tap names in the player list to select who's playing. To add players, type or paste names (commas or new lines) and press **Add**. Names already in the list get selected, and new ones are added and selected. **Edit squad** removes names, and offers **Revert to test names** and **Delete all** (tap twice to confirm). The starting list is in `players.js`.
2. Press **Make teams** to split them at random.
3. Adjust the sides:
   - Drag a player by the grip (the six dots) to move them to the other side, to a different spot, or to the subs bench.
   - Tap one player, then another, to swap the two.
   - **Juggle** makes new random sides. **Undo** steps back.
   - Tap a side's name (or its pencil) to rename it.
   - **Rate** (on the player list) marks players green for high, white for average or unrated, amber for low. Ratings show as dots and a tally per side, are kept in your browser only, and never appear in the shared text. The eye button hides them.
4. Press **Share**, choose who picked the teams, then **Copy** and paste into the group chat. Names are shuffled within each side, so the order gives nothing away about who was picked first. Team names come out bold in WhatsApp and the picker's name is added at the end.

## Welcome and FAQ

A welcome screen shows on a first visit (tap the title to see it again). The **FAQ** button at the top right has a quick guide, how it works, and a shareable link. Closing either shrinks it into the FAQ button.

## Look and hidden extras

The app opens in a dark "terminal" look; **Light mode** at the foot of the page switches to the light look (remembered per browser). Both looks live in `theme.css`, loaded after the base styles; light mode is the `html.light` block at its end.

Once any player is rated, the Teams screen shows a balance slide saying which side looks stronger on your own ratings (high +2, above +1, average 0, below −1, low −2). It hides with the ratings and is never shared.

Rate mode also has **Clear ratings** (tap twice to confirm), which wipes all ratings in that browser. In Rate mode, the Levels 3 / 5 buttons (or tapping the key) switch between 3 levels (high, average, low) and 5 (adding above and below average). Going back to 3, anyone above average becomes high and anyone below becomes low.

## How it works

It's a static page with no build step, framework or server: `index.html` holds the app and `players.js` holds the starting list. Names stay in the browser that's using it: the player list, selection and sides are saved in that browser's local storage, so a reload keeps them, and nothing is sent anywhere. The starting list is part of the page, so anyone who opens it can see those names. The only outside request is for the Inter font from Google Fonts.

## Hosting on GitHub Pages

In the repo, go to **Settings → Pages**, set the source to **Deploy from a branch**, then pick `main` and `/ (root)`. The site will appear at `https://<user>.github.io/<repo>/`.

## Changing the starting list

Edit `players.js`. Each name goes in quotes followed by a comma, and `PRESELECT` sets how many names from the top of the list are ticked on a first visit. Anyone who has used the app before keeps their own saved list until they tap **Edit squad → Revert to test names**.
