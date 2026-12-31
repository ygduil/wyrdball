# WYRDBALL

A free, fan-made wizard sports league that plays itself. Ten towns, fifty wizards and a game every hour.

Forked from BITBALL, which also inspired the skills, speeches, matching familiars and Draft Night.

Made by fans, set in the world of [Forgotten Runes Wizard's Cult](https://www.forgottenrunes.com). Not an official product, and non-commercial. The 50 wizard portraits and names, and the item artwork from the Forgotten Runes Athenaeum, belong to Forgotten Runes Wizard's Cult and are not covered by any license on this code.

## Put it online

1. Make a new public repository on GitHub.
2. Choose **Add file > Upload files** and upload everything in this folder. `index.html` must sit at the top level, not inside another folder.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. After a minute or two, the Pages settings show the link to share.

5. Set the start: open `index.html` in GitHub's editor, search for `const LAUNCH`, and change the date if you need to. Season 1 starts then, and the page counts down until it does. Don't change it once people are watching, or the league starts over. Moving it to a different day of the week also moves which seasons have a draft, so the files in `history` would need making again. The page still works without them, only slower on a first visit later in the year.
6. For a picture when the link is shared in Discord, open `index.html` in GitHub's editor, find `content="preview.png"` and put your full link in front, like `content="https://yourname.github.io/wyrdball/preview.png"`.

Nothing needs running after that. The league keeps itself going.

The `history` folder holds save points for the next two years, so new visitors load quickly. They are packed so nobody reads a result by accident, and made by the same code as the league. If you change the rules, delete the folder or make a new set.

## Schedule

- A season starts every day at 12:00 UTC: nine hourly rounds, the semifinals and the championship. Games in a round kick off one after another and last 20 minutes.
- Trades happen after the championship. Every Wednesday has Draft Night in place of trades, starting around 23:00 UTC (6 PM in New York in winter, 7 PM in summer). It stays on Wednesday whichever day you launch, as long as Season 1 starts at 12:00 UTC.

Everyone sees the same league, on the web server's clock. Results are worked out on each device, so someone who digs into the code can still look ahead. Please keep it to yourself if you do.
