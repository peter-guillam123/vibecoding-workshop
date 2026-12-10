# Vibecoding workshop

A 34-slide deck for a 90-minute hands-on workshop on vibe coding and
advanced prototyping in Gemini Canvas. Staff across all departments, no
coding experience assumed.

Live at
[peter-guillam123.github.io/vibecoding-workshop](https://peter-guillam123.github.io/vibecoding-workshop).

The session run by default is now the taster, `slg.html`: 28 slides.
A single hands-on session of about forty minutes, more to try
afterwards, and a three-slide extra on building beyond Canvas. It began as a cut for the Senior Leadership Group, which is
where the file name comes from, and the QR code still points at it. It
carries a map: a rail of parts in every footer, a full map on M, a
contents page, tabs across the twelve builds, and `#N` links to any
slide. The navigation is one script, `deck-nav.js`, which reads the
structure from `data-part` attributes on the slides. The first edition
is kept as `slg-first-edition.html`.

There's an [About page](https://peter-guillam123.github.io/vibecoding-workshop/about.html)
carrying the same story in longer form, plus a diary of what changed and why.

Built from the [Guardian deck
template](https://github.com/peter-guillam123/guardian-deck-template),
second edition. The house rules live in `CLAUDE.md`.

## On a phone

The deck is built for a 1920×1080 projector and doesn't pretend otherwise
on a phone, but below 1024px it strips the decoration so it survives:
the paper grain, the vignette and the shadows come off, and inactive
slides get `content-visibility: hidden` so they do no rendering work.

That grain is an SVG feTurbulence filter under `mix-blend-mode: multiply`,
on every slide. Thirty-four of those, all live in the render tree at once,
is enough to have iOS kill the tab — every browser on iOS is WebKit, and
WebKit is strict about memory.

## The password

The deck sits behind the same light gate as board-and-trust-training.
`gate.js` holds a SHA-256 hash, not the password itself, and an unlock is
remembered for the browser tab.

It's a deterrent, not security: this is a static site, so the slide text
reaches the browser whether or not the gate is answered, and anyone
viewing source can read it. Fine for keeping a workshop deck off the open
web; not a control you'd rely on for anything sensitive.

## Presenting it

Arrow keys or space to advance, R to reset, G to show the grid, Cmd-P →
Save as PDF for a one-slide-per-page export. It is driven entirely by
hand: nothing advances itself and nothing is on a timer.

One slide is meant to sit still: slide 24, the activity brief, which
stays on screen while people work.

**Every prompt card copies on click**, and so do the suggestion cards. Slide 6 sets out the five working rules for the session. That replaces the
"have the prompts open in a notes file" step in the lesson plan's
pre-flight: the deck itself is the clipboard.

## Changelog

### 10 December 2026 - Gemini's model menu, again

Gemini's menu now reads Auto, Everyday help (4 Hydrogen), Deeper
analysis (4 Neon), Code & complex work (4 Carbon), then Thinking
level. The setup slide matches it: step 03 is "Pick the model" (click
the name, which probably says Auto, and pick Everyday help), and the
demo opens on Auto, picks the second line and ends on Hydrogen. The +
menus in the demo are a little narrower so all three panels sit side
by side in print and with reduced motion. Copied from the model slide
in the newsroom AI 101 deck.

### 10 December 2026 - Part 5: beyond Canvas

An opener and three slides before the close, on the Hansard Beat Watcher: a tool for
reporters built by ordinary Gemini chat inside Google Workspace (a
Sheet, an Apps Script, an email and a Doc).

- The conversation, animated: three bubbles arrive in turn, word by
  word, with a typing indicator and a margin note beside each. The
  words are Chris's compressed version of the real chat.
- How it came together: the real Sheet (`images/hansard-sheet.png`)
  beside four steps and the three refinements, and a strip saying what
  it does now.
- What it teaches: four habits on ink, and the Part 3 rule.

Also: a Part 5 row on the contents page, "5 · Beyond Canvas" on the
rail, and the map now lays out one column per part however many there
are. Styles in sections 50 to 52. No timings are shown, because none
were measured.

### 24 November 2026 - Why the site stopped publishing, and the fix

Pushes were succeeding while the live site stayed the same. The deploy
step failed with "No artifacts named github-pages were found": it asks
GitHub for the upload half a second after it finishes, and GitHub had
not always listed it by then. Two wrong guesses came first (a blip;
out-of-date action versions, see the commit that updates them). What
fixed it was measured: 4 failures in 6 runs as it stood, 0 in 6 with a
15-second pause before the deploy step. The pause is now in
`.github/workflows/pages.yml`, and in the deck template. After any
push, check the live page has changed.

### 24 November 2026 - A second Karpathy line

A second yellow slide follows the epigraph: Karpathy's February 2025
post naming vibe coding. Two slides, not one with a timer, so the
presenter chooses the moment and print keeps both. `.epigraph--long`
sets the longer line smaller (section 49).

### 24 November 2026 - The taster becomes the default session

- Cover tag reads The Guardian, not SLG; page title is "Vibecoding
  taster". The "help out" slide for returners is removed (23 slides).
- Setup slide: a third step, "Check the model" (4 Hydrogen, under
  Everyday help), and the demo loop extended to 15 seconds to show the
  model menu. Scoped to `.pf-steps--three` and `.gx--v2`, so the first
  edition is untouched. Model names as of this date; they will change.
- API slide: the exchange loop runs 14 seconds, with the question and
  answer taking three seconds each. A line spells out the acronym.
- Combining APIs: Postcodes.io then Wikipedia (postcode, area name,
  photo and paragraph). Both checked keyless and preflight-clean.

### 12 October 2026 - Give it data you already have

New slide after the Part 2 opener: upload a spreadsheet, point at a
web page, or photograph a piece of paper (a real timetable, name
blurred). Each with a prompt to copy. Ends by setting up the live
feeds. Styles in section 47.

### 12 October 2026 - The second edition becomes the taster

`slg.html` is now the second edition, so the address on the QR code
and in the email opens the new deck. The first edition is kept as
`slg-first-edition.html`. Nothing about the address changes for anyone
arriving: the slide number is only added once the deck is open, and a
plain `slg.html` still starts at the cover.

### 12 October 2026 - Second edition, second pass

The cover's preview of the twelve builds gets its own card, with "No
coding experience necessary" as its foot. The contents page is written
for someone who has never seen the deck. The map is redrawn with more
air, a numeral per part, timings, and a four-to-six-word summary for
each slide (`data-title` on the section) instead of its own text. In
the API animation the app's readout shows question marks until the
answer arrives. The "Now tell it what's wrong" dek, in both editions,
now says you can ask for a change of your own.

### 12 October 2026 - The taster, second edition

`slg-v2.html`: the SLG deck's words, presented with a map. `deck-nav.js`
builds a rail of parts into every footer, a map of every slide on M (or
the Map button), handles `data-goto` jumps and `#N` deep links. New
slides: a contents ledger after the epigraph. Rebuilt: the cover (the
twelve builds, one line at a time), the hook (a mock app assembles once
the prompt has typed), and What an API is (a question goes out along a
pipe, data comes back). Tabs in the kicker of the four pick-one slides.
Arrows on the flow diagrams and the fan's six outputs now stagger in.
Styles in sections 38 to 46 of `styles.css`, all scoped to the second
edition. Word parity with the first edition checked by token diff.

### 5 October 2026 - Every prompt carries its API's address

On a test run the bank holidays prompt failed as written and worked
once Gemini was given the API's address, presumably because it no
longer had to go and look for it. So every build prompt in the SLG
deck now ends with a small grey footnote, "API link: ...", which is
copied along with the prompt. Each link is a working example query,
checked on 5 October. The four-up cards were tightened to make room;
the prompts themselves lost only a point of type size.

### 5 October 2026 - Three builds swapped after test runs in Gemini

Bank holidays and Carbon Intensity made Gemini give up mid-build ("I
don't seem to have access to that content"). Wikimedia pageviews built
but showed "Failed to fetch": that API rejects the permission check a
browser makes when the code adds a header, and Wikimedia's own docs
tell developers to add one. Replaced with Nager.Date public holidays
(pick a country), Open-Meteo air quality, and Wikipedia's featured
content feed, which carries the same most-read list on the host that
already worked for On this day. All the APIs are now checked for that
stricter permission check too, not just a plain request.

### 5 October 2026 - Part 3 becomes the next step

Session two will be about sharing, so Part 3 is now optional: "Taking
the next step", for now, over lunch or another day. Two slides, each
one idea and one example on the same three-box flow diagram. Step one:
one API's answer becomes the next one's question (postcode to
Postcodes.io to Open-Meteo). Step two: hand the facts to Gemini and
show its judgement beside them, built on the same weather app. The
lunch slide and the four-prompt handoff slide went. The running order
and cover now describe session two as sharing. New flow component in
`styles.css`, section 28.

### 5 October 2026 - Twelve builds, not four

The SLG activity is now three slides of four: daily life, news and the
world, money, words and culture. Each prompt names its API in bold,
which made the small API label above each card redundant, so it went.
New sources: TfL, gov.uk bank holidays, Wikimedia pageviews,
Postcodes.io with the UK Parliament Members API, USGS earthquakes,
Datamuse, the iTunes Search API and the V&A. All keyless and
CORS-clean on 5 October. Twelve sources spread 160 people on one office
connection more thinly. Free Dictionary was left out: it timed out.

### 5 October 2026 - A taster for the SLG

New file, `slg.html`, for about 160 people from the editorial and
commercial leadership groups: 40 minutes in one session, around 20 in
another. The full deck is untouched.

Everything is a fixed menu with the whole prompt ready to copy, so
nobody fills in a blank. The meeting-cost app is built together on the
big screen. The activity is one of four complete builds (Wikipedia on
this day, Open-Meteo cycling, Frankfurter currency, UK Carbon
Intensity), which also spreads 160 people across four APIs. The API
explanation is one slide, not three. Session one ends with an
invitation to carry on over lunch and a warning not to share yet.
Session two puts a model inside the app, with one prompt per build in
the same colours, then checks what it wrote, show and tell, sharing
and four takeaways.

New styles at the bottom of `styles.css` (section 27): a 2 × 2 version
of the activity panels, a one-row version of the tweak cards, and a red
"stop" build step. All four APIs were checked keyless and CORS-clean on
5 October. Frankfurter returned errors for a few minutes and recovered;
check it again on the morning.

### 28 July 2026 — Two questions before you share

The sharing slide's single warning became a checklist of two. "Is it
ready to be shared?" is the new one and the more important: building
something that works in twenty minutes is a thrill and is not the same as
having something tested, so check it properly and show one expert before
going wider. "Who should it be shared with?" sharpens the old warning —
named people, and everyone you send it to must already have access to
whatever data is inside it.

### 29 July 2026 — The part you can't trust

New slide 21, straight after the handoff. Everything up to that point
came out of an API, and if the source is sound and the question right, so
is the data. A transformation by a model isn't like that: it can invent,
it smooths the specific into the general, and it's only as good as the
instruction. Four responses — check every transformation, tell it to use
only the data you gave it, feed consistent errors back, and show the
source rather than relying on a warning label.

### 29 July 2026 — Five rules instead of one feature

Slide 6 was a single feature demo: every prompt copies on click, shown
with an animated pointer. That's now rule 01 of five, because the other
four matter more to whether anyone gets stuck. One chat per project,
since the model re-reads the whole conversation every time. A separate
chat for questions, with Canvas off. Canvas is flaky and it isn't you.
And starting again is a legitimate move — you can't argue a drifted
project back, so don't try.

The animated copy demo came out with it, along with its CSS. The Copied
badge still appears inline in rule 01, which is the part that needed
showing rather than telling.

### 28 July 2026 — An epigraph, on the deck's one yellow slide

Karpathy's line from January 2023, "the hottest new programming language
is English", now sits at slide 2 on the only full-yellow slide in the
deck. It could have gone on the orientation slide that follows, but that
slide's hero is the same idea in our own words, and side by side they'd
compete; in sequence the quote states the thesis and the next slide turns
it into a promise. Yellow because the deck already uses it to mark the
bit that matters — this is that gesture at full scale, used once.

### 28 July 2026 — An orientation slide, for people reading it alone

New slide 2. The deck turned out to work as a self-guided tutorial, which
was never the plan, and a reader arriving on their own had no idea what
Canvas was or why it was the tool being taught. It now opens with the
promise (you'll have built something that works, without writing a line
of code), then three columns: what we're using, what it gives you, and
what it isn't — including the honest bit, that Claude Code and its like
go much further, and Canvas is narrower on purpose and already set up,
which is exactly why it's the one to start with. Ends by telling solo
readers to work through in order and click any prompt to copy it.

### 28 July 2026 — Keys, done properly

New slide 30 for the question the session raises and never answers: what
do you do when the API you actually want needs a key? Rule 01 said don't
paste it; this says what to do instead. Ask for a box in the app where
you type your own key each time, so the API is reachable and the key was
never in the code for anyone to extract. And the part worth saying twice:
if you share the app, everyone needs their own key. You never send yours.

### 28 July 2026 — The bug hunt generalised

The Newcastle trick depended on Canvas not thinking of it, and in the
session it increasingly did — apps now often arrive with a disambiguation
list already built in. Slide 17 no longer rests on one reliable failure:
it's four questions to ask of your own app, with the specific searches as
examples inside them rather than as headings. Does it match what you
know; which one did you mean; do the data sources relate; how does it
handle the unexpected. The instruction
above them is what generalises: think about what would trip you up, and
ask exactly that.

### 28 July 2026 — Where the facts come from

Ran the workshop, then added the slide it turned out to need. New slide
10 opens Part 2 by ruling out the shortcut nobody had thought to rule
out: letting the model supply the data itself. An app built on what it
already knows might be fine, but neither you nor it can tell which parts
are current. Two responses, each with a worked example — send it looking
for a source first (the gov.uk entry-requirements page rather than its
own recollection of visa rules), or hand it something you already have
and can vouch for. It ends on the part that matters: both still need
checking, because choosing your source makes it verifiable, not true.

It also does a job the deck was missing structurally. Part 2 previously
jumped straight from "your app lives in a bubble" to "here is an API",
skipping the obvious question in between.



### 27 July 2026 — Internal data ruled out

Built a slide offering the Google Sheet route for internal numbers, then
removed it. Recording the finding so it doesn't get re-researched: the
Sheets gviz and CSV endpoints are CORS-clean and served no-cache, so a
linked sheet genuinely is live on reload while pasted data is baked in.
But the endpoint refuses credentialed requests, so the sheet must be
readable by anyone with the link — the "only people who already have
access" safeguard can't be enforced by Google's permissions at all. Not
a workable trade for internal data, so it's off the table.

### 27 July 2026 — The prompts are clickable, and now the deck says so

Click-to-copy has been in since the first build with nothing to announce
it. New slide 4 demonstrates it: a real prompt card, a pointer that
drifts in and clicks, and the Copied badge coming up on a loop. The six
suggestion cards on slide 7 are now copyable too, since they looked
exactly like something you'd want to paste. The script strips display
quote marks so the clipboard gets the sentence, not the typography.

### 27 July 2026 — Choosing an API moves to Part 4

Part 3 was modelling the build and also teaching people how to choose an
API, which is a different job done at a different moment. The two matrix
slides and the discovery prompts now open Part 4: your turn, here are
twelve that work, here's how to find your own, here's the brief. Part 3
is three clean beats — build it, add a second source, hand it to the
model — and the awkward "beat 2½" is gone.

### 27 July 2026 — Explaining the API bit properly

Two Part 2 slides assumed knowledge the room doesn't have. The raw JSON
slide now states the question in English before showing the answer, and
sets a plain reading of the response beside it: quote marks mean text,
no quote marks means a number you can calculate with, two letters fetch a
flag, coordinates can be handed to a weather API. The safety briefing
drops its unhelpful title, opens by naming what "keyless" has meant all
along, and gives rule 01 the room it deserves — what a key is, why they
exist, and a never/instead couplet on not letting one end up in the code.
Rule 02 gains the line that you can ask Gemini to explain an API's limits
before you build. The standalone "doesn't Gemini need a key?" slide is
gone; its useful half is inside rule 01. Deck is 31 slides.

### 27 July 2026 — A vaguer prompt, on purpose

The hook prompt was a specification, so everyone would have built the
same app. It is now one sentence: "Create an app that calculates the cost
of a meeting." Thirty people, thirty different apps, thirty different
sets of assumptions to notice. Slide 5 gained a "what you'll see" row and
an instruction to actually use the thing and judge what it decided
without asking. Slide 6 took everything the old prompt specified and
turned it into a menu of six moves to say next, one at a time.

Also fixed on the way: the solo prompt slides were laid out with
`display: block`, so the gap between stacked prompt cards never applied
and the content sat top-aligned instead of centred.

### 27 July 2026 — Canvas is two clicks down, not one

The pre-flight slide sent people to the + button to find Canvas. It isn't
there: the path is +, then More tools, then Canvas, and a Canvas chip
appears next to the prompt box once it's on. Fixed on slide 2 and on the
Part 1 opener, which had inherited "click the Canvas icon" from the
lesson plan. The chip is the bit worth naming, because it's a
confirmation signal thirty people can check at a glance.

### 27 July 2026 — First build, and an API matrix that needed rescuing

Thirty-two slides following the lesson plan's six parts, with a
participant pre-flight added at the front and an appendix of every
prompt at the back.

The interesting part was the pre-flight the plan asks for. I click-tested
all twelve APIs in the matrix before writing a single slide, and two of
them were broken.

**REST Countries was dead.** It returned a deprecation notice rather than
data, and the v5 that replaces it answers `Authorization key required.`
That is a problem well beyond a broken link, because REST Countries was
the API the plan modelled live in Part 3, and it supplied both the
base-build prompt and the LLM-handoff prompt in the appendix. Its
replacement also breaks the workshop's own first safety rule, which is
never to paste a key into Canvas.

The fix is a pairing rather than a swap. Open-Meteo's geocoding endpoint
gives the structured half - country, population, timezone, coordinates,
and the two-letter code that fetches a flag from flagcdn - and Wikipedia's
summary endpoint gives the human half, a photograph and a paragraph of
prose. Both keyless, both CORS-clean. Modelling them one after the other
adds a beat the plan didn't have: watch me add a second source with one
sentence. It also sharpens the closing line, because you can now point at
each half on screen while saying that the API gives you the facts and the
model gives you judgement.

It came with a gift. Type "Newcastle" and it breaks every time:
Open-Meteo confidently returns Australia while Wikipedia hands back a
disambiguation page with no photo. That is a reliable, unfrightening bug
to run the panic-button prompt against, instead of waiting to be
ambushed by a random wobble, and it makes a properly journalistic point
about two sources quietly disagreeing. It has its own slide.

**Frankfurter would have failed in the browser.** `api.frankfurter.app`
301s to `api.frankfurter.dev/v1/`, and the redirect response carries no
`Access-Control-Allow-Origin`, so a browser blocks it before it ever
reaches the working endpoint. The matrix now carries the destination URL.

Two smaller gaps in the plan got closed on the way. The safety briefing
promised three points and listed two, so the missing third - a public
link is public - is restored as rule 03, and it now bookends properly
with the sharing slide in Part 6. And the plan never answered the
question someone always asks, which is why we say never paste a key and
then ask everyone to call Gemini from inside their app. That has its own
slide now, immediately after the rules, rather than a raised hand
halfway through Part 3.

The optional extra I added without being asked: a participant pre-flight
at slide 2. Three checks, two minutes, at 00:00. The plan's pre-flight
was facilitator-only, and the likeliest way to lose a workshop is
finding out at the halfway mark that four people can't open Canvas at
all.

New components in `styles.css`, appended at the bottom per the template
rules: the activity brief lifted from the Board and Trust deck's slide
25, a compact two-column options ledger, the three-column API ledger, a
JSON specimen panel, and the holding slide. One new file,
`prompt-copy.js`, for the click-to-copy prompts.

Checked at 1920×1080 across all 32 slides: no body overflow, no
horizontal overflow, no console errors. The appendix stacks and the
second matrix slide needed a tighter setting to fit, which is in the
stylesheet as a measured correction rather than a guess.
