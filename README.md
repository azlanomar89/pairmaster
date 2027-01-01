# PairMaster

Pairings, results and standings for Scrabble tournaments, in a single file that runs offline in
your web browser. PairMaster reads and writes AuPair 6.16 `.TOU` files exactly as AuPair does,
so it fits into the existing ratings workflow.

**▶ Try it now in your browser: https://azlanomar89.github.io/pairmaster/**

**📖 User guide: https://azlanomar89.github.io/pairmaster/guide.html**

## Download and run

1. Download the latest `PairMaster-x.y.zip` from the [Releases](../../releases/latest) page and unzip it,
   or download `PairMaster.html` on its own.
2. Double-click `PairMaster.html`. It opens in your browser; nothing is installed and no internet is needed.
3. Use **Google Chrome** or **Microsoft Edge** for the best experience (they let PairMaster save
   into a folder you choose). Safari and Firefox work too, but saved files go to Downloads.

Read the [user guide](https://azlanomar89.github.io/pairmaster/guide.html) (also linked from **Help** inside the app,
and included in the download as `guide.html`).

## Features

- **Draws:** Australian (Swiss, no rematches, with fresh start), Lagged Australian, King of the Hill,
  Round robin, Halves, Quarters, Chance; first-round quarters/halves/chance options.
- **Byes and designated results** handled as AuPair does; missing players and late entrants.
- **Balanced starts** (who goes first), fixed tables (`@12`, `@R`), manual re-pairing.
- **Gibsonization** for clinched prize places.
- **Same-school avoidance** (optional): tick it, give players a school or club, and the draw keeps schoolmates apart where it can.
- **Undo** for any change: a score, a designated result, a redraw, a cleared round.
- **Practice mode** for new directors: a made-up event with random scores, kept apart from the real one.
- **Event file** (`.pairmaster`) saved with every `.TOU`, keeping schools, classes and settings; automatic backup after each round.
- **Forfeits** as in WESPA Rule 2.3.6 (win by 100, unrated), a spread cap and a bye-spread setting.
- **Fast score entry:** jump to a game by table number or name, a typo guard, and a list of who is missing.
- **Share images** of standings, results and pairings for WhatsApp and Telegram, made for phones; works offline.
- **Optional ratings** (unrated players welcome), a **playoff final**, and a biggest-upset prize.
- **Several divisions**, with table numbers running on from one division to the next.
- **Standings** by wins then spread (or total score), at any earlier round.
- **Printouts:** pairings, result slips, results and standings for any round, prize list (with class, tuff luck, lucky stiff, average and day prizes), player scorecards, wall chart, round-robin schedule.
- **Projector view:** large standings for the hall screen that update as scores are entered.
- **AuPair `.TOU` files:** open and save, byte-for-byte compatible with AuPair 6.16.
- **Safe by design:** autosaves in your browser, reminds you to save a `.TOU` backup after each
  round, and checks damaged files before opening them.
- **One message per event, nothing else:** when round 1 of a new event is drawn, a box shows what it will send to its
  maker and waits for you to click Send and draw round 1: the event's title and date, the number of players and rounds, and the PairMaster version;
  the town or venue too, but only if you choose to type it.
  Player names, schools, scores and results are never sent. The page is blocked from reaching any other address, and with
  no internet the round is drawn anyway (the message goes later). The guide says more under "Is my data sent anywhere?".

## Testing

PairMaster's standings were compared with AuPair's own `touprint` program on thousands of random
tournaments and with TSH 3.340 on hundreds more, with the same results. Its draws were stress-tested
up to 500 players and 60-player, 59-round events.

## Versions

- **1.13.0**: two additions to **Import a player list**. **Late entries**: paste or open your updated list again
  and only the new names are added; players already in their division are left as they are, and the box says how
  many before you click Add. **Open a file**: the box opens an Excel workbook (`.xlsx`) or a `.csv` file directly,
  with a Sheet menu when the workbook has several sheets. The file is read on your computer only; nothing is sent.
  An old `.xls` file or a workbook with a password has to be saved as `.xlsx` or `.csv` first.
- **1.12.1**: in **Import a player list**, the row numbers in the notes are the rows of your sheet. A cell with a line
  break inside it (Alt+Enter) was counted as an extra row, so every note below it pointed one row too far down.
  The players and divisions were always read correctly; only the row numbers shown were off.
