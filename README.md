# ODO

A private drive logger. All data stays on your phone; nothing is sent anywhere except
optional weather lookups (Open-Meteo), optional place-name lookups (Nominatim), and, if
you set them up, backups to a script in your own Google account that emails them to you.

## Deploying

Put every file in this folder at the root of the repo served by GitHub Pages:

    index.html
    app.css
    app.js
    sw.js
    manifest.webmanifest
    icon-192.png
    icon-512.png
    icon-maskable-512.png

`index.html` loads `app.css` and `app.js` with a `?v=N` query. Bump N on every
deploy that changes either file. A cached worker matches on the full URL, so a
new N is a guaranteed miss and the browser has to go to the network — without
it, a worker that caches `index.html` keeps serving the old page, which asks for
the old script, and no fix can reach the phone.

`tools/` is not part of the site and is not deployed.

### Checking a build before it ships

There is no node on this machine and pushing to main *is* the deploy, so a
syntax error reaches the phone before anything tells you about it. `python
tools/smoke.py` loads the real page in headless Edge and reports every error it
raises; with a JavaScript expression as its argument it evaluates that inside
the loaded app, and `__load()` reads in the backup and brings it up to date the
way start-up does, so a number can be checked against the recorded drives:

    python tools/smoke.py "(function(){__load();return territory().km2})()"

It caught an unterminated string in this build. It is a smoke test and not a
test suite: it proves the page loads and lets you measure things in it.

Then open the site in Chrome and use "Add to Home screen". The service worker
serves the app shell network first, so a deploy lands on the next load rather
than the one after; the cache is there for offline use. If a new worker takes
over a page that was already running, the page reloads itself once so the whole
app is on one version. The Garage tab shows which build is running.

## Data

Stored in IndexedDB, falling back to localStorage. Both are per-origin, so drives do
not follow you to a different domain — use Export backup and Import backup to move
them. Export CSV gives one row per drive for use in a spreadsheet.

## The drive clock

Pressing Start arms the recorder; it does not start the drive. The clock starts at
the first fix reading 5 km/h or more, and the trace's `t=0` is that moment. In the
66 drives in the backup, a median of 55 s of standing still sat at the front of
every one of them, and 91% had more than 15 s — all of it previously counted as
driving.

Once running, a standstill only stops the clock if it lasts longer than the
threshold in Garage → Recording (90 s by default). Shorter stops stay part of
the drive, so a red light is still driving. When a stop does cross the threshold
the *whole* stop is taken out, counted from the moment the car stopped rather than
from the moment the threshold was crossed — otherwise every long wait would keep a
minute of padding.

The threshold is a setting rather than a constant because the right value is a
question about your roads, not about the code.

It defaults to 90 s rather than the minute the phrase "longer than a minute"
suggests, because the backup puts the natural break there. Mid-drive stops cluster
hard at 15–45 s (84% of 342) but the density valley is at 80–90 s, which holds a
single stop, while 60–70 s still holds 13. A minute cuts through a populated band.

One junction makes the case on its own. You stop there on 11 separate drives and
the wait runs 14, 16, 18, 27, 33, 63, 72, 75, 90, 92 and 105 s — one light with a
variable wait, not a break. A 60 s line deletes it from six of those drives and
keeps it in five, so the same junction is measured two different ways depending on
luck, which is exactly the inconsistency route comparisons cannot absorb. Counting
places that straddle the line: eight at 60 s, three at 90 s.

The cost of the higher line is small — about 11 s per drive of extra waiting left
in the totals, 12 minutes across the whole backup. And since **Pause** now handles
real breaks by hand, the automatic threshold is only a safety net for stops you
forgot to pause, so it should err towards not firing.

**Pause** holds the clock and the distance for as long as you like, so a trip with
lunch in the middle is one drive rather than three. If you drive off having
forgotten to resume, three consecutive moving fixes resume it for you — losing the
rest of the trip is worse than a slightly late restart. Nothing that happens while
paused is recorded: no distance, no climb, no cornering forces.

Movement is decided on reported speed and never on how far the phone appears to
have moved. Parked, this phone never reported more than 2.9 km/h across 422
samples, but it wandered up to 22 m between fixes and 49 m from where it started,
so a distance test would call a parked car moving. That drift used to be billed as
real distance — about 22 m per drive, 1.5 km across the backup — and no longer is.

### What the stored numbers mean

| field | meaning |
| --- | --- |
| `dur` | driving time: `span` minus `stopped`. This is what the app shows and what route times compare. |
| `span` | wall clock from first movement to Stop. The point timeline runs on this. |
| `stopped` | time taken out: stops over the threshold, plus anything spent paused. |
| `idle` | short stops that stayed *inside* the drive — traffic, not breaks. |
| `lead` | how long the car sat there after Start before it moved. |

`dur` used to mean wall clock, and for drives recorded before this change it still
does: they have no `span`, so anything walking the point timeline asks `spanOf()`,
which falls back to `dur`. Old drives are left exactly as they were rather than
rewritten on a guess, so a route's older times are measured slightly more
generously than its newer ones.

## Notes

- Location and motion sensors both require an https origin.
- The tab must stay visible while recording; a backgrounded browser tab stops
  receiving GPS updates. This applies while paused too — the pause keeps the GPS
  watch alive rather than tearing it down, so resuming is instant.
- Coverage is measured on a 100 m grid and reads roughly 10% high because of GPS
  scatter.
