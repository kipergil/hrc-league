# Hertford League 2026/27 — data reference

Everything needed to keep `index.html` accurate: where the fixture data comes
from, how match dates are derived, which night each club plays, and the exact
steps for adding a new line-up sheet.

The calendar is a single self-contained file. All data lives in two arrays near
the top of the `<script>` block in `index.html` — there is no build step and no
external data fetch at runtime.

---

## 1. Adding player line-ups

This is the common job: the club issues a fixture sheet with player allocations
and they need to go into the calendar.

### League matches

Find the fixture in the `matches` array and add a `players` key. Nothing else
changes — the date and opponent are already correct.

```js
{ team:"HRC D", date:"2026-09-30", ha:"Home", opponent:"Furneux Pelham",
  players:["Tony Martin","Steve Hooker","Jake Skull"] },
```

- **Names are stored in full**, Title Case: `Derek Balding`, `Jackie Turner`.
  Sheets arrive in all caps (HRC B, HRC D), as initials (HRC C) or as a grid
  (HRC A) — convert all of them to this form. Surnames come from the club's own
  page (§2).
- **This is what keeps the roster unambiguous.** It is a single global list, so
  bare first names would merge two people into one filter entry. The club really
  does have two Johns — Barnes (HRC C) and Chamberlain (HRC A) — two Nashes, two
  Skulls, and two Martins: Tony and Manuel, both HRC D.
- **Spell each player identically everywhere.** The roster is built by collecting
  distinct names across all fixtures, so a typo silently creates a new player.
- **Omit `players` entirely** when no line-up is published. Don't use `[]` — an
  empty array reads as "a line-up was published naming nobody", and the fixture
  would then be hidden from every player filter.
- **A partial line-up is fine, and says so on the page.** Every fixture and cup
  tie is played three a side (`TEAM_SIZE`), so a `players` list shorter than
  that gets a dashed `+n needed` chip at the end of its row — `gapChip()`, used
  by both the league and cup branches of `renderMonths()`. Store what the sheet
  actually names rather than padding or withholding it: the gap then reads at a
  glance, including in print, where the dash is what survives the black-and-white
  forcing. A fixture with no `players` key at all is untouched by this; it keeps
  the existing "Line-up not announced yet" note.

### Cup rounds

Cup rounds are one shared row applying to all four HRC teams, so line-ups are
keyed by team:

Several teams can name a line-up for the same round. The first Divisional round
already carries two:

```js
{ date:"2026-09-14", cupType:"Divisional",
  lineups:{ "HRC C":["Jackie Turner","John Barnes","Dave Cocks"],
            "HRC D":["Tony Martin","Jake Skull","Manuel Martin"] } },
```

With one team in view the chips stand alone; across all teams each list is
labelled with the team it belongs to, so several can sit on the one row without
ambiguity.

Omit `lineups` when nobody is assigned — the round then shows "Applies to all
HRC teams" and stays visible to everyone.

#### Confirmed cup nights

`date` is the Monday the cup week commences. When the league confirms the actual
night for a team, add it to an optional `dates` map keyed the same way:

```js
{ date:"2026-10-12", cupType:"Divisional",
  lineups:{ "HRC A":["Neil Skull","Sandy Nash","Paul Jones"],
            "HRC B":["Gideon Alao","Sunil Trakru","Mustafa Kipergil"],
            "HRC D":["Manuel Martin","Jake Skull","Steve Hooker"] },
  dates:{ "HRC A":"2026-10-14", "HRC B":"2026-10-14" } },
```

The row moves to the confirmed night only when *every* line-up in view is
confirmed and they all agree. So HRC A's and HRC B's filters put this round on
Wed 14 Oct; the all-teams view keeps it on Mon 12 Oct, because HRC D has no
confirmed night, and labels each list — "HRC A · Wed, 14 Oct". The calendar
export splits the round into one entry per distinct night,
and drops the "week commencing" caveat from the confirmed ones.

#### The draw

A third optional map, `ties`, records who a team has been drawn against and
whether they're at home. Three maps, all keyed by team, all optional, each
answering one question: `lineups` who plays, `dates` when, `ties` against whom
and where.

```js
{ date:"2026-11-09", cupType:"Divisional",
  lineups:{ "HRC A":["Derek Balding","Sandy Nash","Paul Jones"] },
  dates:{ "HRC A":"2026-11-11" },
  ties:{ "HRC A":{ ha:"Home", opponent:"Grundy Park A" } } },
```