- **1.12.0**: import a player list. On the Players tab, **Import a player list** takes one list pasted from Excel or
  Google Sheets, with headings in its first row (Name, Division, Rating, School, Class, in any order; other columns
  are not used and never stored), and fills several divisions at once, creating the ones that do not exist yet.
  Before anything is added PairMaster shows where the players go and what to check: names that will be cut to 20
  characters, the same name twice in a division, rows left out. The list keeps its own order; sorting each division
  by rating is a tick box. One Undo takes the whole import back. A template is on the site
  (`samples/PLAYERS.csv`). The paste box in each division stays as it was, and the `.TOU` is written as before.
  Two more changes for large events: past 12 divisions (6 on a phone) one **Division** menu with Previous and Next
  takes the place of the row of division buttons, and Rounds & scores opens at once with several hundred players
  in a division (each game's Change opponent menu is filled when it is first used; with 999 players the tab took
  about two seconds before).
  Also fixed: a choice made for a coming draw (Draw normally at a Gibson alert, a Gibson tick, a method chosen by
  hand against the draw plan) was remembered by division number and round only, so it was silently applied to
  the same round of the next tournament opened in the same sitting. Such choices now belong to one tournament:
  open another, start a new one, or delete a division, and PairMaster asks afresh.
- **1.11.1**: a division holds up to 999 players. A `.TOU` file has three columns for an opponent's number, so from the
  1000th player the saved file was not read back as the same event. PairMaster now stops at 999, says how many names
  were not added, and asks you to put the rest in another division. Nothing else changes: the draw and the `.TOU` of
  every event up to 999 players are as before.
- **1.11.0**: PairMaster reports each event to its maker once. When round 1 of a new event is drawn a box in the page shows what
  it is about to send and waits for Send and draw round 1 (Go back closes it without drawing): the event's title and date, the number of players, the number of rounds and
  the PairMaster version, and the town or venue if the director chooses to type it (optional). Nothing else is sent (no player names, schools, classes, ratings, scores or results), and
  nothing more for that event. With no internet the round is drawn anyway and the message goes the next time
  PairMaster is open with a connection. Practice never reports; an event opened with rounds already drawn never
  reports; the event file remembers that an event was reported. An event file that carries a message agreed on
  another computer but not yet sent shows it again and asks before sending. Until now the page was blocked from every internet
  address; it is now blocked from every address except the one that receives this message. The draw is not touched
  and the `.TOU` is written as before. An event file saved by 1.11.0 still opens in 1.10.3.
  Also fixed, from a bug hunt on the `.TOU` file: a player name typed with an asterisk in front ("*Ali") was written as
  a line that a `.TOU` reads as a division, so the player and the games against them were lost when the file was read
  (by PairMaster or AuPair). A typed name now loses an asterisk at its start and PairMaster says so; such names in an
  older event file are put right on opening; a division cannot be given the name of the end-of-file line; and a line
  break inside a title or name (an event file edited by hand) no longer splits a line of the `.TOU`.
  And from a hunt for faults that could stop PairMaster itself: the question at round 1 is a box in the page, not a
  browser dialog, so it also works where a browser does not show a page's dialogs (there, round 1 could not have
  been drawn); a send that the browser refuses outright can no longer leave the screen out of date; a tournament
  still opens when its report entry is damaged or was written by a later version (the entry is dropped); and an
  autosave whose remembered division or round was out of range opens at the first division instead of being set aside.