- Peak g is measured by estimating the gravity vector per axis and subtracting it.
  It is approximate in absolute terms but consistent between drives.

## Later additions

- Replay a drive on the map, or race two runs of the same route against each
  other with a live gap in metres.
- Best roads: every drive is cut into ~2 km stretches and scored on curvature,
  relief, how freely you moved and your own star rating. Duplicates of the same
  stretch collapse into one entry.
- Acceleration records (0–100, 0–50, 50–100) extracted from stored GPS speed.
  Runs slower than a plausible full-throttle pull are discarded rather than
  recorded as records.
- Light and dark: solar elevation computed from position and time, so distance
  in darkness, twilight, golden hour and daylight is exact rather than guessed
  from clock hours.
- Season and year in review, swipeable and shareable as a card.
- Diary: a photo, a note and a rating per drive. Photos are shrunk to about
  200 kB and stored under their own key so the main drive record stays small.

## The logbook

Thirty-nine detectors examine each period and either stay quiet or return one
sentence with an interest score. The writer takes the highest scorer as a
headline, then fills the paragraph from the next few, allowing only one
observation per subject so it never lists four distance facts in a row.

Rules that keep it readable:

- Observations describing a standing state (an empty compass direction, a
  record that has stood a long time) are suppressed if they were said in the
  previous entry — a two-entry window for months, three for weeks.
- A live trend that genuinely continues is allowed to repeat, prefixed with
  "Again,".
- Forward-looking lines (projections, service due dates) appear only in the
  current period, since predicting from a historical entry makes no sense.
- Numbers are rounded the way a person would say them: "just under 650 km",
  not 647.3.

## New roads

`firstTimeSegments()` replays every drive in chronological order and marks a
stretch as new only on the day you first reached it, so it works on drives
recorded long before the feature existed. It powers three things: a green
overlay on the heat map for the current week, month or year; a green
highlighter stroke under the route on a single drive's map, showing what was
new to you that day; and a "See new roads" button on logbook entries, which
opens the heat map with that month's new stretches picked out.

## Fuel log

Log a fill-up with litres, cost, and the kilometres since the last one — the
number the trip meter is already showing — plus whether you filled right up.

It used to ask for the reading on the dash and subtract the previous one. That
is the wrong question twice over: a six-figure number typed on a forecourt is
easy to fat-finger, and the thing actually wanted is the distance. The
distance field is prefilled from the drives logged since the last fill —
usually right, and always a sanity check against the trip meter.

## Forms you can walk away from

`prompt()` is a dialog the operating system owns, and it is thrown away the
moment you leave the app. Checking in another app what the fuel had cost lost
everything typed so far, and the five prompts behind the car record lost it
four questions from the end with no way back.

Fill-ups and the car record are ordinary fields on a sheet now. What you type
is written down as you type it, so leaving and coming back loses nothing —
not when the app is backgrounded, and not when a new build reloads the page
underneath you. The form says "Picking up where you left off" when it restores
one.

The cross keeps the draft, because the cross is usually a mis-tap. Discard is
the one that throws it away, and it says so. A form that fails its own check
on save stays open with everything still in it. Every read and write of the
draft is wrapped, so a browser refusing storage costs the draft and nothing
else.

Naming a route and adding a service interval are still prompts.

Leave the distance blank and it falls back to the logged drives. Fills logged
before this carry a dash reading instead and are still read that way, so no
history is lost. A "tank" is the stretch between two fill-ups: the litres
you just put in replaced what you burned since the last one, so litres over
that distance is real consumption. Partial fills carry forward until the next
full one.

Distance comes from odometer readings when you enter them — exact, and it
counts kilometres driven without recording — and falls back to logged drives
when you don't. Each row says which method it used.

Once two fill-ups exist, the measured figure replaces the estimated L/100 km
everywhere: per-drive fuel and cost, lifetime totals, the Scale comparisons and
per-route running costs. Price per litre comes from your most recent fill-up
rather than the number typed into the car record.

## Ranks and xp

Nine ranks, each split into tiers shown in Roman numerals, with a colour that
runs cold to hot across the ladder: Learner, Commuter, Regular, Road tripper,
Long hauler, Pathfinder, Ironbutt, Cartographer, Legend. The rank colour drives
the accent on the level number, the tier pips under the xp bar and the level-up
card.

Legend used to be the end of it — every level past 80 said "top rank" and
nothing changed again, which turns the last rank into a wall on a ladder that
is otherwise endless. Past the named ranks it carries on in numbered eras of
twenty levels, Legend II, Legend III and so on, each with its own colour from a
cycle of nine. There is always a next thing named and a distance to it.

## The level gauge

A level was a number, and a number is the same shape at 3 as at 300. It is a
rev counter now, read the way a rev counter is read: the needle sits at how far
through the rank you are and the redline is where the rank ends, so the gauge
answers "how close am I" at a glance, which a number never did.

The dial itself climbs. Every 25 levels it gains a number on the face, 8 up to
14, and then the face is remade and the mark advances — MK I, MK II, MK III.
Roman numerals do not run out, so there is no last gauge: the dial just keeps
being rebuilt for a bigger engine.

Every level moves the needle, every 25 rebuilds the face, and every rank
changes the colour, so nothing about it can settle.

The needle starts just above zero on a new rank rather than against the stop,
because a needle on its stop reads as broken. It runs into the redline over the
last sixth of a rank, which is the point of drawing it this way: revving out
means a promotion is close. It never passes the end stop at any level.

It sits above the xp bar and fills the level-up card.