A tie makes the round concrete enough to treat as a fixture, so with that one
team in view the row gains everything a league row has — the matchup as its
heading, a Home/Away badge beside the cup one, the start time, and a map pin —
and its calendar entry becomes timed and located rather than all-day. The venue
follows the same rule as a league fixture: `ha:"Home"` means Bushby Hall,
otherwise the opponent's club supplies the hall and the start time.

A draw that hasn't settled which of a club's sides you face names no single
team, so `clubOf()` has nothing to resolve. Add `club` to say whose hall it is
anyway, and the pin and start time survive the uncertainty:

```js
ties:{ "HRC B":{ ha:"Away", opponent:"St. Andrews A or B", club:"St. Andrews" } },
```

Without a tie nothing changes: the round stays all-day and venue-less, because
there is genuinely nowhere to point at yet.

Across all teams the row keeps the cup heading and each line-up's label carries
its own draw — "HRC A · home v Grundy Park A".

### What the filters then do

| Fixture state | With a player filter on |
|---|---|
| Names the player | Shown, highlighted, their chip picked out |
| Names a line-up without them | Hidden — they aren't playing |
| No line-up published | **Shown**, marked "Line-up not announced yet" |
| Cup round, no line-up for their team | Shown, "Applies to all HRC teams" |

The third row is deliberate: an unallocated fixture isn't a fixture without that
player, it's one nobody has been picked for yet.

### The date window

On top of the team and player filters, the list hides anything played more than
`PAST_GRACE_DAYS` (7) ago, and a toggle above the list brings it back. The
toggle is remembered in `localStorage` under `hrc-teams-show-past`, alongside
the team and player keys.

Two layers, kept separate because the counts need them apart:

| | What it is | Used by |
|---|---|---|
| `leagueMatchesInScope()` / `cupRoundsInScope()` | team + player filters only | the summary's season counts, `pastCount()` |
| `visibleLeagueMatches()` / `visibleCupRounds()` | the above, minus the date window | the list, the print sheet, the `.ics` |

Consequences worth knowing when editing:

- **The summary quotes season totals, not visible ones.** "Named in 3 league
  matches" should not drop to 2 because one has been played. The hidden count is
  appended as a separate clause instead.
- **The roster never shrinks.** `allPlayers()` and `availablePlayers()` read the
  raw arrays, so a player whose only fixtures are in the past stays in the
  dropdown.
- **A cup round is judged on its confirmed night**, via `cupRowDate()`, not the
  week-commencing Monday.
- **A month emptied by the window is dropped entirely**, rather than rendered as
  "0 fixtures" — they are hidden, not absent, and the toggle accounts for them.
  A month genuinely empty for the current filter still says "No fixtures this
  month".
- **Print and the calendar export follow the window**, as they follow every other
  filter. The print header adds "earlier fixtures omitted" so a pinned sheet
  doesn't read as though the season started late.
- **Late in the season every month can fall behind the cutoff.** `renderMonths()`
  then prints "Every fixture in this view has already been played" rather than
  leaving a blank page.

---

## 2. Current rosters

Taken from the line-ups presently in the data.

| Team | Players | Source |
|---|---|---|
| HRC A | Chris Wade, Derek Balding, Kai Drake, Neil Skull, Paul Jones, Sandy Nash | team availability grid (first half) + the team's schedule of 14 Dec 2026 (second half), plus the captain's later changes |
| HRC B | Abdul Olagboyega, Anuj Patel, Gideon Alao, Mustafa Kipergil, Rai Liiv, Sunil Trakru | allocation sheet rev. 10 Sep 2026 (first half) + schedule of 8 Dec 2026 (second half) — the only team allocated for the whole season |
| HRC C | Dave Cocks, Dudu Souleiman, Faith Frankel, Jackie Turner, John Barnes, Mike Roberts | captain's Division One sheet, first half only |
| HRC D | Cathy Parsons, Jake Skull, Jo Swain, Manuel Martin, Steve Hooker, Tony Martin, Yunus Totan | HL 26-27 Version 1, first half only, plus the captain's later changes |

### Surnames