- **1.10.3**: a playoff final that ends level on games and on playoff spread, between two finalists who were exactly level on wins and spread after the rounds, no longer has a winner picked by the order of the player list. PairMaster says the two are still level, the prize list and final results keep them as finalists, and a Decider row appears on the Playoff card: the winner of that deciding game wins the playoff (a tied one is followed by another, up to five). When one finalist did lead after the rounds, that player still wins a level playoff, and it is now the finalist who is ahead in the standings as they are, also after a score correction. The deciding game is kept in the event file only, so the .TOU is as before; an event file that holds one needs 1.10.3 or later to open.
- **1.10.2**: three fixes on printed results. Playoff final: when players are exactly level on wins and spread for a place in the final (two level on 2nd, or three level on 1st), Start a playoff now names them and asks the director to tick who plays; before, the order of the player list chose and nothing was said. Prize values: a value typed for a place that no longer has a prize (Prize places or Places in each class was lowered afterwards) is no longer printed, alone or inside a shared prize such as "RM200 + RM100 shared". Class prizes with A player takes one prize only: a class whose players all hold an overall prize keeps its line on the prize list and in the final results, marked "nobody else qualifies", where it used to disappear. The draw and the .TOU are not touched.
- **1.10.1**: on a computer screen the score table on Rounds & scores now fits its box. The Nongame menu was as wide as its longest choice, which pushed the table past the edge and broke even short names onto two lines; the two menus of each game now stay narrow and drop to a second line only when the window is narrow. Nothing changes on a phone, and nothing else changes.
- **1.10.0**: five options the TD can switch on; with none of them used, everything is as in 1.9.1. **Prize values and headings**: on Print → Prize list, type what each overall place and each class place is worth (RM2000, Trophy…) and the prize list is printed as Overall, Class prizes and Other prizes with each value beside its place; the final results show the values too. **Prizes of your own**: add a prize PairMaster cannot work out (for example Biggest Comeback), with a value and a winner picked from the players or left "to be announced". **Pairings (one line per player, A to Z)**: a third pairing sheet, in alphabetical order. **Player list**: a printout for the registration desk with number, name, rating, school, class and a box to tick. **Show class on standings and sheets**: a tick box under Classes for prizes that adds a Class column to the standings and the per-player pairing sheets. None of this changes the draw, and the `.TOU` file is written exactly as before.
- **1.9.1**: three fixes around the playoff final, found by a new random test of prizes and playoffs. All three need players exactly level on wins and spread around 2nd place. Putting the player list in another order (Sort A–Z, Sort by rating) could make PairMaster say the playoff "is not counted" although no result had changed: it now counts as long as nobody else is ahead of either finalist. After the playoff, a third player level with the finalists was listed as "2nd (tied)" or not at all depending on which finalist won: that player is now 3rd either way. While the playoff is still being played, the printed prize list shows the two as **Finalist (playoff to come)** instead of 1st and 2nd. Nothing else changes; the `.TOU` file is written as before.
- **1.9.0**: class prizes for a single field. With **Classes for prizes** ticked on the Players tab you can now set **Places in each class** (for example 3: the prize list then names 1st, 2nd and 3rd of every class beside the overall places), and choose whether **a player takes one prize only** (off unless you tick it, so by default an overall winner who is also best in the class takes both prizes). With **Ratings** ticked as well, **Classes from ratings** fills the Class column for you: give the lowest rating of each class and press **Fill classes from ratings**. Unrated players go in the "everyone else" class, any class can still be changed by hand, and the button asks before it replaces a class you typed. Classes never change the draw, Gibsonization still looks at the overall places only, and the `.TOU` file is written exactly as before. An event saved by an earlier version opens with the same prize list as before. Two fixes found while testing this version: with a playoff final started, every round then cleared and a player removed, the saved event could no longer be opened (the playoff now goes when one of its two players is removed, and otherwise keeps the same two players); and with a single prize place and a finished playoff, the printed prize list now names the playoff winner 1st, as the final results already did. The printed prize list also says "1 win" where it said "1 wins".
- **1.8.10**: two boxes now have sensible limits, after a round of random-click testing. **Total rounds** stops at 99: a far larger number, followed by the standard draw plan, made a plan millions of steps long and the autosave then stopped without saying so. **High word score** stays between 0 and 999: a negative score was written to the `.TOU`, and the whole high word was lost when that file was opened again. A file that already holds such values is corrected when it is opened. Autosave also no longer depends on Undo being able to take its copy.
- **1.8.9**: the two printed pairing sheets are set slightly smaller and tighter, so two 20-letter names and their figures fit across an A4 page on one line. Before, the sheet with one line per table broke long names onto a second line (44 players took two pages; now one), and the sheet with one line per player could run off the right edge of the page when names were made of very wide letters. Such names may now wrap instead. Nothing on screen changes, and nothing else does.
- **1.8.8**: a second pairing sheet on the Print tab, **Pairings (one line per player, by ranking)**: every player has a line of their own in ranking order, with their table and opponent beside it, so each name is on the sheet twice and a player finds their own line by their place. The sheet with one line per table is still there. Nothing else changes.
- **1.8.7**: after a review of 1.8.6. When a rematch cannot be avoided (late rounds of a small division), the Australian and
  Lagged draws now take as few as they have to, and schoolmates meet before anyone has an avoidable rematch; rounds that need
  no rematch are drawn exactly as before. **New** keeps the tournament it replaces: **Restore previous tournament** on the
  Players tab brings it back, even after the browser was closed. Opening a `.TOU` says who will come back marked missing and
  that forfeits come back as designated results. Every box and list has a name for screen readers. On a phone the draw options
  fold away while a round has scores to enter, the top bar is smaller and the keyboard shows Next. The overtime forfeit says
  when it added 100 to both scores for a score under 10. The guide says to use the downloaded file at a venue.