Two of these can be on screen at once, so each carries its own filter id; a
shared one would have the small gauge glowing through the big one.

`driveXp()` is now the sum of `xpBreakdown()`, so the itemised list can never
disagree with the total. The breakdown appears in each drive's sheet, on the
level-up card, and aggregated on the Stats tab as where your xp comes from.

## Elevation

Raw GPS altitude wanders by several metres even standing still, so summing
every small rise turns a flat motorway into a mountain — a Dutch commute was
reporting around 150 m of climb per trip. `cleanGain()` smooths the profile
over an eleven-point window, then only banks a climb once it has risen 10 m
without reversing. Tested against noisy synthetic profiles: a flat motorway
reports 0 m where the old method reported 500+, and a genuine 400 m climb still
measures 395 m. Drives recorded before per-point altitude existed report no
elevation and earn no climbing xp, rather than earning it from noise.

The threshold that protects against noise also hides genuine small hills, which
matters on flat terrain: a profile with a 7 m bridge and a 5 m dip measured 0 m
on a single run. So for any route with five or more runs, the altitude profile
is rebuilt by taking the median across every run at each 50 m along the route.
The GPS error averages out while the road stays put, allowing a much finer 3 m
threshold. Tested against a simulated commute with two small bridges and a dip:
16 m of true climb, 0 m from a single run, 15 m from 22 runs averaged. A
genuinely flat road still returns 0 by either method.

## Xp sources

Per drive: distance, a flat logging bonus, long run, after dark, smoothness,
twistiness (ramping in from 80°/km), new road, climbing, endurance over two
hours, rain, snow, fog, driving through sunrise or sunset, filling an enclosed
gap in your coverage, the first run down a road in the opposite direction, a
clean run, pushing one of your eight borders outward, and the ground a drive
was the first to cover.

Standing pots: day streak, completed weekly challenges, three or more distinct
routes in a week, each logged service (more if done before it fell due), and
any tank that beat your own measured consumption,
each region tier reached, and each rung of kilometres together with a car.

Multiplying the per-drive total: the age of the car that drove it.

## Drive grade

Every drive over 1.5 km gets a letter, S down to E, weighted over four
components: Control (smoothness, 35), Road (twistiness, 25), Commitment (peak
g, 25) and Journey (distance, 15). Control and Commitment pull against each
other on purpose — either one alone is easy, and holding a high line smoothly
is the thing worth grading.

A component with no data drops out and the rest are re-weighted, so a phone
with no motion sensor is graded on what it does know rather than marked down
for what it does not.

New road is a bonus of up to 14 points on top, never part of the weighting. It
was a weighted component to begin with, and that was wrong: almost every drive
is down a road you have already been, so almost every drive forfeited a
quarter of its grade before it started, and a physically perfect run on known
roads could not beat 78. Finding new road is a bonus for how you drove, not a
tax on driving the same road well.

The anchors — where each component reads nothing and where it reads full marks
— are set against the 66 recorded drives rather than estimated. Each pair sits
at roughly the 5th and 95th percentile of what those drives actually produced:
smoothness 36 to 86, twist 10 to 57°/km, peak g 0.19 to 0.47, distance 5 to
70 km.

Twist is the one worth explaining. The first attempt asked for 130°/km,
reasoning from a twisty-road challenge that asks 140. No recorded drive has
ever passed 68 and the median is under 20, so Road scored a flat zero on
almost everything and a quarter of the grade did nothing at all. These roads
are not those roads.

Distance tops out at 55 km rather than the 70 the long drives reach, because
the drives fall into two clumps — a ten kilometre commute and a fifty
kilometre run — and a ramp reaching the far end left more than half of them
pinned at full marks, which is a component carrying no information.

Across the 66 the ladder reads E 3, D 13, C 29, B 16, A 5, centred on C with
the best drive at 82. S is deliberately just out of reach of anything driven
so far. `gradeSpread()` reprints all of it from your own data.

## Clean run

The longest stretch of a drive that never provoked the accelerometer, worth a
multiplier from ×1.0 to ×2.0, one step per 150 seconds. It is computed after
the drive and shown in the sheet, so there is nothing to watch while driving.

Standing still provokes nothing either, so stopped time is taken out before the
stretch is measured: a drive with a ten-minute wait in the middle of it scores
the driving, not the waiting. Otherwise a level crossing would out-score any
real piece of road.

The sensor only ever stored a jolt *count*, so drives recorded before this
build have no timings to work from, and a phone whose accelerometer never fires
has none at all. Those fall back to a gps estimate, marked `gps`, and it is
paid for.

That is a departure from smoothness, which is shown and not paid, and the
difference is that this one has something to calibrate against. A clean run is
the time between firm inputs, and the trigger was set from the recorded drives
rather than borrowed: 0.30 g — the anchor at the top of the smoothness scale —
used as an instantaneous trigger fired on almost nothing, leaving 38% of drives
with no jolt at all, one unbroken stretch and a perfect multiplier. At 0.19 g
there is about one firm input every two minutes, and across 65 drives the
multiplier lands 6 at ×1.0, 24 below ×1.5, 33 below ×2.0 and 2 at the cap.
It pays a median of 30 xp, around 7% of what the same drive earns for its
distance.

## Route medals

Distance piled onto a single route, which is a different achievement from
driving it quickly: it is the road you actually know. Bronze at 100 km, then
Silver, Gold, Platinum, Crown and Legend at 5 000 km. Shown on each route with
the distance still to go.