Surnames come from the club's own page,
[`Clubz.asp?Club=HRC`](http://hertsttl.org.uk/Clubz.asp?Club=HRC), which lists
every registered player by team. Two things to know when reading it:

- **Registration is not selection.** The page groups players by the team they
  registered with, and its own note says players "play up (or down)". Gideon Alao
  and Mustafa Kipergil are registered HRC C but appear in HRC B's line-ups; Faith
  Frankel is registered HRC D but plays HRC C; Jake Skull is registered HRC C but
  plays HRC D. Take the surname from the page, the team from the line-up sheet.
  A player can also appear for two teams in the same season: **John Barnes**
  plays HRC C in the league but was named for HRC A's 6 Jan Handicap Cup tie, so
  he shows in both teams' player filters. That is correct, not a duplicate.
- **It is not exhaustive, and it lags.** Kai Drake's surname came from HRC A's
  own grid and Tony Martin's from the club direct, before either appeared on the
  page, and Abdul Olagboyega's (HRC B, added 10 Sep 2026) likewise — he is not
  registered on it yet. Every other player is now stored with a full name.
- **Re-read the page when a name is missing.** Its "last updated" stamp is
  unreliable — it still read 23 Aug 2026 on 10 Sep, by which time Kai Drake,
  Jake Skull, Tony Martin and Manuel Martin had all appeared, and several
  players had moved to the team they actually play for. It also yielded **Yunus
  Totan**, who first appears in an HRC D line-up on 7 Oct, and **Manuel
  Martin**, who had been stored as a bare first name until then.
- **One name disagreed between sources, and has since dropped out.** The page
  registers him as *Andy* Nash; HRC A's grid called him *Andrew* Nash. His only
  fixture was 28 Oct, and the captain has replaced him with Paul Jones, so no
  HRC A line-up names him and he no longer appears in the filter. Restore him
  under whichever spelling he prefers if he is picked again.

The page also shows each team's contact and confirms all four HRC teams play
home matches on Wednesday.

### HRC B: check which revision you have

HRC B's sheet marks players with `P`, and an `Away` where someone is
unavailable. It circulated in two revisions on the same date, and they disagree:

- The **workbook** named four players on four of the seven fixtures.
- The **later screenshot** names three on all seven, dropping one name from each
  of those four.

Three per fixture matches every other team — HRC D's sheet has literal
*Player 1 / 2 / 3* columns — so the three-name revision is the one stored. If a
future sheet names four again, check it against the totals before assuming a
squad change: 7 fixtures × 3 = 21 slots.

The `Away` markers are not carried across — the data has no concept of
unavailability, and in both revisions the player marked away was not selected
for that fixture anyway, so nothing is lost.

#### Its second-half sheet is an allocation; its first half is a record

The 8 Dec 2026 workbook carries both halves, and they are different kinds of
document. Tell them apart by the checksum:

- The **second half** reconciles exactly. Every row names three, and the per-
  player "Total league matches" row matches them name for name. Safe to apply
  as it stands.
- The **first half** does not. Its checksum says Anuj played 3 and Gideon 2,
  but `P` appears against Anuj on 5 rows and Gideon on 4. Read with the
  substitution notes in column L — "Rai played for Gideon", "Sunil playing for
  Anuj who is away" — that section is a record of **who actually turned out**,
  while the checksum is the allocation it departed from. So don't rewrite stored
  first-half line-ups from its `P` marks.

The design the checksums describe is 14 league fixtures × 3 = 42 slots, 7 per
player. Stored data comes to 42, but **Gideon 8 and Rai 6**, not 7 each. The one
row responsible is **30 Sep**, where the sheet's own note says Rai played for
Gideon; applying that single substitution would make every player exactly 7.
It is left alone deliberately, as a record of the night rather than the plan.

Column L is worth reading on every revision — it is where cancellations and
substitutions are recorded, and nothing else in the sheet hints at them. The
2 Dec 2026 Kidston fixture is marked cancelled there, awaiting a reschedule,
and is still stored as played.

### HRC A: a grid, not a list

HRC A's allocations arrive as a spreadsheet grid — fixtures down the side,
players across the top, a `1` where someone plays — rather than three names per
row. Two things follow:

- **It carries its own checksum.** A "Matches allocated" footer totals each
  player's column. Reconcile every column against it *and* check each row sums
  to 3; a reading that satisfies both is almost certainly right, and one column
  misread breaks at least one of them.
- **Red blocks mean unavailable**, not selected. They span the dates a player is
  away, and no tick ever appears inside one — useful as a third check.

**John Chamberlain is on the grid with 0 matches.** He therefore appears nowhere
in the data and won't be offered in the filter — correct, not a missed column.
He is one reason names are stored in full: bare first names would have collided
with HRC C's John Barnes the moment Chamberlain was picked.

### HRC C initials

The captain's sheet allocates players by initials. Keep this mapping to decode
the next one:

| Initials | Full name | Stored as |
|---|---|---|
| DS | Dudu Souleiman *(captain)* | `Dudu Souleiman` |
| JB | John Barnes | `John Barnes` |
| JT | Jackie Turner | `Jackie Turner` |
| DC | Dave Cocks | `Dave Cocks` |
| MR | Mike Roberts | `Mike Roberts` |
| FF | Faith Frankel | `Faith Frankel` |

`DS`/`DC` and `JB`/`JT` differ only in the second letter, so read them
carefully. Faith's surname is illegible on the handwritten sheet — the club page
settles it as **Frankel**, not Frances.

A team with no line-ups anywhere hides the player dropdown entirely when it's
selected. That's expected, not a bug.

---

## 3. Sources

| Division | Grid page | Date logic |
|---|---|---|
| Premier | [Calendar0.htm](http://hertsttl.org.uk/Calendar0.htm) | [CalendarJ0.js](http://hertsttl.org.uk/CalendarJ0.js) |
| Division One | [Calendar1.htm](http://hertsttl.org.uk/Calendar1.htm) | [CalendarJ1.js](http://hertsttl.org.uk/CalendarJ1.js) |
| Division Two | [Calendar2.htm](http://hertsttl.org.uk/Calendar2.htm) | [CalendarJ2.js](http://hertsttl.org.uk/CalendarJ2.js) |

HRC A and HRC B are in the Premier Division, HRC C in Division One, HRC D in
Division Two.

Club pages live at `hertsttl.org.uk/Clubz.asp?Club=<name>` and carry the venue
addresses and start times in §5. There is also a
[Google Maps list of every venue](https://maps.app.goo.gl/2CZiqXpNb9RbLioFA?g_st=i)
("Herts TTL – Venues"), kept by Mustafa and linked from the page footer — handy
for a season overview, though the per-fixture pins are built from the addresses
below rather than from that list.

Each grid is a table of teams (rows) against weeks (columns). Every fixture cell
carries its own handler, which is the reliable way to read the grid — column
counting is not:

```html
ONMOUSEOVER="Match('B','I','h','2','0','0')"
              │    │    │    │
              │    │    │    └─ week number
              │    │    └────── 'h' home, 'a' away (for the row's team)
              │    └─────────── opponent index
              └──────────────── the row's team index
```

Indices map to teams through `aIndex` (`"A"`…`"J"`) and `aTeam` in that
division's JS. `Cup(...)` and `Break(...)` cells mark cup weeks and byes.

---

## 4. How match dates are derived

**The date shown in each column header is the week commencing (a Monday), not
the match date.** The real date appears only in the hover tooltip, and it isn't
stored anywhere — the JS computes it:

```
match date = season start + (week − 1) × 7 days + hosting club's home night
```

- **Season start:** Monday **14 September 2026** (`dStartOfSeason`, identical in
  all three divisions).
- **Home night:** `aHomeNight`, an offset where **0 = Monday**, so 2 = Wednesday.
- **Hosting club:** the home team. For an away fixture this is the *opponent*,
  which is why away dates follow the opponent's night, not HRC's.

### Worked example

HRC D away to St. Andrews B, week 2. St. Andrews B play Thursdays (offset 3):

```
14 Sep 2026 + (2 − 1) × 7 + 3  =  24 Sep 2026, a Thursday
```

Which matches the club sheet exactly.

### Confidence

This formula reproduces **all 44** fixtures the club sheets and the league grids
both cover, to the day:

| Sheet | Fixtures | Notably |
|---|---|---|
| HRC B, first half | 7 | Friday away at Ellenborough A |
| HRC D, first half | 8 | Thursday opener at St. Andrews B, Tuesday at Cheshunt D |
| HRC C, first half | 8 | Monday at Grundy Park B, Thursday at Ellenborough B |
| HRC A, first half | 7 | Tuesday at Cheshunt A |
| HRC B, second half | 7 | Monday at Grundy Park A, Tuesday at Cheshunt A |
| HRC A, second half | 7 | Friday at Ellenborough A, Monday at Grundy Park A |

Six sheets, in several different formats, written by different people, none of
whom worked from this formula — and every date agrees. The non-Wednesday ones carry the most weight:
each is an away fixture landing on that opponent's own home night, which is the
formula's least obvious consequence.

**Two cup ties corroborate it too.** HRC B's second-half sheet gives confirmed
nights for two Handicap rounds, and both land on the host's own home night:
Wed 6 Jan at home, and Thu 4 Feb away at St. Andrews, whose home night is
Thursday. The grids give cup rounds no night at all, so that agreement comes
from the club's side alone. HRC A's second-half sheet independently puts its own
6 Jan tie on the Wednesday, and flags the 1 Feb round **"Not Wednesday"** — which
is exactly what HRC B's Thursday at St. Andrews implies.

The sheets' one remaining row, HRC D's Water Lane C fixture, had no league
counterpart at all and turned out to be an error — see §7.

### Rearranged fixtures

A rearranged fixture is the one case where a stored date is *meant* to disagree
with the formula, so don't "correct" it back. Edit the existing row rather than
adding one — the grid still shows the original date, and a second row would
double the fixture — and move it into date order within its team's block so the
list stays readable. Leave a comment saying where it came from:

```js
// Rearranged from Wed 21 Oct away, and now played at home. Same three named.
{ team:"HRC A", date:"2026-11-25", ha:"Home", opponent:"Kidston", players:[…] },
```

Everything date- and venue-derived follows the edited row: the month it files
under, the start time, the map pin, the calendar entry's location, and which
club's home night it should have fallen on. So changing `ha` is what moves a
fixture between venues — there is no separate venue field to keep in step.

One known case so far: **HRC A v Kidston**, moved from Wed 21 Oct away to Wed
25 Nov at home.

---

## 5. Clubs and home nights

The night is a property of the **club**, so it decides the date whenever that
club is at home — including HRC's away fixtures.

### Premier Division

| Club | Home night |
|---|---|
| Cheshunt A | Tuesday |
| Ellenborough A | Friday |
| Grundy Park A | Monday |
| **HRC A** | **Wednesday** |
| **HRC B** | **Wednesday** |
| Kidston | Wednesday |
| Water Lane A | Wednesday |
| Water Lane B | Wednesday |

### Division One

| Club | Home night |
|---|---|
| Cheshunt B | Tuesday |
| Cheshunt C | Tuesday |
| Ellenborough B | Thursday |
| Grundy Park B | Monday |
| Grundy Park C | Monday |
| **HRC C** | **Wednesday** |
| PramaStars A | Friday |
| St. Andrews A | Thursday |
| Water Lane C | Wednesday |

### Division Two

| Club | Home night |
|---|---|
| Cheshunt D | Tuesday |
| Furneux Pelham | Wednesday |
| Grundy Park D | Monday |
| **HRC D** | **Wednesday** |
| PramaStars B | Friday |
| St. Andrews B | Thursday |
| Stanstead Abbotts | Thursday |
| Water Lane D | Wednesday |
| Water Lane E | Wednesday |

All four HRC teams play home matches on **Wednesday**. A fixture on any other
day is an away match, and the day tells you which club is hosting.

### Venues and start times

From each club's own page at `hertsttl.org.uk/Clubz.asp?Club=<name>`. The venue
is a property of the **club**, so a fixture is played at whichever club is at
home — the calendar export derives it the same way it derives the date.

| Club | Venue | Start |
|---|---|---|
| Cheshunt | Thundridge Village Hall, Ermine Street, Thundridge, Herts. SG12 0SY | 7.30pm |
| Ellenborough | Ellenborough Club, Craddock Road, Enfield. EN1 3SP | 7.30pm |
| Furneux Pelham | Furneux Pelham Village Hall, Barleycroft End, Furneux Pelham. SG9 0LL | **7pm** |
| Grundy Park | Laura Trott Leisure Centre, 44 Windmill Lane, Cheshunt, Herts. EN8 9AJ | 7.30pm |
| **HRC** | Bushby Hall, 8 Wharf Road, Wormley, Herts. EN10 6HX | 7.30pm |
| Kidston | Kidston Institute, 7 Northaw Rd West, Northaw, Potters Bar, Herts. EN6 4NW | 7.30pm |
| PramaStars | Stanstead Abbotts Parish Hall, Roydon Road, Stanstead Abbotts. SG12 8EZ | 7.30pm |
| St. Andrews | St. Andrews Centre, St Andrew St, Hertford. SG14 1HZ | 7.30pm |
| Stanstead Abbotts | Stanstead Abbotts Parish Hall, Roydon Road, Stanstead Abbotts. SG12 8EZ | 7.30pm |
| Water Lane | Herts & Essex Sports Centre, Beldams Lane, Bishops Stortford. CM23 5LH | **7pm** |

7.30pm is the league norm and isn't stated on most club pages. Only two ask for
something else, both in their own words:

- **Water Lane** — "We have the hall from 7pm til 10pm on Wednesdays so, please,
  all Water Lane home matches to start as close to 7pm as possible."
- **Furneux Pelham** — "Please can all our home matches start at 7pm."

Water Lane's page adds that on **Friday** nights they only have the hall until
9pm. No HRC fixture is affected — every Water Lane team hosts on a Wednesday —
but it would matter if a fixture were rearranged.

PramaStars and Stanstead Abbotts share a venue, so a fixture against either is
at the same hall.

**The St. Andrews Centre needs a different search term.** It sits behind
St Andrew's Church, as the club's page notes, and Google Maps doesn't find the
hall by its own name or postcode — so its venue entry carries a `maps` override:

```js
"St. Andrews": { place:"St. Andrews Centre", address:"St Andrew St, Hertford. SG14 1HZ",
                 maps:"Hertford St Andrew Church" },
```

`maps` changes only what gets searched. The address still shows on the page and
in the calendar entry's `LOCATION`, so nobody is told to go to a church. Add the
same field to any other venue whose address doesn't land on the right pin.

**Match length isn't published anywhere.** The calendar export blocks 2½ hours,
which puts a 7.30pm start at 10pm; Water Lane's hall booking is the only
evidence of a match's length. Treat it as an estimate, not a fact.

---

## 6. Season week calendar

Week 1 begins Monday 14 September 2026; every week runs Monday to Sunday.

| Wk | W/c | What's on |
|---|---|---|
| 1 | 14 Sep 2026 | Divisional Cup |
| 2 | 21 Sep 2026 | League |
| 3 | 28 Sep 2026 | League |
| 4 | 05 Oct 2026 | League |
| 5 | 12 Oct 2026 | Divisional Cup |
| 6 | 19 Oct 2026 | League |
| 7 | 26 Oct 2026 | League |
| 8 | 02 Nov 2026 | League |
| 9 | 09 Nov 2026 | Divisional Cup |
| 10 | 16 Nov 2026 | League |
| 11 | 23 Nov 2026 | Free week — no fixtures |
| 12 | 30 Nov 2026 | League |
| 13 | 07 Dec 2026 | League |
| 14 | 14 Dec 2026 | Cup Finals |
| 15–16 | 21, 28 Dec 2026 | Christmas break |
| 17 | 04 Jan 2027 | Handicap Cup |
| 18 | 11 Jan 2027 | League |
| 19 | 18 Jan 2027 | League |
| 20 | 25 Jan 2027 | League |
| 21 | 01 Feb 2027 | Handicap Cup |
| 22 | 08 Feb 2027 | League |
| 23 | 15 Feb 2027 | League |
| 24 | 22 Feb 2027 | Handicap Cup |
| 25 | 01 Mar 2027 | League |
| 26 | 08 Mar 2027 | League |
| 27 | 15 Mar 2027 | League |
| 28–29 | 22, 29 Mar 2027 | Break |
| 30 | 05 Apr 2027 | Handicap Cup |
| 31 | 12 Apr 2027 | League |
| 32 | 19 Apr 2027 | Cup Finals |

Cup weeks are league-wide and stored once in `cupRounds`, dated on the Monday —
the grids give cup rounds no specific night. Where a night is later confirmed
for a team, record it in that round's `dates` map; the 12 Oct Divisional round
carries Wed 14 Oct for both HRC A and HRC B, the 9 Nov round Wed 11 Nov for
HRC A, and the 4 Jan Handicap round Wed 6 Jan for both HRC A and HRC B.

Two teams can hold **separate ties in the same round**, each with its own entry
in `lineups`, `dates` and `ties`. The 4 Jan round is the first such case: HRC A
and HRC B are both at home to a Water Lane D side on Wed 6 Jan. In a single-team
view each gets a full league-style row — opponent, home/away, start time and map
pin. In the all-teams view the round stays one all-day row listing both sides,
because the venue and start time only resolve when one tie is in scope.

### HRC bye weeks

On a league week, a team with an odd fixture count sits out. Useful when a
fixture seems to be missing.

| Team | Bye weeks |
|---|---|
| HRC A | 3, 11, 12, 15, 16, 19, 27, 28, 29 |
| HRC B | 8, 10, 11, 15, 16, 25, 26, 28, 29 |
| HRC C | 11, 12, 15, 16, 27, 28, 29 |
| HRC D | 7, 11, 15, 16, 23, 28, 29 |

---

## 7. Sheet errors found so far

**HRC D vs Water Lane C, 28 Oct 2026 — a spurious row. Resolved: not in the
calendar.** The HL 26-27 Version 1 sheet listed this away fixture with a
line-up of Jake, Cathy and Jo. Three checks put it beyond doubt:

- Week 7 in HRC D's row is a `Break` cell reading "No Match" — their bye week.
- Water Lane C is a **Division One** club. It's on HRC C's fixture list, not
  HRC D's.
- It isn't a mis-spelling of Water Lane D or E either. HRC D's two Water Lane
  away fixtures are already on the sheet, on their correct dates and with
  different line-ups — E on 07/10, D on 18/11 — so there is no missing fixture
  for this row to be. The sheet appears to have filled in a bye week.

The line-up went with it. All six players still appear elsewhere, so the roster
is unaffected.

This is the case the §8 checklist exists for: it was caught only by
cross-checking each sheet row against the league grid, and it briefly put an
extra fixture in the calendar.

**Minor typos on the HRC D sheet, already handled:** "Fernaux Pelham" is the
league's *Furneux Pelham*; the 21/09 row's date reads "24/09/25" for 2026.

**The HRC C sheet was clean** — 8/8 rows matched the grid on date, weekday,
opponent and home/away, with no extra or missing fixtures in either direction.
Worth recording: the checklist isn't there because sheets are usually wrong, but
because one was, and nothing else would have caught it.

**Nothing outstanding.** Every fixture in the calendar now matches the league
source exactly.

---

## 8. Applying a new sheet — checklist

1. **Dates:** don't take them from the sheet's week-commencing column. Use the
   Date column, or derive from §4. The two agree; when they don't, the league
   grid wins.
2. **Cross-check every fixture against the grid** before adding it. That check
   is what caught the Water Lane C row.
3. **Convert names to Title Case** and match existing spellings exactly.
4. **Attach line-ups** per §1 — `players` on league matches, `lineups` on cup
   rounds. Omit rather than empty.
5. **Verify counts:** players × 3 slots should equal fixtures × 3. The per-player
   appearance count is a quick way to catch a misread row.
6. **Update the footer count** in `index.html` if the fixture total changes.
7. **Check in a browser:** pick the team, then each player, and confirm the
   summary counts match the sheet.

### Outstanding

Dates are complete: all four teams use real match dates, and every fixture
matches the league source.

Line-ups still to come:

- **Second halves for HRC C and HRC D.** HRC C's sheet notes that 2027 fixtures
  are "to be decided nearer the time", so expect those sheets late. HRC A and
  HRC B are now allocated for the whole season.
- **Two short HRC A rows.** The 14 Dec sheet names fewer than three players
  against 15 Jan (two) and 17 Feb (one). They are stored as they stand — the
  page renders however many names there are — so these need topping up when the
  captain fills them. The 6 Jan cup tie was short too until John Barnes was
  named for it.
- **Cup rounds** — five are assigned: 14 Sep (HRC C and HRC D); 12 Oct (HRC A
  and HRC B, both on the confirmed night of Wed 14 Oct, plus HRC D); 9 Nov
  (HRC A, Wed 11 Nov at home to Grundy Park A); 4 Jan (**both** HRC A and HRC B,
  each at home to a Water Lane D side on Wed 6 Jan — separate ties, confirmed by
  the captain, not a duplicated row); and 1 Feb (HRC B, Thu 4 Feb away at
  St. Andrews, side yet to be drawn). The other four are unassigned, and HRC B's
  sheet marks all of them venue-TBC.