- **1.8.6**: a forfeit now remembers who it was against, and the scorecards, wall chart, round results, pairings and game history show it. It is kept in the `.pairmaster` event file only; the `.TOU` file is written exactly as before. Also fixed: on a narrow screen the scorecard preview ran its columns into each other (since 1.8.4); printing was not affected.
- **1.8.5**: on printed result slips and scorecards, the right-hand column's right border was cut off at the edge of the page; the two columns now stop just short of the edge.
- **1.8.4**: printouts tidied after reading each one as an A4 page. Scorecards no longer run past the right margin, and opponents' names fit on one line where there is room. Every result slip has score boxes of the same size. In the round results, names stay on one line. In the final results, a list of ten or more other places is set in two columns, so it does not run a few rows onto a second sheet.
- **1.8.3**: after a review of 1.8.2. If PairMaster is open in two tabs or windows, the one that is behind now says so and stops autosaving, so it can no longer replace newer scores with an older copy. A forfeit for overtime no longer takes an empty box as a score of 0, asks for the scores before any time penalty, and no longer says the game counts for ratings (WESPA Rule 5.3.3 does not say). On a phone, each game on the scores tab is stacked (player and box, opponent and box) instead of scrolling sideways, with the other actions behind "More". The Nongame menu is grouped by player. The bye value 100 is labelled "Malaysian Scrabble Association norm", and standings and the prize list say when byes count as a win by 100, since AuPair's printouts count 1. Opening an older event with forfeits under 100 gives a one-time notice. Score boxes and tabs are labelled for screen readers. In dark mode, the buttons on the orange Practice banner can be read.
- **1.8.2**: byes chosen as AuPair chooses them: with an odd number of players, a player who has already had a forfeit or a designated win, loss or draw (for example for an absence) is passed over for the bye, not only one who has had a bye. An AuPair .TOU file where a designated result was made from a drawn game keeps its start mark ("+") when PairMaster saves it, so AuPair's count of starts stays right. Both checked against AuPair 6.16 itself.
- **1.8.1**: WESPA Rules 5.1: a forfeit for lateness can be raised but never set below 100 (Rule 2.3.6); a new "forfeits for overtime" choice works out the scores to record for a player 10 minutes over time (Rule 5.3.3). A bye or designated win counts as a win by 1 (AuPair) or 100 (the MSA norm), chosen by the director: there is no default, and PairMaster asks before drawing the first round that gives a bye (events and AuPair files that already have byes keep their +1).
- **1.8**: game history: click a player's name in the standings to see every round on one screen (result, who started, both scores, opponent and their rank, running wins and spread, high/low/average score); click a round to go straight to that score to correct it. Looking at it never changes the event or the .TOU file. A file saved by a version before 1.7.4 with curly apostrophes in names now shows them plain as soon as it is opened, the same as the .TOU file.
- **1.7.9**: a "Check for a newer version" link next to the version number (opens the download page only when clicked); a downloaded copy reminds you, about two months after it was made, to check for a newer version, without going online; "first name + initial" on share images gives players who would look the same a few more letters (MOHD AM., MOHD AR.); a .TOU with two divisions of the same name keeps each division's schools and finished notice apart.
- **1.7.8**: fixes: two divisions can no longer have the same name; share images from divisions with similar names (U-12 and U12) no longer save over each other; a .TOU line ending in spaces (a file edited by hand) reads its names correctly.
- **1.7.7**: fix: a .TOU saved by AuPair with names containing several special characters (for example names in Chinese characters) is read correctly; before, a score could be read as part of the name.
- **1.7.6**: fixes: a high word saved by AuPair with a special character (such as é) keeps its score; opening a .TOU keeps the schools of players and divisions whose names had a special character.
- **1.7.5**: fix: a .TOU saved by AuPair with a name containing a special character (such as ’ or é) is read correctly; before, that player's first result could be misread when it was a win or a tie.
- **1.7.4**: the .TOU file is plain text, as AuPair and the ratings officer expect: curly quotes become straight, long dashes become -, accents are dropped (é becomes e). Names, titles and division names are made plain the same way as you type or paste them.
- **1.7.3**: fixes: with one prize place and a playoff final, the playoff winner is the champion (the loser is 2nd in the full standings); Undo after opening a file brings back your own event with its own file name and backup count.
- **1.7.2**: on the printed Pairings, result slips and share images, the higher-ranked player of each game is on the left (as on the Rounds tab); in round 1, the player listed first on the Players tab.
- **1.7.1**: printed Pairings list one line per table, in table order (players with a bye or not playing at the end), instead of every player in name order.
- **1.7**: total rounds and prize places are asked once when a tournament starts (and can be changed on the Players tab
  for each division); the draw plan, Gibsonization and prize list use the same numbers. When the last round is finished,
  PairMaster gives the final results: the champion, the prize places and everyone else in final order, with Read out
  (for the prize-giving), Copy as text, Share images, Print and the projector view. The Rounds tab shows "Round 5 of 13".