## The eight borders

How far out you have reached in each compass sector, measured from the place
you set off from most often. A point under 2 km from home cannot set a border,
so circling your own town does not count as a direction.

`borderPushes()` replays the drives in the order you made them, the way
`markPbs()` and `firstTimeSegments()` do, so a push keeps the xp it earned on
the day even after a later drive goes further. The push is measured against
where the border stood *before the drive*, not against the previous point:
driving steadily outward extends a sector a few metres at a time, and per-point
increments would score a 50 km push as a string of 200 m ones and pay for none
of them.

The first drive into an empty sector earns nothing — there was no border there
to push.

## Ground you have claimed

The borders measure how far out you reached in each of eight directions. They
cannot see sideways: a run that loops east and comes back north-east covers a
great deal of ground and pushes no border at all.

So ground is counted separately, on a third grid sitting between the 100 m
coverage cells and the 10 km regions — the number of one-kilometre squares
holding a road you have driven. Every square counted is one the car has
actually been inside. There is no radius to guess and no denominator to fake.

The convex hull is reported beside it and is only ever called reach. On the 66
recorded drives the hull encloses 5 202 km² against 568 km² driven in, so
calling the hull your territory would claim nine times more ground than has
ever been seen out of a window — the same lie the region tiers told when they
were called Owned.

Claims are replayed in the order the drives were made, the way `markPbs()`,
`firstTimeSegments()` and `borderPushes()` are, so a drive keeps the ground it
claimed on the day even after later drives fill in around it. It pays 3 xp per
km², once, to the drive that got there first.

Across the 66 that is 568 km² over 26 drives, a median claim of 6 km² and a
best of 119 — about 1 700 xp, or 6% of what the same drives earned for their
distance. Two thirds of drives claim nothing, which is the shape wanted: it
pays for going somewhere and stays quiet about the commute.

The gap between two fixes is joined up the way the coverage grid joins it, or a
motorway square gets skipped between one fix and the next. Past three
kilometres the straight line stops being a road and starts being a guess about
a dropout, so a longer gap is left as a gap rather than claiming ground with no
trace under it.

## An old car earns more

A car can carry the year it was built, and earns one percent more xp per year
of its age. A 1991 car drove for 35% more in 2026; a 2024 one for 2%.

The age is taken at the date of the drive, not today, so a drive keeps the xp
it earned rather than quietly gaining a percent every New Year — the same
reason `markPbs()` replays the history instead of measuring against today's
best. Set the year on a car that has already been driven and its whole history
is recounted at once.

The boost multiplies what the drive itself earned and appears as its own row
at the bottom of the breakdown. Streaks, weekly challenges and services are
not the car's doing and are left alone, which keeps the Stats xp breakdown
honest: one named row rather than a thumb on every other scale. Because it is
worked out per drive from the car that drove it, two cars earn at their own
rates from the same wheel.

A car with no year set earns exactly what it earned before.

## Which car was that

After a drive is saved, a popup asks which car it was, with a button per car
you have entered and the active one already chosen. Asked afterwards rather
than before, because the answer is obvious once you are standing next to the
thing, and a question before the key turns is one more screen between you and
driving. With one car there is nothing to ask and it is not asked.

It used to be a box under the Start button, which was easy to scroll past and
sat under the level-up screen when a drive earned one. It is a popup now, and
it comes before the xp is announced: the xp depends on the car, so a number
shown before the answer could be the wrong one. The drive is saved to the
active car before the question appears, so closing the app with it open loses
nothing. Whatever you pick becomes the active car for the next drive.

Any drive can be moved afterwards from its sheet, where a row of cars sits
under the grade. Every car is offered there, retired ones included — fixing
last spring's drives is exactly when the car you sold is the right answer.
Moving a past drive leaves the active car alone.

Changing the answer re-earns the drive: the age bonus is worked out per drive
from the car that drove it, so moving a drive between a 1991 car and a new one
moves its xp with it.

## Electric cars

Tick Electric on a car and a fill-up becomes a charge: kWh where litres were,
kWh/100 km for consumption, €/kWh for the price. It is measured the same way a
tank is — what went in at one charge replaced what was used since the last —
so the kWh are the ones from the charger, its app or the bill, which is what
you pay for. That includes the charging losses, so it reads a little above the
car's own screen, and it should.

An electric car is rarely charged to 100 %, so "full" means back to the level
you usually charge to. A top-up below that is marked partial and carried into
the next charge, as a partial tank is.

Litres and kWh are never added together. The header, the review and the CSV
show them side by side, the CO₂ and bathtub comparisons only count litres, and
the two-car table does not crown a winner on consumption between a petrol car
and an electric one: cost to move, in € per 100 km, is where they compare.

A charge can be marked as at home, and the car's card totals home charging per
month in kWh and euros — the figures a claim for home charging asks for.

Cost to move counts only measured stretches whose every charge or fill-up has a
price. It used to divide all the money ever spent by the measured kilometres,
which also counted the baseline fill and a top-up not yet measured; on a car
with three charges that read four times too high.

Everything the electric cars use also goes into Scale, next to the petrol
comparisons: how much of a year of a Dutch home's electricity (about 2,500
kWh) it was, how many phone charges and kettles, and how it compares with
the petrol a car of the same size would have burned for the same distance.

## A trip log for the Belastingdienst

A company car on which no bijtelling is paid has to prove that no more than
500 km a year were driven privately, and a rittenregistratie is how that is
proven. Commuting counts as business for this. Per trip the Belastingdienst
asks for the date, the odometer at the start and the end, where from and where
to, the route if it was not the usual one, any private detour on a business
trip, and whether the trip was business or private. The car needs its make,
type and plate and the period it was used.

It is switched on per car, under Edit, and nothing in it is compulsory. The
log starts the day it is switched on, so earlier drives are not dragged in as
unmarked trips.

The odometer is the source and the GPS is the check. GPS cuts corners and
measures a few percent short, and over a year of commuting a few percent is
hundreds of kilometres, most of the 500. So after a drive the popup asks one
number: the reading on the dash now, when you are standing next to it. The
start of a trip is the end of the one before. Leave it blank and the trip
falls back to the GPS distance, and the export says so per row.

Pressing Start with a trip-log car active also asks for the reading before
you set off. Recording starts behind the popup, so the GPS never waits on the
keyboard, and a number typed but not saved is still taken when you press
Stop. A start read off the dash catches a trip the app never saw on the day
it happened, not at the next reading. Skip it and the start follows on from
the trip before, as it always did.

Every reading on the dash is the truth, wherever it was typed: the odometer
when the car was added, the one after a drive, a start or end in a trip's
details, or Odometer now under Edit. The GPS only fills in between readings.
Trips between two readings are stretched or shrunk by their share of the GPS
distance until they meet the reading exactly, so a year of GPS that runs a few
percent short does not quietly lose kilometres. The car's odometer in the
Garage, its service intervals and its kWh/100 km or L/100 km all count from
the readings too.

When the dash and the GPS disagree by more than a few percent, or one trip
does not start where the last one ended, the drive says so instead of
smoothing it over. A gap in a trip log is exactly what would be counted as
private, so it is better seen on the day than found by an inspector.

A trip the app did not record, because the phone was flat or Odo was not
running, can be typed in from the car's card in the Garage: Add a missed trip.
It asks for the day, when you left, the end reading or the km, and where from
and to. A start left blank follows on from the trip before. When a drive's
start does not join up with the last one, its sheet offers to add the missing
trip with the readings at both ends of the hole already filled in. A trip
added by hand sits in the log and adds its km to the car's odometer and to the
fuel figures, but it has no GPS track, so it earns no xp and draws nothing on
the map. The export marks it as handmatig.

Work or private is one tap. Those are the only two kinds, because that is
all the Belastingdienst asks per trip: commuting is a work trip, and neither
the purpose nor who was visited is asked for, as the arrival address is the
record of that. Trips marked Commute by an earlier build count as work. For a
trip between the same two places as an earlier one, either way round, the
earlier answer is offered.
Anywhere new is not guessed: a wrong default there would file a private trip
as business. Addresses are looked up from where the GPS saw the trip start
and end, which is a house or two out once the car is rolling, and can be
corrected in the drive's sheet along with the readings and the route.

A private stop on a work trip, the detour to the crèche in the
Belastingdienst's own example, goes in as private detour km on that trip.
Those km are moved from work to private in the tally and get their own
column in the export. The route is only needed when it was not the usual
one, with the reason. The car's form has the date it was made available to
you, which is the start of the period in the export and of the part-year
allowance.

A trip can carry a short note: the customer, the site, what it was for. It
is not something the Belastingdienst asks for, but it is what makes a work
trip to somewhere new easy to stand behind years later. After a work trip to
a place not seen before, the popup shows the field; on the usual run it waits
behind "+ Add a note". The note is in the drive's sheet, its form, and an
Opmerking column in the export.

The 500 is for a whole year: for a car you have part of a year, the year it
comes or goes, it shrinks with the days you had it, so a car that arrives on
29 December allows about 4 private km that year. The Garage shows private
kilometres this calendar year against that allowance, what
is still unmarked (which would be taken as private) and how many readings need
checking. The export is a CSV in Dutch, separated by semicolons so Dutch Excel
opens it, with a total per year. It is a self-kept log, not a certified
system: the Belastingdienst accepts one that meets the requirements, but only
a Keurmerk RitRegistratieSystemen system is presumed correct.

The 500 only runs while a Verklaring geen privégebruik does. The car's form
has the day it starts ("No bijtelling from"); a year wholly before it has no
limit at all, because bijtelling was paid, rather than a limit of 4 km that
reads as blown. Only private km from that day count against the allowance.
Two weeks in, the card also shows where the pace so far ends the year, and a
warning comes once each at 60, 80 and 90 % and at the limit, and once a month
while the pace points past it.

**Trip log** on the car's card opens the whole log as one screen, per year:
work, private against the allowance, the forecast, and a check of what the
Belastingdienst looks for. That means the car's details, every trip marked,
the readings joining up, both addresses, readings worked out rather than read
off the dash, the allowance and the last backup. Each item that is not in
order filters the list to the trips concerned; a trip opens its drive (or its
form, for one added by hand). The CSV can be had for one year or for all.

A trip with both its start and its end read off the dash is not flagged
because the GPS came up short: its km are certain, and a short track only
means the phone lost part of it (a late first fix, the screen going off). The
sheet says so, quietly. It is still flagged when the dash figure is shorter
than the track, or more than double it plus 10 km, as a likely typo, and when
the start was carried over from the trip before, because then the shortfall
could be someone else's drive in between. The export leaves the GPS distance
out: it is not asked for, and next to every trip it only reads a little low.