- **1.6.2**: saving. Save suggests a file name with the round in it, still 8 characters (for example NEWTOU04.TOU), so every
  round you save is kept and the file is safe to send for ratings. The automatic copy when a round finishes now goes only to
  "PairMaster backups" (NEWTOURN-R04) and no longer changes the files in the main folder. If that copy could not be made,
  Save makes it.
- **1.6.1**: fixes. The standard draw plan now updates itself when the total rounds or the number of players change
  (before, a plan chosen before all players were entered could allow avoidable rematches, and lowering the total rounds
  in the Gibsonization box could lose the King of the Hill rounds). Pasting "Ann Lee 1650" now reads 1650 as the rating.
  Event files with draw plan steps out of order are refused.
- **1.6**: standings show how far each player moved since the previous round (▲2 up two places, ▼1 down one, – same), on the Standings tab, the projector and printed standings.
- **1.5**: draw plan: set the method for every round at the start (or use the standard plan: Australian, then
  King of the Hill for the last rounds, with a fresh start part-way in small divisions), and PairMaster picks it each round. Also: half a win on its own now shows as ½ (not 0½).
- **1.4**: Gibson alert: before each draw PairMaster tells you if anyone has clinched (even with Gibsonization set
  to Off), who they would play, and lets you choose to Gibsonize them that round or draw normally.
- **1.3.3**: a long mistyped rating (such as 1650.5 or 16500) is now caught instead of being cut to 4 digits, and
  adding a player with a mistyped rating asks you to fix it instead of adding them as unrated.
- **1.3.2**: a mistyped rating (for example 1650.5) now keeps the player's previous rating instead of clearing it.
- **1.3.1**: the projector view shows the playoff final: the score while it is played, then the result and who wins
  the title, under the title on every page.
- **1.3**: share images for WhatsApp/Telegram, made for phones, with privacy options and a text version (all offline);
  optional ratings (unrated players fully supported) with sort-by-rating and a biggest-upset prize; optional
  best-of-3/5 playoff final; Gibsonization option for missing players who may return; clearer save-folder button;
  the cursor now stays in place when a screen updates.
- **1.2.1**: Gibsonization fix: when too few players are out of the prizes, Gibsonized players now play each other
  (as TSH does) instead of meeting a player still racing for a prize; in an odd field the next Gibsonized player
  now gets the highest-ranked non-contender.
- **1.2**: practice mode for new directors; `.pairmaster` event file and automatic backup after each round;
  forfeits (WESPA Rule 2.3.6) with spread cap and bye-spread settings; jump to a game, typo guard and who-is-missing list;
  class prizes, tuff luck, lucky stiff, highest average and day prizes; result slips; projector view; 1st–2nd counts in
  standings; schools kept apart only in chosen rounds; forfeit codes from other software read and kept correctly.
- **1.1**: optionally avoid pairing players from the same school or club; Undo; prize list printout; print pairings and
  standings for any earlier round; a plain warning when AuPair has garbled a player who needed an opponent;
  Help opens the online guide when `guide.html` isn't next to `PairMaster.html`.
- **1.0.1**: `.TOU` files now match AuPair 6.16 exactly in every case found by round trips through AuPair itself:
  a player left without an opponent in a division of 10+ players, opponents numbered 100+, and byes.
- **1.0**: first public release.

## Licence

MIT. See [LICENSE](LICENSE). Free to use, copy and share.

Written by Mohamad Azlan Omar.

PairMaster is an independent program. It is not affiliated with or endorsed by the authors of
AuPair or TSH; those names belong to their respective owners.