Each trip keeps when its details were first entered and, after the first ten
minutes, every change with what it said before. A self-kept log is believed
because it was written at the time and not redone later, and this shows it.
Both are in the export, as Ingevoerd op and Wijzigingen.

Places are saved under the Garage, or from a drive's start or end: a name, a
kind (home, work, customer, other) and the address as the log needs it. A
trip that starts or ends within PLACE_R of one gets that name and address
instead of a reverse-geocoded guess. A trip to or from a work or customer
place is offered as Work after the drive, unless an earlier trip on the same
route says otherwise, and a customer's name is filled into the note. It is
an offer: nothing is logged until Save.

## Backups, and by email

Everything lives on the phone, and a trip log has to be kept for five years
after the year it covers. So the Garage shows when the last backup was, the
trip-log card and the year check flag one older than 30 days, and Odo says
so once a day.

A web page cannot send email and Odo has no server. Instead, a few lines of
Google Apps Script run in your own Google account as a web app: Odo posts the
backup to it and it mails the backup to that same account with MailApp. The
script is shown in the Garage with a random key in it, which Odo sends with
each backup, so the script's URL alone is no use to anyone else. Each email
holds the whole backup gzipped (Import backup reads .json.gz) and the trip log
CSV of every car that keeps one. It goes daily, weekly or monthly, only when
the drives or cars have changed since the last one, and only while Odo is open:
on opening, after a drive, on coming back to it. After a failure it waits six
hours before trying again, and the error is shown.

## Starting a drive from outside the app

`./?go=1` starts recording with the active car and `./?go=<car id>` with that
car; the address bar is cleaned straight after, so a reload does not start
another. The manifest's shortcut (long-press the icon) opens the first. The
Garage copies the second per car, for an NFC sticker on the dashboard: Android
opens an installed web app's own links in the app. A service-worker update no
longer reloads the page during a recording, which would have ended it.

## A car you have a history with

Two cars side by side answers which is thirstier and which costs more to move.
That is a comparison, and a comparison is not a history: nothing in the Garage
said what you and a particular car had done together, which is the thing you
actually remember about a car.

Each car now carries its own: kilometres together, hours at the wheel, its
longest drive, the fastest it has been seen, its best graded drive, the new
road it found, what it climbed and the xp earned at its wheel — and the date
you first drove it. None of it is stored. Sell a car and its record is already
frozen, because the drives that made it do not change.

The ladder is kilometres you have driven it: Getting acquainted at 100 km, then
Familiar, Well acquainted, Old friends, Inseparable, and Part of the furniture
at 100 000. Each rung is a standing pot of 60 xp and cannot be lost.

The names describe how well you know the car and never the car itself. That is
the same line the region tiers had to be walked back to — "Owned" promised a
share of the roads that exist and was a lie, where "Been through" only reported
the distance it had measured. Kilometres together is a fact about the two of
you, so naming the rungs after the acquaintance is honest.

Paced against the recorded driving: 2 626 km in 26 days is about 100 km a day,
which puts Familiar in the first month, Old friends inside a year and the top
rung some years out. A ladder whose last rung arrives in a fortnight is not a
ladder.

Service state is said once, in a line — all in date and how far to the next
one, or how many intervals are overdue. It is never a penalty. A busy month is
not the car's doing, and docking xp for one would make the Garage a thing to
avoid rather than a thing to keep up.

### Retiring a car

A car you no longer have stops being offered as the car you are driving today,
and nothing else about it changes. Its drives keep pointing at it, its xp stays
where it was earned, its rungs keep paying, and its record moves to Past cars
with the date you retired it. It leaves the comparison table, because comparing
what the new car costs to move against one that left the drive last spring
answers a question nobody has.

After a drive it is still offered for one already logged to it, and a
drive's sheet offers it always —
hiding it there would make the answer unreadable and the choice impossible to
undo. Bringing it back is one button.

## Sharing a drive on a map

Share offers two cards. The route alone, on the dark card, is the shape of the
drive and says nothing about where it was. On a map puts the same route, in
its speed colours, on real OpenStreetMap tiles.

A real map also puts the ends of the drive on a real street, and most drives
start or end at home. So by default the first and last 400 m are left off the
map card, the way running and cycling apps hide a privacy zone. The switch is
on the share screen and is remembered.

The card is shown before it is shared: to see what is about to be sent, and
because a phone only opens the share sheet straight after a tap, and drawing
the map takes longer than that allows. The tiles are the ones Leaflet already
uses, so a road you have looked at comes from the cache; the service worker
fetches a fresh copy when the cached one cannot be read back by a canvas.
The licence line is drawn on the card. With no connection the map card falls
back to the route-only one and says so.

## Fog of war

A toggle on the heat map that takes the map out from under the coverage,
leaving only the roads you have actually driven. It is the same data seen as a
different question — the shape of what you know, rather than where you have
been on a map of somewhere else.

Roads alone float in nothing, so the towns are labelled back in, and from your
own driving rather than from a label layer. "Name the towns" clusters every
driven point at 8 km — about one town — and reverse-geocodes one point per
cluster, one call each, a second apart, the way route endpoints are already
named. The answers are kept, so it is asked once. On 66 drives that is 29
lookups, about 35 seconds.

The map then names the places you have been and stays quiet about everywhere
else. Two clusters either side of a town both answer with the town, so the
name is shown once, at whichever you have been near most. Labels are sized by
how often you have been there, so home reads loudest.

Nominatim answers one point at a time and rate-limits bulk reverse geocoding,
so a run of thirty can be cut off part way. That used to pass in silence: a
cluster whose lookup failed was skipped, and every square nearest to it kept a
grid reference with nothing on screen saying why. The run now shows a bar, the
reason for each failure, and a Stop button, exactly as measuring does, and a
place that could not be named is asked about again on the next run rather than
written off for good.

The name is taken from the widest thing that names a place a driver would
recognise — city, then town, village, municipality — and then narrower ones,
borough, district, suburb, hamlet, locality, and finally whatever the point
itself is called. The narrow ones matter in the countryside, where there is no
town for several kilometres but there is a hamlet with a name. The first list
stopped at municipality and county, which is why some squares kept a grid
reference even though OpenStreetMap knew perfectly well what was there.

## Roads you know, by area

The coverage grid grouped into 10 km squares, so exploring is broken into
places rather than being one number that only ever goes up. Four tiers per
square, by distance of road driven in it: Been through at 2 km, Driven a fair
bit at 10, Driven a lot at 30, Driven a great deal at 60. Each tier reached is
a standing pot of xp and cannot be lost.

The tiers are named for distance driven because that is all that is measured.
An earlier set called them Scouted, Known, Owned and Mastered, which promises
a share of the roads that exist — exactly the denominator the next paragraph
explains the app cannot have. 78 km of road inside a square holding a city is
a great deal of driving and nothing like all of it, and a tier that says
"Owned" when you have driven perhaps a fifth of a town is simply lying.

Progress is kilometres of distinct road driven inside a square, not a
percentage of it. A percentage needs to know how much road the square holds,
which needs the road network, which the app does not have and cannot get
offline — and most of a 10 km square is fields, so any honest denominator
would pin every region at two or three percent forever. Coverage already
refuses to fake this and so does this.

Squares are built from the coverage cells rather than the raw points, so a
region counts the same distinct road the heat map does and a commute driven
two hundred times counts once. They take the name of the nearest town already
looked up for the fog map, which costs nothing because that lookup has
happened anyway. Where there is no such town — the fog run was cut short, or
the nearest cluster could not be named — the square is looked up on its own
centre instead. Between the two, every square you have driven in gets a name.
A grid reference is not something anyone can read.

Measuring and naming are two halves of one job, so one button does both:
"Measure and name the squares", under the list it fills. It used to stop at
the first half and report "every square is measured" while half the rows still
read as grid references, with the naming on another tab entirely and no way to
reach it from here.

"Name the towns" stays on the map, because what it labels is the map.

### Measuring a square against the map

"Measure the squares", under the list on the Stats tab, asks Overpass for the
total length of drivable road in each square, which gives the denominator the paragraph above says the app does
not have. It is one request per square and about 350 bytes back, because
Overpass sums the length server-side rather than sending every street:

    way["highway"~"^(motorway|trunk|...)$"](bbox);
    make stat total=sum(length());

Only roads you could drive down are counted — no tracks, footpaths, service
roads or car parks. Answers are kept, so a square is asked about once.

Once a square is measured its tier is a real share: Been through at 2%, Driven
a fair bit at 6, Driven a lot at 12, Driven a great deal at 20. Those look low
and are not. Across twenty-one squares measured against the map the shares run
0.2% at the lowest, 2.6% a quarter of the way up, 3.4% at the half, 7.3% at
three-quarters and 15.7% at the top — that best one being Hasselt, 78.7 km
driven of the 499.9 km it holds. So the ladder puts most squares on the first
rung, the well-driven ones on the second, the best few on the third, and
leaves the fourth to be earned: 4 barely touched, 11 been through, 5 driven a
fair bit, 1 driven a lot. A tier at 75% would be one nobody ever reaches.

The share is conservative in a town. Driven distance is counted in distinct
100 m cells and a cell counts once whatever runs through it, so three parallel
streets count once on top and three times underneath. It is fair in the
countryside and an under-read in a city centre.

A bar under the button counts the squares as they are measured, names the one
being asked about and counts the seconds it has been waiting, so a slow square
looks slow rather than looking frozen. A Stop button ends the run after the
square in flight, and everything answered so far is kept.

Squares are asked six at a time. Overpass takes several bounding boxes in one
query and labels each answer, so thirty-three squares cost six requests rather
than thirty-three — and the number of requests is what matters, because the
public servers start queueing you. Asked one at a time, answers went from 2 s
to 20-30 s by the fourth request and squares began falling off the end of the
deadline. Asked six at a time, a request carrying six squares comes back in
about 23 s.

Which squares failed looked like it depended on their names. It did, but only
by accident: a square with no named town nearby is one you barely drove, those
sort last, and last is when the throttling is worst.

A batch that cannot be asked is split in half and tried again, down to single
squares, so one awkward square cannot take five good ones down with it every
time. The deadline scales with the batch — twenty seconds for one square,
nine more for each after — and the server-side allowance sits under it, so
the server gives up before we do and says why.

The public Overpass servers are free, need no key, and are frequently busy;
504 and 429 are normal. When a square fails, the reason is shown rather than
swallowed — "HTTP 504 Gateway Timeout ×8" says the servers are loaded and
trying later will work, where "HTTP 400" would mean the query is wrong and
trying later will not. Overpass reports a timeout two ways: usually an HTTP
status, but under load it answers 200 with no elements and a remark
explaining itself, which would otherwise read as a square holding no road at
all, so that case is caught and reported too. So three mirrors are tried in turn, each answered
square is saved as it arrives, and a square that could not be reached is left
unasked rather than recorded as having no roads — which would have marked
every square the server was too busy for as roadless for ever. Tapping the
button again picks up exactly where it stopped.

A square that has not been measured still shows distance driven, but it is not
given a tier once any other square has a real share. Distance tiers and share
tiers are different scales and side by side they lie: a square with 54.9 km
driven and no denominator filled its bar to the brim next to Hasselt, the best
known square there is, sitting at 16% of the road it actually holds. So an
unmeasured square reads "Not measured" and says what it is waiting for.

With nothing measured at all there is no second scale to be confused with, and
the distance ladder stands on its own.

Two squares either side of a town are both nearest to that town, so the list
showed the same name twice with no way to tell them apart. The closest keeps
the bare name and the others say which side they are on — "Nazareth" and
"Nazareth SW".

No tier means a square is finished, because the app has no way to know what
finished would be.

On 66 drives that is 33 squares touched, the best two past 60 km of road.

## Two cars side by side

The questions you have when you run two cars are which one is thirstier, which
costs more to move, and how much of each you are actually driving. Every one of
those numbers already existed per car; they were just never next to each other.
The Garage shows them in a table as soon as there is a second car, and nothing
at all while there is one.

Only measured figures are compared. An estimate typed into the car record is
shown, greyed and labelled, and can never win a row — declaring a winner
between a guess and a measurement would be worse than saying nothing. A tie
wins nothing either.

A row is marked only where lower really is better, which is consumption and
cost to move. Xp per 100 km is reported and never marked: the old car earns
more because it is old, which is the point of the age bonus and not a virtue of
the car.

## Five more things the stats tab draws

Each of these reports numbers the app already stored and had no way of showing.
Nothing here introduces a new threshold, which is deliberate: every figure is
either measured or plainly labelled as the estimate it came from.

### How you have been driving

`gradeSpread()` has worked out the letter distribution since grading existed
and only ever printed it to the console, so the one place a grade appeared was
inside a single drive's sheet. A letter alone says nothing — a C is only
disappointing if you do not know that C is where almost everything lands.

The ladder is drawn from the same call the console version uses, so the two
cannot disagree. On the 66 recorded drives it reads S 0, A 5, B 16, C 29, D 13,
E 3, median 51, best 82 — the spread the grading section quotes.

Under it the same scores run against the calendar, coloured by letter, with a
seven-drive rolling median through them. A single drive is mostly the road it
was on; the line is what is actually moving.

### Moving, waiting, stopped

`span`, `dur`, `stopped`, `idle` and `lead` are the most carefully reasoned
numbers in the app and none of them had ever reached this tab. The clock work
was visible only as an absence — drives that came out slightly shorter than
they used to be.

The nesting is what makes it readable. `span` is the wall clock from first
movement to Stop, `dur` is `span` minus the long stops, and `idle` sits
*inside* `dur`, so moving time is `dur` minus `idle`. `lead` is before any of
it. The bar shows moving, stopped in traffic, long stops and pauses, and time
sat there after Start, and those four add to the whole time the recorder ran.

Across the backup that is 34 h 39 moving against 3 h 42 stopped in traffic —
ten percent of it, none of which ever stopped the clock.

Drives recorded before `span`, `stopped` and `lead` existed contribute only
what they stored. The bar reports what is known rather than filling the gap
with a guess, which is why the lead band is missing on old data.

### Days you drove

Monday-aligned weeks with month labels, a ring on today, and the streaks
written underneath. `streak()` has paid xp since the day streak existed
without ever being drawn, and "When you drive" folds every drive onto one week,
which by construction cannot show a run of days or the gap that ended one.

The streaks are counted over every drive rather than the chosen period, because
a streak is a fact about your driving and not about the window you are looking
through — the same footing records and borders sit on.

The grid is capped at 53 weeks and at a cell size that still reads as a
calendar: columns are fractions of the width so a full year shrinks to fit, but
a fortnight of history does not turn into a chessboard of 57 px squares.

The Log tab keeps its own six-month strip of the same days. That one is the
plain picture with a legend; this one is the labelled picture with the streaks.

### How long your drives are

The grading anchors rest on the claim that these drives fall into two clumps, a
short commute and a long run, and that claim was nowhere in the app. Now it is
drawn, and it re-checks itself as drives come in: if the shape stops being two
clumps, `GR_KM` is wrong.

Bin width follows the data — 2, 5 or 10 km depending on the longest drive.
Clumps are local maxima at least two bins apart, each holding at least 15% of
the drives, which is the difference between a habit and a handful of odd runs.

A clump is reported at the median of the drives inside it and never at the
midpoint of its bin. A ten kilometre commute landing in a 0–10 km bin is not a
5 km drive, and saying so would be the chart lying about its own data.

On the 66 it reads two clumps, one around 7 km and one around 51 km, with 13 of
them reaching the 55 km where Journey stops paying more.

The median is a bare dashed line and its value lives in the note, because a
label drawn up there lands on top of whichever bar happens to be tallest.

### What it costs

Month by month already draws what you spent, which mostly draws how much you
drove. The question underneath it is a different one: what does it cost to move
the car a given distance, and is that changing. So this is cost per 100 km by
month, and under it consumption per tank against your measured average.

A tank needs two fill-ups. With fewer than two the consumption block stays away
rather than drawing a line through a single point, every figure is labelled as
the estimate from the car record, and the note says what it is waiting for. The
backup has one fill-up logged, so that is exactly what it says.
