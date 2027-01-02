# HopeScore

A single-file chord/lyric chart viewer and editor for a worship team's weekly
setlist, hosted on GitHub Pages. No backend, no build step, no framework —
`hopescore.html` is the entire app (inline `<style>` + `<script>`), served
as a static file. `index.html` just redirects to it, and `sw.js` is a
service worker for offline/PWA support.

Read this file before making changes. It covers the data model, the publish
flow, and several non-obvious traps that have each cost real debugging time
in this project's history — they're flagged explicitly so you don't
rediscover them the hard way.

## If you just forked this repo for your own team

Do these **before** anything else, in order:

1. **Enable GitHub Pages on your fork.** Repo Settings → Pages → Deploy
   from branch → `main` / root. This is a manual step in GitHub's web UI;
   no amount of editing the repo does this for you.
2. **Decide what to do with the seed data.** The file ships with one
   team's actual songs and weekly setlists baked in (see "Seed data" below)
   as a working example. Either replace it with your own songs or clear it
   out — see that section for how.
3. **Rename the app** if you want your own team's name instead of
   "HopeScore" — it appears in the `<title>` tag in both `hopescore.html`
   and `index.html`, and in the publish commit message template
   (`` `Update songs & setlist from HopeScore app...` `` in section 9).
   Cosmetic only, safe to change anytime.

That's it — **you don't need to touch the publish target.** `hopescore.html`
has two override constants in the "9. GitHub publish" section near the
bottom of the script:
```js
const GH_REPO_OWNER_OVERRIDE = '';
const GH_REPO_NAME_OVERRIDE = '';
const GH_FILE_PATH = 'hopescore.html';
```
Left blank (the default), `GH_REPO_OWNER`/`GH_REPO_NAME` are inferred from
`location.hostname`/`location.pathname` at load time — GitHub Pages URLs are
predictable enough (`<owner>.github.io/<repo>/...` for a project page, or
just `<owner>.github.io/` for the one user/org page per account) that the
page can read its own owner/repo back out of where it's actually hosted, no
constant to edit and no network call needed. The branch doesn't need
figuring out either — the GitHub Contents API already defaults to the
repo's own default branch whenever a request omits `ref`/`branch`, so the
code just omits it. Fork, enable Pages, and publish already points at
*your* repo.

The only setup this can't see through is a **custom domain** (a `CNAME`
file) — there's no owner/repo encoded in an arbitrary hostname, so it falls
back to the original `zzerross`/`hopescore` default and you'll need to fill
in the matching `*_OVERRIDE` constant yourself. If you skip that step on a
custom domain, `publishToGithub()` hard-blocks publishing rather than
risk writing to the wrong repo — see "Known traps" below for exactly when
that guard fires and why it has no bypass.

Everything else below is context for actually working on the code, not more
one-time setup.

## Architecture

- **One file is the app.** All CSS is in one `<style>` block, all JS in one
  `<script>` block at the bottom, both inline in `hopescore.html`. There is
  no bundler, no npm install, no transpilation — edit the file directly and
  reload the browser.
- **No backend.** The "server" is GitHub Pages serving this static file.
  "Publishing" a change means committing a new version of `hopescore.html`
  straight to the repo via the GitHub REST API, called directly from the
  browser with a user-supplied personal access token (see "Publish flow"
  below). There is no server-side validation, auth, or database anywhere.
- **Offline support** comes from `sw.js`, a network-first service worker
  that caches `hopescore.html`/`index.html`/`./` and falls back to the
  cached copy only when the network is unavailable.
- **The script is organized into 10 numbered sections** (search for
  `/* ====` comment banners), in this order: 1. Chord theory (note math,
  transpose, Nashville numbers) · 2. Parser (plain text → blocks) ·
  3. Column realignment · 4. Storage · 5. Small UI helpers (modal, toast,
  router) · 6. Chart renderer (shared by song view + Present mode) ·
  7. Views (home/song/edit) · 8. Present (fullscreen) mode · 9. GitHub
  publish · 10. Init. Grepping for the section title is the fastest way to
  orient yourself.

## Data model

`STATE` is one in-memory object, persisted to `localStorage` on every
change via `saveState()`. It has five top-level keys, and they are **not**
treated the same way:

- `STATE.songs`, `STATE.setlists` (keyed by date, `"YYYY-MM-DD"`),
  `STATE.printPrefs`, `STATE.setlistKeyOverrides` (keyed by date, then
  songId — see "Per-date key overrides" below) — **publishable**. These
  are meant to be shared across the whole team, and flow through the
  publish pipeline described below.
- `STATE.settings` — **device-local only, never published.** Per-device
  preferences: font size, line spacing, Present theme, video player size,
  etc. Many of these are bucketed per-song-per-view (e.g. `fontSizeBySongView`
  keyed by `"chords:<songId>"` vs `"prompter:<songId>"`) so a vocalist's
  Prompter screen and an instrumentalist's Chords screen remember their own
  size independently.

### Seed data

The four publishable fields are seeded from constants baked directly into
`hopescore.html`, inside `seedState()` (section 4, Storage), bounded by
marker comments the publish code searches for and rewrites verbatim:

```
/* SEED_SONGS_START */ ... /* SEED_SONGS_END */
/* SEED_SETLISTS_START */ ... /* SEED_SETLISTS_END */
/* SEED_PRINT_START */ ... /* SEED_PRINT_END */
/* SEED_SETLIST_KEY_OVERRIDES_START */ ... /* SEED_SETLIST_KEY_OVERRIDES_END */
```

To start your team with an empty library, replace the `seedSongs` array
with `[]` and `seedSetlists` with `{}` inside those markers (printPrefs can
stay as-is — it's just default print layout settings; `seedSetlistKeyOverrides`
is already `{}` by default). Don't touch the marker comments themselves;
`publishToGithub()` does a literal string search for them.

### Per-date key overrides

A specific date's setlist can show a song in a different key than the
song's own registered one — e.g. the vocalist that week sings "Build my
life" in A even though it's registered as B — without touching the song's
own data, so every other date's setlist still uses its real key.

- **Data**: `STATE.setlistKeyOverrides[date][songId] = {semitone, isMinor,
  preferFlat}`. Publishable, merged the same way setlists themselves are
  (`mergeSetlistKeyOverridesForPublish()`, section 9) — keyed by (date,
  songId) rather than ordered array membership, so two editors setting
  different songs' overrides, even for the same date, don't clobber each
  other. Helpers near `songKeyLabel()` (section 1): `setlistKeyOverride()`,
  `effectiveSongKey()`/`effectiveSongKeyLabel()`/`effectiveSongKeyValue()`
  (fall back to the song's own key whenever there's no override), and
  `setSetlistKeyOverride()` (writes one, or clears it — both on an
  explicit reset and when an editor picks exactly the song's own key again,
  so a no-op override never sits in published data pretending to be real).
- **UI**: on the home view's setlist row (`paintSetlist()`, section 7), the
  key pill shows the *effective* key (override if set, else the song's
  own) to everyone — it's about what key is actually correct for this
  performance, not a personal Transpose preference. Only an editor can
  click it (`openSetlistKeyOverrideModal()`) to change or reset it; a
  viewer still sees the result, just can't open the modal. The library
  list's own pill (`paintLibrary()`) is intentionally untouched — it shows
  the song's base key regardless of date, since it isn't scoped to one.
- **Where it's applied**: `defaultSongViewPrefs(song, date)` seeds the
  song view's and Present's per-song Transpose prefs (`songViewPrefs`) to
  the override, pre-transposed, the first time that song is opened this
  page-load — from the regular song view (`route.date`) or from Present
  (`presentDate`, set by `openPresent()`'s new third argument). Since
  `songViewPrefs` is an in-memory, per-songId (not per-date) cache that
  already doesn't react to anything else changing mid-session either (see
  its own declaration comment), re-opening the *same* song from a
  *different* date later in the same page session keeps whatever was set
  the first time rather than re-deriving a fresh default — a narrow,
  accepted edge case, not something new introduced by this feature.
  **Print now includes this too, as of a later fix — see below.** (It was
  originally excluded for the same reason general Transpose mode still is:
  the print view had no transpose concept at all. A per-date key override
  turned out to be a narrower, different thing worth fixing on its own —
  see "Print now honors a per-date key override" further down.)

### Key/chord display modes

`makeTransform(mode, base, target, showNumbers)` (section 1, Chord theory)
is the one place every read-only view's chord rendering funnels through —
it returns a single `(chordToken) => string` function, applied per chord
token by `renderBlocks()`/`realignPair()`/`realignChordOnly()` (section 3).
`mode` is three mutually exclusive options, picked via the `#modalModeSeg`
segmented buttons in the song view's/Present's key modal
(`openKeyModeModal()`, section 6):

- `original` — `transposeChord(t, 0, base.preferFlat)`: the song's own
  key, just respelled per its `preferFlat` choice.
- `transposed` — `transposeChord(t, shift, target.preferFlat)`: shifted to
  the chosen target key.
- `nashville` — `toNashville(t, base.semitone)`: scale-degree numbers
  relative to the song's own key (never the Transpose target — a
  Nashville number represents the chord's *function*, which doesn't
  change just because you transposed the actual letters).

`showNumbers` is a separate, independent boolean (the modal's "Also show
Nashville numbers" checkbox, disabled/irrelevant when `mode` is already
`'nashville'`) — **not** a 4th mode. An earlier version made "number +
chord together" its own standalone 4th mode (`nashvilleChords`, labeled
"Both" in the toolbar), but that only ever overlaid numbers onto the
song's *original* key — switching to Transpose dropped the numbers
entirely, reported directly as a real gap: wanting to read a song
transposed into whatever key it's actually being played in, while still
seeing each chord's Nashville number for reference, not having to choose
one or the other. Decoupling them fixes that: `showNumbers` combines with
*either* `original` or `transposed` (e.g. transposed to E with numbers on
renders `"3m:F#m"` — `3m` is the function relative to the song's own key,
`F#m` is the actual transposed chord to play). When `showNumbers` is true,
the transform still reuses the exact same column-realignment machinery
every mode already relies on — `"<number>:<chord>"` is deliberately one
wider plain-text token, not a real HTML superscript, so no new alignment
logic was needed. Skips combining for anything `toNashville()` didn't
recognize as a real chord (bar lines, `N.C.`, `///`, `x2`, etc. — detected
via `num === t`, i.e. `toNashville` returned the token unchanged, the same
fallback those tokens already hit normally) so those render as themselves
instead of a nonsense `"N.C.:N.C."` duplicate. `songKeyBadgeText()`
deliberately does **not** reflect `showNumbers` at all — the badge just
reads `"E"` whether numbers are on or off for a transposed-to-E song; a
`"+1-7"` suffix was tried and dropped, since the numbers are already
visible in the chart itself the moment they're on, so the badge would
just be repeating something already in view, not surfacing new
information.

**Pre-existing quirk this combined display made visible enough to fix**:
`toNashville()` used to concatenate `NNS_TABLE[diff] + qual` with no
separator — for a chord whose quality suffix starts with a digit (`G7` in
key of C: scale degree `5` + quality `7`), that read as `"57"`, one
two-digit number instead of "5, dominant 7th" (worse for `Bb7`: degree
`"b7"` + quality `"7"` → `"b77"`, doubly ambiguous since the degree
itself can also end in a digit). Plain Numbers mode always had this;
showing the number right next to the real chord name just made it hard
to miss. Fixed by inserting a `-` only when `qual` starts with a digit
(`/^[0-9]/.test(qual)`) — `G7` → `"5-7"`, `Bb7` → `"b7-7"` — while a
letter-leading quality (`m`, `sus`, `maj`, `dim`, `aug`, ...) stays
exactly as before (`"2m7"`, `"5sus4"`), since those were never ambiguous
without a letter already separating the two parts. Applies everywhere
`toNashville()` is used, not just the combined display — plain Numbers
mode's own long-standing glued-digits problem (this surfaced for real on
the seed data's own `"Holy is The Lord"`, a G2 chord in key D rendering
as `"42"`) is fixed by the same one change.

### Melody-note / lone-optional-chord rows render a shade paler

A chord-only row that's wrapped end to end in its own outer parens —
a melody/single-note (단음) cue like `( F# - G - A - C# D | F# )`, or a
single optional chord alone on its own line like `(Edim)` — reads as
secondary, not the main progression to actually play. `computeSongRows()`
(section 6) flags this with a `melody: true` field on the row object,
detected on the row's own already-rendered text (`b.chordLine.trim()`
starting with `"("` and ending with `")"` — checked post-transform, so it
holds regardless of Original/Transpose/Numbers mode) — a row with *some*
chords in parens and others not (e.g. `"G (Edim) D"`) is correctly left
alone, since only the two outermost characters are checked, not every
token. `rowToLineEl()` (the one function every read-only view funnels
through to turn a row into a DOM element — Chords, Present, and Print all
call it) adds a `row-chord-melody` class alongside the row's normal
`row-chord` class when this flag is set; the CSS for it is one rule,
`opacity:.62` and nothing else, deliberately not a new hardcoded color —
it just fades whatever `.row-chord`'s color already resolved to (light
mode's blue, dark mode's lighter blue, Present's black-theme blue, print's
blue), so one rule covers every theme/view combination instead of needing
a separate override in each. `wrapRows()`'s single-long-row wrap branch
(used by the print view's column layout, and by the on-screen Chords/
Present layout when Auto-fit has to wrap an outlier-wide line) carries
`melody` through onto each wrapped segment — easy to miss, since that
branch rebuilds a fresh row object per segment rather than reusing the
original, and dropping the field there would make a wrapped continuation
line of a melody row suddenly render at full opacity.

A full-library audit of which rows this flags turned up two more real
cases beyond the melody-note lines it was built for: a bare repeat-count
annotation written as its own row, `"(x4)"`/`"(x2)"` (seed songs "Our God
is an awesome God" and "Lion and the Lamb"). Left as-is rather than
special-cased out — a repeat count is exactly the same kind of secondary,
not-actually-a-chord-to-play annotation this was built to de-emphasize, so
fading it slightly is consistent with the rule's own intent, not a
mis-fire.

### Bar-notation measures with one chord held the whole bar drop their slashes on display

`"| F / / / |"` reads exactly the same as `"| F |"` — the slashes are
just marking that F is held for the rest of the bar, not adding any
information once there's nothing else in that bar to distinguish it
from. `"| Bb / / F/A |"` is different: a real chord change partway
through the bar, where the slashes are doing real work marking *where*
in the bar it happens, so those stay exactly as typed. Requested
directly as a two-part rule: collapse the holds when a bar has exactly
one distinct chord in it, keep them when a bar has more than one. A
third case was added right after, from the same conversation: `"| / / /
A |"` — the chord landing on the *last* beat instead of the downbeat —
also carries real timing information (a pickup/anticipation into the
next bar) and must stay exactly as typed too, even though it's still
only one distinct chord; only a bar that *starts* on its one chord
(`"chord, then holds"`, never `"holds, then chord"`) collapses.

`simplifyBarNotationTokens(tokens)` (section 3, right before
`renderBlocks()`) implements this, called from `renderBlocks()`'s
`chordOnly` branch only (bar notation never appears in a chord+lyric
`pair` — lyrics don't pair with bar lines). It groups a chordOnly row's
tokens into bars by `BAR_LINE_TOKENS` (`|`, `||`, `|:`, `:|`, `||:`,
`:||`), and for each bar collapses it to just its one chord only when
*all three* hold: it contains at least one hold token (`MULTI_SLASH_RE`,
the same "any run of `/`" check `isChordToken()` already uses), exactly
one distinct non-hold chord, and that chord is the bar's own *first*
token (`startsOnChord`) — not preceded by a hold. A bar with two or more
distinct chords, zero chords (a pure hold-over bar like `"| / / / / |"`,
continuing whatever the previous bar was — nothing to collapse *to*), a
chord arriving after a hold instead of before one, or already just a
bare chord with no hold tokens at all, passes through completely
unchanged.

**Purely cosmetic and always-on, never touching the stored chart text**
— the same principle Transpose/Nashville/the melody-row fade above all
already follow: `blocksToText()`/`transposeBodyText()` (what the
"Transpose chart" button rewrites the body to) call `realignChordOnly()`
directly and never go through this, so what the editor typed stays
exactly as typed; only the read-only render pipeline
(`computeSongRows()` → `renderBlocks()` → Chords/Present/Print) ever
shows the simplified version.

**A trap worth knowing if you touch this again**: the column
recomputation this does *after* deciding what to drop
(`simplifyBarNotationTokens`'s own tail, rebuilding left-to-right with a
plain single-space gap, since the dropped tokens make the originally
typed columns meaningless) must only run when something was actually
simplified — an early version always rebuilt columns the moment a row
had *any* bar-line token in it at all, regardless of whether any bar
qualified for collapsing. That quietly tightened the typed spacing on
rows with nothing to simplify too — caught for real against the seed
library: `"I Speak Jesus"`'s own `"| D/F#        | x2 | G2         | D  |"`
(no single-chord-plus-hold bar anywhere in it) had its whitespace
rewritten for no reason before an `anySimplified` flag was added to make
the whole function a hard no-op (returns the original `tokens` unchanged)
whenever nothing actually qualified.

**This never even runs on a row that parseBody() misclassifies as
something other than `chordOnly`** — confirmed for real on "Always On
Time"'s own `"Instrumental 1"` bar line, which looked like this feature
simply wasn't working for it, when the actual cause was upstream: the
line right after it, `"BRIDGE (4X)"`, wasn't recognized as a section
header at all (see the `SECTION_WORD_RE` parenthesized-suffix gap in
"Known traps" below), so `parseBody()` paired the chord line with it as
a fake "lyric" instead of leaving it as its own `chordOnly` block — and
`simplifyBarNotationTokens()` is only ever called from the `chordOnly`
branch. If this feature ever looks like it's "not working" for a
specific line again, check what *type* of block `parseBody()` actually
produced for it before assuming the bug is in this function.

### Chords/Parts/Lyrics show-hide toggles: present in Chords view and Present, not Print

Present has always had `Chords`/`Parts` toolbar buttons
(`getPresentShowChords()`/`getPresentShowSections()`, device-wide
`STATE.settings`) to drop chord rows (and the title/description, since
they're either shown elsewhere or just clutter for lyrics-only reading —
`filterPresentRows()`, section 8) or section-label rows for a lyrics-only
reading mode. The regular Chords view (`renderSongView()`) didn't have an
equivalent until it was pointed out as an inconsistency — ironic for the
view literally called "Chords," having no way to hide them. Added
`getSongViewShowChords()`/`getSongViewShowSections()` (next to Present's
own, same device-wide-not-per-song shape) and two toolbar buttons
(`#songChordsToggle`/`#songSectionsToggle`), reusing `filterPresentRows()`
directly in `repaint()` rather than writing a second filter — it was
already a generic `(rows, showChords, showSections) => rows` function
despite the Present-specific name, nothing about it was actually tied to
Present.

Deliberately **not** replicated: Present also switches its font-size
*bucket* to `'prompter'` (bigger default size) when chords are hidden,
treating chords-off as a dedicated stage-prompter mode (see
`paintPresent()`'s own `fontView` switch). The Chords view's toggle
doesn't do this — it stays on the single `'chords'` bucket regardless,
only filtering which rows render. Revisit this (and the symmetric
question of whether `getSongViewShowChords()`/`getPresentShowChords()`
should actually be the *same* setting rather than two independent ones)
if it turns out people expect the two toggles to behave identically, not
just look identical.

**A third toggle, `Lyrics`, was added the same way** — requested directly
for accompanists reading chords on a small phone screen, who want the
progression without the words taking up space. It's the mirror image of
the existing `Chords` toggle rather than a new mechanism:
`getPresentShowLyrics()`/`getSongViewShowLyrics()` (same device-wide-not-
per-song shape, default `true`) and `#presentLyricsToggle`/
`#songLyricsToggle` buttons next to `Parts` in both toolbars.
`filterPresentRows(rows, showChords, showSections, showLyrics)` grew a
fourth parameter, checked with `r.cls.split(' ').includes('row-lyric')`
(not a strict `r.cls === 'row-lyric'`) since a whole-line YouTube link row
is `'row-lyric row-link'` (two classes) and a strict check would miss it.
Every existing caller of `filterPresentRows()` had to be updated for the
new fourth parameter, including the two print callers
(`renderPrintSongAt()`/`searchAutoPrintLayout()`), which now pass a
hardcoded `true` — print still has no lyrics-only/chords-only concept at
all (see below), so this just keeps their behavior unchanged rather than
silently defaulting `showLyrics` to `undefined` (falsy) and hiding lyrics
in print by accident. Deliberately **not** given its own font-size bucket
the way chords-hidden gets `'prompter'` — stays on whatever bucket
`showChords` already picked, the same minimal choice already made for the
Chords view's own `Chords`/`Parts` toggles above (no evidence yet that
chords-only reading wants a different default size than normal reading;
revisit if that turns out wrong).

**Hiding lyrics leaves bare chord lines hard to read — with no lyric
line's spacing underneath to anchor the eye, a wide run of plain blank
space between two chords (`"C            Dm7"`) gives no visual cue of
how much space is really there.** A first cut tried keeping the lyric row
around as a faint, periodic `"."` placeholder instead of dropping it
(`makeLyricGhostText()`) — corrected directly: the whole point was to
*remove* the lyric line for a small screen, not decorate it, so dotting
it was solving the wrong row. The real fix dots the **chord** line's own
gaps in place instead: `dottedChordGapsHtml()` (next to `rowToLineEl()`)
walks the chord row's text and turns every 3rd space character (counted
across the whole line, not reset per gap) into a `.chord-gap-dot`-wrapped
`"."`, leaving every other character — the chord text itself — untouched
(just HTML-escaped); `.chord-gap-dot{opacity:.35}` fades the dots to read
as a spacing guide, not part of the chord name. `filterPresentRows()`
drops lyric rows entirely when `showLyrics` is false (a whole-line
YouTube link row included — no special case needed there anymore) and
sets a `gapDots` flag on `row-chord` rows instead; `rowToLineEl()` checks
that flag to render via `dottedChordGapsHtml()`'s HTML instead of plain
`textContent`. `wrapRows()`'s single-long-row wrap branch has to carry
`gapDots` through onto each wrapped segment the same way it already
carries `melody` — the same trap documented for `melody` above, just
with a second field now. Both Chords view and Present pick this up
automatically through the shared `filterPresentRows()`; print is
unaffected since it always passes `showLyrics: true`.

Print remains deliberately excluded from all three toggles — same
reasoning as it being excluded from the key/chord display modes above:
giving Print a lyrics-only, chords-only, or parts-only mode would be a
new capability for a view that currently just prints the chart as
written, not an extension of something it already has (print already has
its own `showChords`/`showSections` in `printPrefs`, team-published
rather than device-local, but that's a batch-wide printed-output setting
answering "do we want chords on the printed sheet at all," not the same
decision as toggling a single live view mid-read).

### Default line spacing lowered to 1.15x

`LINE_SPACING_DEFAULT` (`{chords: ..., prompter: ...}`, next to
`getLineSpacing()`/`setLineSpacing()`) was `1.45` for both buckets;
changed to `1.15` for both, requested alongside the `Lyrics` toggle above
(more legible chords packed into less vertical space matters most on
exactly the small-phone screen that toggle targets). Only changes the
*default* — a device/song that already has its own stored line-spacing
value (`STATE.settings.lineSpacingBySongView`) is untouched, same as
every other per-song-per-view default in this app. Print's own line
spacing (`STATE.printPrefs.lineSpacing`, `PRINT_PREFS_DEFAULT`) is a
separate, already-published setting and wasn't touched.

### Key/mode picker: now shared between the Chords view and Present

The same inconsistency sweep that found the Chords/Parts gap above also
found that Present had no way to change Original/Transpose/Numbers/Both
mode at all — only the regular Chords view had a key badge. Changing mode
while presenting meant leaving Present, finding the song in the Chords
view, changing it there, and re-entering Present, awkward for something
that's genuinely a live, in-the-moment decision (a worship leader
realizing mid-set they want Numbers up on screen).

Fixed by extracting what used to be a nested `openKeyModal()` inside
`renderSongView()`'s own closure into two standalone functions, next to
`computeSongRows()` (section 6, "shared by song view + Present" — this is
exactly the kind of thing that section is for): `songKeyBadgeText(song,
prefs)` (what a badge should read) and `openKeyModeModal(prefs,
onchange)` (the actual picker — `prefs` is whichever `songViewPrefs`
entry the caller is showing, mutated in place; `onchange` runs after
every change so each caller updates its own badge and repaints however
it needs to, without the modal itself knowing which view opened it).
`renderSongView()` now just calls these with its own `prefs`/`syncModeUI`;
Present gained its own `#presentKeyBadgeBtn` (wired once at module scope,
like its other toolbar controls, looking up the current song fresh via
`presentQueue[presentIdx]` on each click) calling the same
`openKeyModeModal(prefs, paintPresent)`.

Because both views read and write the exact same `songViewPrefs[song.id]`
object (see "Per-date key overrides" above for why that cache is per-
songId, not per-view), changing mode from Present is visible in the
Chords view too if you later open the same song there this session, and
vice versa — a feature, not a bug: it's one shared "how is this song
currently being read" preference, not two independent ones that happen
to look the same.

### Present's Close button sits first in the toolbar, not last

`.present-top` is a horizontally-scrolling flex row (`overflow-x:auto`,
every button `flex-shrink:0`) specifically because it has to fit on a
narrow phone screen without any one control getting silently clipped —
see the `.present-title` comment just above `.present-top` in the CSS for
the real bug that shape was built to avoid (a long title that wrapped
instead of shrinking used to push the Prompter toggle, font +/-, and part
of Close off the edge with nothing to scroll them back into view). Close
used to be the *last* child in that row, which put the one button every
other control's overflow risk lands on exactly where that risk is
highest. Moved to be the *first* child instead (`#present .present-top`'s
markup, right after the opening tag) — now it's always the first thing in
view regardless of how much the rest of the toolbar scrolls, never the
thing that needs scrolling to reach. Purely a DOM-order change; nothing
about `closePresent()` or the button's own styling needed touching.

### The song editor's live Preview panel defaults to collapsed on a narrow/portrait screen

`.editor-grid` (`renderEditView()`, section 7) is a two-column CSS grid —
the form on the left, the live chart Preview on the right — that already
collapses to a single column under `@media (max-width:860px)` so it still
fits a phone at all. But collapsing the *columns* just turns them into two
stacked *rows* instead: the whole form, then the whole Preview panel
underneath it, both still fully visible at once. On an actual portrait
phone that's still too cramped to be useful — requested directly, with the
exact phrasing "default to 1-row view; especially since a 2-row layout on
a portrait phone is too narrow." Nothing about the two-column desktop/
tablet layout was ever in question — there each half already has real
width to itself side by side, so the complaint and the fix are both
specific to the already-collapsed single-column case.

Fixed by adding a `#btnTogglePreviewEdit` button (`.preview-label-row`,
next to the existing `.preview-label`) that shows/hides the Preview
panel's `.chart-card` via a `collapsed` class on `#previewPanelEdit` —
CSS-hidden (`#btnTogglePreviewEdit{display:none;}`) and inert unless JS
decides it's needed. `renderEditView()` checks the exact same breakpoint
`.editor-grid`'s own media query already uses
(`window.matchMedia('(max-width:860px)')`, kept as one named constant,
`NARROW_EDITOR_QUERY`, specifically so the two never silently drift apart)
once at render time: narrow — reveal the button and start collapsed
("1 row," editor only); wide — leave the button hidden and the panel
expanded, identical to before this existed. This is a one-time check, not
a resize listener — orientation changes happen between editing sessions on
a phone, not while actively typing, so re-rendering the editor (which
already happens on every navigation) is enough; revisit only if that
assumption turns out wrong in practice.

**Trap worth knowing if you touch this again**: `refreshPreview()` reads
`previewCard.clientWidth`/`getBoundingClientRect()` to lay the chart out —
both read back as `0` while the card is `display:none`, so every `input`
listener firing while collapsed would otherwise burn a wasted
`layoutChart()` pass against a box nobody can see (harmless today since
it's genuinely a no-op on a hidden element, but still wasted work on every
keystroke). Guarded with an early return
(`if (previewPanel.classList.contains('collapsed')) return;`) at the top
of `refreshPreview()`; the toggle handler calls `refreshPreview()` itself
right after removing the `collapsed` class, so the chart is laid out fresh
against real dimensions the moment it's actually shown rather than
reusing whatever (meaningless) measurement happened while it was hidden.
Also setting the button's `display` via `.style.display = ''` to "unhide"
it does **not** work the way it looks like it should — that only clears
an *inline* override, and since the hidden state here is a stylesheet
rule (`#btnTogglePreviewEdit{display:none;}`), clearing the inline style
just falls back to that same `none` again. Has to be set to the button's
actual intended display value instead (`'inline-flex'`, matching
`.iconbtn`'s own CSS `display`) — caught by a direct Playwright check
(`getComputedStyle(btn).display`) before shipping, not assumed safe from
reading the code alone.

**Follow-up, reported within the same conversation**: the collapse above
only addresses the *stacked-rows* problem on a narrow/portrait phone. On
an actual wide PC/desktop screen -- where `.editor-grid`'s two columns
already sit side by side, never stacked, and the toggle above stays
hidden -- the Preview panel could still come out uncomfortably narrow for
a different reason: `refreshPreview()` used to pass `previewPrefs.columns`
(whatever column count this song's own entry in `songViewPrefs` was last
set to in the real Chords view, or `getDefaultColumns()` if never
opened there this session) straight through to `layoutChart()`. A song
left on 2-column there rendered its edit-time preview as 2 columns too --
each one squeezed into the Preview panel's own share of a desktop window
(it always splits the width with the editor form next to it, never gets
the full viewport the real Chords view does), visibly cramped compared to
1 column at the same panel width. Screenshotted and reported directly:
"why does this show as two columns? didn't I ask for one?" -- a fair
question, since the earlier fix's own wording ("1-row view") sounds like
it should cover this too, but row-stacking (narrow phones) and the
chart's own internal column count (any width) are two independent
things, and only the first was addressed by the fix above.

Fixed by hardcoding the edit preview's column count to `1` in both
`layoutChart()` calls inside `refreshPreview()`, regardless of
`previewPrefs.columns` -- `fitMode` (auto vs. manual sizing) is still
mirrored from the real view's own setting, only the column count isn't.
This is a deliberate reversal of this same code's own prior comment
("mirrors the settings the song view itself would use... not a fixed
1-column guess") -- that reasoning held right up until it was checked
against a real wide screen and found to produce exactly the cramped
result it was trying to avoid; the real Chords view's 2-column mode
exists to make use of a full screen's width, which the edit preview's
own panel never has, so mirroring it there doesn't serve the same
purpose it does in the real view. Verified directly: with a song's
`songViewPrefs` forced to `{columns: 2, ...}` (simulating having viewed
it 2-column in the real Chords view earlier the same session) and
reopened in the editor, the Preview panel's `.chart-col` count is `1`
regardless.

A song's `body` is free-form chord/lyric chart text — see `parseBody()`
(section 2) for the actual line-by-line parsing rules (chord-line
detection, section-header detection, the `##` custom-section-name escape
hatch). One narrow but important rule about it: **blank lines in `body`
are not preserved as typed.** `normalizeBodyBlankLines()` (section 2,
right after `parseBody()`) runs on every save from the song editor (both
adding a new song and editing an existing one — the two `body: ...`
assignments in the save handler, section 7) and rewrites `body` to:

1. Drop every blank line the editor typed, then
2. Insert exactly one blank line between consecutive "parts" — a section
   header (`Verse 1`, `Chorus`, an auto-detected `Intro`, a custom `##`
   name, etc.) plus everything that follows it up to the next header, with
   any content before the very first header treated as its own leading
   part.

This isn't just a formatting preference. `parseBody()` only renders a
chord line stacked directly above its lyric (a "pair") when the two are
*adjacent* raw lines with nothing between them — a stray blank line
between what was meant to be one chord+lyric pair silently breaks that
pairing, so the chord renders as its own disconnected line instead of
aligned over the right syllable, with a visible gap where the blank line
used to be (a blank row's height doesn't scale with the `lineSpacing`
setting, so this always looks "wrong" no matter what that's set to).
Content pasted in from other chord-chart sources commonly comes
double-spaced like that throughout; normalizing on save fixes both the gap
and the broken pairing at once, and is a pure line-level transform
(chord/lyric text itself is never touched), so it's safe to re-run and
always idempotent. It only runs at *save* time, not live while typing —
the editor's live preview intentionally mirrors the textarea exactly as
typed, so what you see while editing matches your actual draft, not a
silently-rewritten version of it.

This rule was also applied once, retroactively, to every song already in
`seedSongs` — not just enforced going forward. 29 of the 37 songs at the
time had at least one blank line in a place this rule removes; 4 of those
had *every* chord+lyric pair in the entire song broken this way (zero
actual chord/lyric pairs anywhere in the song, every chord line floating
disconnected above its lyric instead of aligned over it) before the fix.
If you're importing a chart from elsewhere, paste it as-is and let the
editor's Save button normalize it rather than hand-cleaning the blank
lines first.

### Pasting from a chord-chart website: fixPastedChordArtifact()

Many chord-chart websites render each chord as its own inline element
positioned above the lyric, rather than as plain monospace text with the
chord typed inline. Copying that as plain text commonly comes apart: each
chord lands on its own line, splitting what was really one lyric line
into several short fragments with a lone chord wedged between each pair
— reported for real: `"I re" / "F" / "member how You pro" / "C/F" /
"vided"` for what should read as one `"I remember how You provided"`
line with F landing where "member" starts and C/F where "vided" does.

`fixPastedChordArtifact(text)` (section 2, right after
`normalizeBodyBlankLines()`) detects exactly that shape and reconstructs
it into this app's normal two-line chord-over-lyric pair — the fragments
concatenated back into one lyric line, each chord placed at the text
column it actually falls at (the combined length of every fragment
before it).

**How this is wired to `#bodyInput` is more specific than it looks, and
got this wrong twice already.**

1. The first cut read the pasted text straight off the `paste` event
   itself (`e.clipboardData.getData('text/plain')`) and, if the fixer
   changed anything, called `e.preventDefault()` and inserted the fixed
   text in its place. That shipped, then was reported not doing anything
   at all on a real phone — the raw, unfixed paste went through
   completely untouched, as if the listener had never fired. Likely
   cause: that mobile browser doesn't reliably populate `clipboardData`
   for every paste action (a long-press "Paste" from the on-screen
   keyboard isn't the same code path as a physical Ctrl+V), so `pasted`
   came back empty and the handler's own `if (!pasted) return` silently
   bailed every time.
2. Fixed by not reading the clipboard at all — `paste` set a flag, and
   the real check ran on the following `input` event, reading
   `bodyInput.value` directly instead (what the browser itself already
   put there, however it got the text in). That shipped too, and was
   reported broken again on a *second* real attempt, on the same device
   — still completely unprocessed. The remaining assumption this one
   still made: that a `paste` DOM event fires at all for every real paste
   gesture. The same report suggests that's not reliably true either on
   this browser — a long-press "Paste" isn't guaranteed to dispatch the
   same event a physical Ctrl+V does, so the flag this version depended
   on may simply never have been set.

Fixed for real by dropping the `paste` event entirely — nothing here
listens for it anymore. Every `input` event now just compares the
field's new length against its length one event ago
(`PASTE_LIKE_GROWTH`, currently 8 characters); a jump at least that big
is treated as a bulk insertion worth checking (a paste by any mechanism,
a drag-drop, voice dictation, a browser extension), while an ordinary
single keystroke or IME character commit never grows the field anywhere
near that much in one `input` event, so normal typing is never affected
— confirmed directly by simulating character-by-character typing and
checking nothing gets rewritten. This works regardless of whether
`clipboardData` is populated, whether `paste` fires at all, or how the
text actually arrived, since it never depends on any of that — only on
what's actually sitting in the field once `input` fires. When a fix is
found, the whole field is replaced in one go — focus, select-all, then
`document.execCommand('insertText', ...)` where that's supported (so it
stays a single native undo step), falling back to a direct `.value`
assignment plus a dispatched `input` event only where `execCommand`
isn't available either (`lastBodyValue` is resynced right after, so
that follow-up `input` event's own length delta doesn't read as a second
bulk insertion needing another pass) — with a toast naming what happened
so it's never a silent surprise.

**Why detecting this turned out to need three separate safety gates, not
just "fragment, lone chord, fragment":** that raw shape alone is
*structurally identical* to this app's own completely normal "one full
chord line directly above one full lyric line" pairs, repeated
consecutively with no blank line required between lines in the same
part — which is how most of this app's own real song library is already
written. A naive version of this function, tested directly against every
real seed song (not just the one reported paste), silently corrupted 14
of them before the gates below existed — confirmed for real, not
hypothetical, including "Way Maker"'s chorus
(`"(You are) Way Maker, Miracle Worker"` + its own next line's chord +
`"Promise Keeper"` glued into one garbled line) and "Praise" (an
unmarked repeated hook line immediately followed by an unrelated real
chord+lyric pair, with nothing between them to signal they're
unrelated). The three gates, in the order they matter:

1. `looksLikeUppercaseLabel()` — a line with at least one uppercase
   letter and zero lowercase ones never counts as a fragment. Catches
   part-name-ish labels this app's own section detection doesn't
   recognize by shape (`"BRIDGE (4X)"`, `"REPEAT CHORUS"`) that would
   otherwise look exactly like a valid lyric fragment sitting right
   before a song's very first real chord+lyric pair.
2. A fragment can never be absorbed as a *continuation* if its own chord
   line starts with leading whitespace (`chordStartsNewRow()`, checked
   via `tokenizeLine()`'s own column, not a guess from content) — a
   chord that starts a brand-new row gets a leading space in real pasted
   examples that a same-row continuation chord never has, which is what
   stops two originally-separate rows that happen to sit back to back
   with nothing between them (no blank div in the source) from bridging
   into one line.
3. **The one that actually closed the 14-song gap**: a reconstruction
   group is only ever allowed to *start* where the source text itself
   already marks a fresh row — right after a blank line, a section
   header, or the very start of the pasted text (`canStartGroup()` /
   `isRowBoundaryLine()`). Nothing about the raw fragment/chord/fragment
   shape alone can tell apart "one lyric line broken into two fragments
   by a chord" from "two already-correct, independent chord+lyric pairs
   in a row" — only where the run *starts* does, since every genuine
   artifact row in a real pasted example starts right after that same
   blank-line marker (the source site renders each original line as its
   own block, which is exactly what produces that blank line on copy in
   the first place), while none of the 14 false-positive cases do.
   `isRowBoundaryLine()` has its own trap worth knowing about if you
   touch this again: a bare major chord like `"D"` or `"A"` is *already*
   all-uppercase with no lowercase letter, so checking
   `looksLikeUppercaseLabel()` here without first ruling out a real
   chord line reintroduced the exact bug this gate exists to prevent
   (every verse that opens with a bare chord like `D`/`A`/`E`/`G`/`C`
   got mis-read as sitting right after a "label," re-opening the door to
   gluing that verse's first two lines together) — caught by re-running
   the full-library check immediately after, not assumed safe.

Gate 3 does cost a small amount of real coverage: in the reported paste,
the one case of a chord starting a row with *literally nothing* before
it (not even a blank line — the chorus's very first chord, directly
after the `CHORUS` header with no blank in between) goes unfixed, left
as a standalone chord line above its lyric rather than merged inline.
Harmless cosmetically, and a deliberate trade against the much larger
risk of corrupting real content.

Verified against a real native paste, not a synthetic one — a dispatched
`paste`/`input` event doesn't exercise the same code path a genuine OS
clipboard paste does (a synthetic event never actually inserts text, so
an early version of this test looked broken for a reason that had
nothing to do with the feature itself). The real check: seed the OS
clipboard (`navigator.clipboard.writeText`) and drive an actual
`Ctrl+A`/`Ctrl+V` through Playwright's keyboard API. That confirmed: (1)
the exact reported text reconstructs into grammatically correct lines
matching the real song, with the live preview updating correctly; (2)
`fixPastedChordArtifact()` run against every real seed song's body still
returns each one byte-for-byte unchanged; (3) a real `Ctrl+Z` afterward
restores the *raw, unfixed* paste exactly (not just back to an empty
field) — the native paste and this function's own select-all-and-replace
land as two separate undo steps, so undoing once reveals the original
clipboard text to inspect or fix by hand if the heuristic ever guesses
wrong, and a second `Ctrl+Z` goes back to before the paste entirely.

### A line split across two raw body rows isn't always `fixPastedChordArtifact()`'s job

Reported for real on "Always On Time": "Jesus, I was tossed in the **water**" and
"Jesus, when I went through the **fire**" each rendered as two separate
lines instead of one, the last word landing on its own row. The stored
`body` genuinely had it that way — `" F "` / `"Jesus, I was tossed in the "`
/ `"Cm "` / `"water "` as four consecutive raw lines, each chord-then-
fragment pair already a perfectly valid, independently-correct `pair`
block on its own. That's *not* the shape `fixPastedChordArtifact()`
targets — its gates specifically require a fragment/chord/fragment
pattern (one lyric line broken by a chord landing mid-word) and a fresh
row boundary to start a reconstruction group; two already-well-formed
chord+lyric pairs sitting back to back, where the *sentence* just happens
to continue from one pair's lyric into the next's, isn't something that
function is wrong to leave alone — there's no artifact to detect, just a
sentence someone transcribed with a line break at every chord change
instead of keeping each full sung line together. Confirmed by running
`fixPastedChordArtifact()` directly against the live (broken) body: it
correctly reported no change.

Fixed by hand: merge the two fragments into one lyric line, and shift the
second chord to land at the column where its fragment now starts within
the combined line (the first chord keeps its original column — only the
second one moves). A full-library audit for the same shape (a `pair`
block whose lyric is one short word, sitting right after another `pair`
whose lyric doesn't end in sentence punctuation) turned up seven more
instances in "Here in Your Presence" (`"...here in Your"` / `"presence"`,
`"...are standing"` / `"amazed"`, `"...Heaven and Earth"` / `"become one"`,
`"...bows before"` / `"You"`, the last two repeated across both Choruses)
— same root cause, same fix. It also flagged "Worthy is Your Name"
(`"Worthy is your name"` / `"Jesus"`, twice), which turned out to be a
real, intentional call-and-response structure in that actual song (a
distinct "Jesus!" exclamation after a pause, not a continued sentence) and
was deliberately left alone — the heuristic that finds candidates
("short word right after a pair") isn't proof of damage by itself; each
hit still needs reading in context before merging it. If this shape
surfaces again, check whether `fixPastedChordArtifact()` really should
have caught it (did a chord land *mid-word* inside one continuous
fragment?) before assuming it's the same bug class as this file's other
documented parsing traps — this one wasn't a parsing bug at all, just
data that needed a human read.

### Publish flow

An "editor" is just a device that has a GitHub personal access token and a
display name saved in `localStorage` (Settings → Editor login). Anyone with
the token can publish — there's no per-user permission model beyond "has
the shared token or not." Publishing (`publishToGithub()`, section 9):

1. Fetches the current `hopescore.html` from GitHub via the Contents API.
2. Rewrites the four `SEED_*` blocks with the merged `STATE.songs` /
   merged setlists / `STATE.printPrefs` / merged `STATE.setlistKeyOverrides`,
   serialized with `JSON.stringify`.
3. Commits the new file back via a `PUT` to the Contents API, with the
   editor's name stamped as the git author (the shared token's account is
   always the committer — GitHub requires that match).
4. GitHub Pages redeploys the new `hopescore.html` automatically
   (typically under a minute).

**Publish's default behavior is to merge against whatever's actually live
on GitHub right now, not to overwrite it wholesale with this device's own
local copy.** This holds for all three of the keyed/collection-shaped
publishable fields: songs merge by id (`mergeSongsForPublish()`), setlists
merge by date (`mergeSetlistsForPublish()`), and setlist key overrides
merge by (date, songId) (`mergeSetlistKeyOverridesForPublish()`) — so two
editors adding different songs, building different weeks' setlists, or
setting different overrides, concurrently don't clobber each other. Each
of the three follows the same shape: for anything this editor's local
draft actually has an opinion on (an id/date/key it's ever had locally),
local wins (including a genuine local deletion, detected by comparing
against this editor's own last-known-published baseline — present in the
baseline but absent locally means *this device* removed it on purpose, not
"never knew about it"); for anything local has no opinion on at all,
whatever's actually live right now wins, deferring to a concurrent
change from elsewhere this device simply hasn't seen yet.

`STATE.printPrefs` is the **one deliberate exception** to "publish merges
by default" — it's a single small shared object (font size, columns, etc.
for the whole print batch), not keyed by date or id like the other three,
so there's no reasonable per-field merge to do: two editors' print
preferences for the same batch can't both "win" at once. Last editor to
publish simply wins here, on purpose — if you add a fifth publishable
field, decide explicitly whether it's collection-shaped (merge by its own
natural key, matching the other three) or a single shared blob like
printPrefs (document it as the exception, don't just skip merge logic by
omission the way songs originally did — see "Known traps" below).

### "Changes" checks against this device's cache, not live GitHub — on purpose

`publishToGithub()` fetches the real live file and merges against it every
time, so a Publish click is always safe regardless of staleness (see above).
But the "Changes" modal (`openChangesModal()`, opened from the unpublished-
changes banner) is a *preview* of that, and it used to be computed purely
from this device's local cache (`cachedBaselines()`, same signatures
`hasUnpublishedChanges()` uses) — meaning it could, in principle, say
nothing about a concurrent change on another device the way the original
mozfiles incident's banner didn't. The fix is **not** "swap the live
content in as the comparison baseline" — that was tried first and is
actively wrong. `unpublishedChangeItems()`'s "removed" detection means
"baseline had this id, local doesn't" — a test of *this editor's own
intent* relative to what they last knew, not a test of what's live. Feed
it live content instead and a song `mergeSongsForPublish()` would
correctly defer-in-untouched (this device's cached baseline never had it
either) shows up as `"Song removed: X"` — a false alarm implying Publish
would delete something it would actually just quietly keep. Caught by a
direct test before this shipped: simulating the exact mozfiles staleness
(cached baseline and local both lacking a song that's genuinely live) and
swapping live content in as the baseline produced exactly that false
"Song removed" line. `unpublishedChangeItems()`/`applyChangeSelection()`
both take an optional `baselines` parameter now (for this exact
distinction to be explicit in the code), but `openChangesModal()` always
calls them with `cachedBaselines()` — never with live-fetched values.

What a live fetch *can* safely add is a separate, read-only note
(`computeLiveAwarenessNote()`) — "N things published elsewhere since you
last synced, already handled automatically" — never an actionable +/-
line, since there's nothing for this editor to decide about a change
they're not even making. It diffs the live content against this device's
own cached baseline *and* its local draft to find ids neither one has ever
heard of (exactly the set the merge functions already defer in
untouched), and says so; if the live fetch fails (offline, bad token), it
degrades to a plain "couldn't check" note and leaves the item list exactly
as the cached-only version already showed. `discardAllLocalChanges()` got
the same live-vs-cached distinction for a different reason: it promises to
restore "the currently published version," which only live content can
actually deliver — reverting to the cached baseline when it's stale would
quietly reset back to an old snapshot missing someone else's work, the
same staleness class of bug as the original incident, just in the Discard
direction instead of Publish. It now tries a live fetch
(`fetchLiveBaselines()`) first and only falls back to `cachedBaselines()`
if that fails.

### Why "unpublished changes" detection is more involved than it looks

An editor's local `STATE` is their own draft, kept across reloads so an
in-progress edit survives a refresh. But it needs to tell "I actually
edited this" apart from "this is just unchanged, and someone else
published something new that my stale draft doesn't have yet" — getting
this wrong either loses real edits on reload, or shows a permanent false
"unpublished changes" banner to someone who never touched anything. If you
touch `loadState()`, `hasUnpublishedChanges()`, or the `*Signature()`
functions (section 4), **read them in full first** — this logic has been
wrong in two genuinely subtle ways in this project's history already (both
now fixed, but worth understanding why):

- The four `*Signature()` functions (`songsSignature`, `setlistsSignature`,
  `printPrefsSignature`, `setlistKeyOverridesSignature`) exist specifically
  so two differently-shaped-but-equivalent objects (e.g. an old saved
  `printPrefs` missing a field a newer version added, vs. the current
  default-filled shape) still compare equal. If you add a new field to one
  of these four data shapes, make sure its signature function's default-
  merge covers it, or old local/published data will permanently miscompare
  against new data.
- `loadState()` tracks `LAST_SEEN_SEED_KEY` (and falls back to this
  device's own last-published cache, `GH_LAST_PUBLISHED_*_KEY`, ignoring
  its trust window) to distinguish a genuinely-edited local draft from one
  that's simply stale. When it decides a field is unedited and adopts the
  fresh seed for it, **it writes that correction back to `localStorage`
  immediately**, not just into the in-memory `STATE` for that one load — if
  you refactor this, keep that write; without it, the correction only
  lasts one page load and the next reload can regress it right back to
  looking stale again.
- **Adding a brand-new publishable field has a one-time rollout trap all
  of its own**, separate from the two above — hit for real when
  `setlistKeyOverrides` shipped. Every *existing* device's saved
  `STORE_KEY` blob predates a field that didn't exist yet, so
  `saved.<newField>` is `undefined` on that device's very first load after
  the field ships — not an empty `{}` an editor actually chose, just
  "never had an opinion." `songs`/`setlists`/`printPrefs` already handle
  this correctly almost by accident: their local-draft fallback is
  `saved.songs || fresh.songs` (and the pre-dated-setlists flat-array
  migration), so a missing value falls through to the fresh seed, not to
  an empty literal. The first cut of `setlistKeyOverrides` didn't do this —
  it defaulted straight to `const overrides = saved.setlistKeyOverrides ||
  {}` — and that `{}` is indistinguishable from "this editor explicitly
  cleared every override." If that editor's very next Publish ran before
  `overridesUnedited` could correct it (itself unreliable here too — see
  next bullet), `mergeSetlistKeyOverridesForPublish()` compared that `{}`
  against a baseline that **did** have real data (via
  `publishedBaselineSetlistKeyOverrides()`'s own, correctly-fresh-falling-
  back value), read the gap as "every override was deliberately removed,"
  and the next publish from that device wiped real overrides off GitHub
  for a date that editor never even opened. Reproduced for real with a
  simulated pre-feature save (no `setlistKeyOverrides` key at all) plus a
  fresh seed that still had live data; confirmed the resulting publish
  emptied the `SEED_SETLIST_KEY_OVERRIDES` block. Fixed by giving the new
  field the same "missing falls through to fresh" shape the other three
  already had: `const overrides = saved.setlistKeyOverrides !== undefined
  ? saved.setlistKeyOverrides : fresh.setlistKeyOverrides`. **If you add a
  fifth publishable field, give its local-draft fallback this same shape
  from the start** — defaulting a brand-new field's "nobody's touched this
  yet" case to an empty literal instead of the fresh seed is exactly how
  this one got real published data wiped by an uninvolved editor's
  unrelated publish.
- **The same rollout gap existed one level up, in the `reference` object
  `loadState()` compares against to decide "unedited."** Before this fix,
  `const reference = getLastSeenSeedSig() || {...per-field
  getEverPublishedRaw() fallback...}` only ran that fallback when
  `getLastSeenSeedSig()` returned nothing at all. A device with an
  *old-shaped* `LAST_SEEN_SEED_KEY` object (any returning editor, since
  this tracking predates `setlistKeyOverrides`) has a truthy `lastSeen`,
  so the `||` short-circuited and `reference.setlistKeyOverrides` silently
  read as `undefined` off an object that simply never had that property —
  making `overridesUnedited` permanently false for that device until its
  very next `setLastSeenSeedSig()` call (at the end of the same
  `loadState()`) catches up. On its own this "only" meant a false
  "unpublished changes" banner that one load, but it compounded with the
  bug above by being the reason `overridesUnedited` couldn't be trusted to
  paper over the `{}`-default problem. Fixed by resolving `reference` per
  field (`referenceSig()`) instead of as one all-or-nothing object, so a
  `lastSeen` that's missing just the new field still bootstraps that one
  field from `getEverPublishedRaw()` rather than reading a silently-
  undefined property off an old-shaped object. Same advice as the bullet
  above: a fifth field needs a `referenceSig(...)` entry too, not just a
  `reference.<field>` access that assumes `lastSeen` either has every
  field or none of them.

### Reference-video dropdown: song's-own-key match first, then low-to-high

A song can have several reference videos (`song.videos`, each with its own
optional `key`/`label` set in the song editor — see the "Reference videos"
field's own hint text). The song view's `#videoPicker` `<select>` used to
just list them in whatever order they were stored in (editor entry order,
or first-seen order for a legacy song whose videos are still derived from
plain links in the body — see `getSongVideos()`), and `activeVideoIdx`
defaulted to `0`, so whichever video happened to be entered/found first
was also whatever played by default — not necessarily the one actually in
the song's own key when several versions exist in different keys.

Requested directly: list the video that's actually in the song's own key
first, then the rest ordered from the lowest key to the highest.
`sortSongVideosForDisplay(videos, song)` (section 1, right after
`songHasVideo()`) does this by sorting the `videos` array itself in place
— sorting the actual array, not just the dropdown's rendered order, is
what makes the matching-key video also become the default (`activeVideoIdx
= 0` in `renderSongView()` already just means "whatever's first"), with no
separate "pick the default" logic needed.

A video's own `key` field is explicitly optional — the editor's hint text
reads "with its own key (if different from this chart's key above)" — so a
*blank* key means "same as the chart," not "unknown." Treating a blank key
as a non-match would have pushed every video an editor never bothered to
tag (the common case — only a video in a genuinely different key needs its
own tag at all) to the back of the list behind explicitly-tagged
off-key versions, exactly backwards from the intent. `effectiveKey()`
resolves a blank key to the song's own `keySemitone`/`keyIsMinor` before
the match check, so both an explicit same-key tag and a blank tag count as
a match equally. The non-matching remainder sorts by `semitone` alone
(0–11, i.e. C through B) — `isMinor` and `preferFlat` don't factor into the
ordering, only into whether something counts as *the* match (a video
explicitly tagged as the relative minor/major of the song's key is a
different key, not the same one, even though some of this app's own key
math elsewhere treats relative major/minor as related). Ties (two videos
with the same effective key) keep their original relative order — `Array
.prototype.sort` is specified as stable, so this falls out for free rather
than needing an explicit secondary sort key.

- **TDZ (temporal dead zone) in `loadState()`.** `let STATE = loadState()`
  runs near the top of the script, but `loadState()` is wrapped in a
  `try/catch` that silently swallows errors and falls back to a bare
  `seedState()` — discarding the *entire* local draft, not just whatever
  field you were working on. If `loadState()` (or anything it calls, like
  one of the `*Signature()` functions) references a `const` that is
  declared *later* in the file than `loadState()`'s own call site, that
  throws a `ReferenceError` and gets silently eaten. This has happened
  twice in this project already. If `loadState()` needs a new constant,
  either declare that constant above `loadState()`'s definition, or move
  the `let STATE = loadState()` call — don't assume declaration order
  doesn't matter just because JS hoists `function` declarations (it does
  hoist those; it does *not* hoist `const` initializers).
- **A chord line is recognized (or not) as a WHOLE — one unrecognized
  token on it silently drops the entire line out of chord parsing**,
  not just that token. `lineIsChordLine()` (section 2) requires *every*
  whitespace-delimited token on a line to pass `isChordToken()` before the
  line counts as a chord line at all; if even one token fails, the whole
  line falls through to `lyricOnly` instead — meaning it never gets a
  `chordTokens` array, so transpose/Nashville/key-change silently leave it
  exactly as typed while every other line in the song changes around it.
  This shipped for real: a bar-notation progression using glued slash-
  rhythm notation per bar (`| A /// | D/A /// |`, "hold this chord 3 more
  beats") had its `///` tokens fail `isChordToken()` — a single `/` was
  recognized (a literal `SPECIAL_TOKENS` entry), but a run of more than one
  glued together wasn't, since nothing matched that shape. The fix,
  `MULTI_SLASH_RE` (`/^\/+$/`, replacing the old single-`/` entry since it
  subsumes it), is deliberately a general "any run of slashes" check, not
  specifically "exactly 3" — so `//`, `////`, etc. are covered too, not
  just the one case that was reported. If you add another bar-notation
  symbol, remember it has to make `isChordToken()` return `true` for
  *every* occurrence on the line, not just render correctly once it's
  already classified as a chord token — the two are different code paths
  (`lineIsChordLine()` classifying vs `transposeChord()`/`toNashville()`
  transforming), and this bug was entirely in the first one.

  This left one real song's seed data (`"Build my life"`) in a genuinely
  inconsistent state, not just a display glitch: its `keySemitone` and
  Verse/Chorus/Bridge chords had been hand-corrected to B (presumably by
  retyping them from what the live Transposed view correctly showed,
  since there's no "commit a transpose into the body" feature — Transpose
  mode only ever affects the live render, see `openKeyModal()`), but
  Intro and Interlude — both using this exact glued-slash notation, so
  both silently frozen by the bug — had nothing correct to copy from and
  were left in the old A-key text, declaring themselves part of a B-key
  song while still literally reading `A`/`D/A`/`A/C#`. Retroactively
  transposed those two lines' body text from A to B (`+2` semitones) to
  match the rest of the song, verified against this fix's own
  `transposeBodyText()` output rather than hand-typed. If another song
  turns up with a similar mismatch — a declared key its body text doesn't
  actually match on some lines — this bug (now fixed) is the likely
  reason; check whether a bar-notation line was the one left behind.

  A full-library audit after that fix (every line that currently reads as
  `lyricOnly` but is mostly chord-shaped tokens — the exact symptom this
  whole class of bug produces — flagged for a manual look) turned up a
  second, structurally different variant across 5 more real songs: a
  section name glued to more content on the *same* line, either a repeat
  count in a shape `SECTION_WORD_RE` doesn't parse as a suffix (`"INTRO
  (x4)"` parenthesized, `"[BRIDGE] x2"` after the closing bracket — neither
  fits that regex's suffix group) or a whole bar-notation progression
  written directly after the section name (`"[INTRO] C - Am - G - Em - Am
  – D"`). Naively extending `SECTION_WORD_RE` to match these whole lines
  would have *discarded* the chord progression instead of fixing its
  transposition — the full line becoming one section block drops
  everything after the recognized header, same loss as before just
  relocated. Fixed instead with `SECTION_WORD_PREFIX_RE`/
  `splitLeadingSectionLabel()`: match just the leading header, and only
  split it off (into a `section` block + the remainder re-processed as its
  own line) when that remainder *itself* passes `lineIsChordLine()` — this
  gate is what keeps it from false-positivng on an ordinary lyric line that
  happens to start with one of these words ("Repeat after me...", "Ending
  up right here..."), since real lyric text after the "header" essentially
  never also happens to look like a valid chord line.

  Wiring this in surfaced one more bug in the *existing* pair-vs-chordOnly
  lookahead: when deciding whether to pair a chord line with the next line
  as its lyric, that check only consulted `detectSectionLabel()` (the
  whole-line case) to rule out a next line being a lyric — not
  `splitLeadingSectionLabel()`. So a next line like `"BRIDGE (x2)"` (which
  fails the whole-line check but is a section via the new split path) got
  swallowed as the *previous* chord line's "lyric" instead of starting its
  own section on its own next turn through the loop. Shipped for real:
  Lion and the Lamb's own Interlude chord line ended up paired with the
  literal text "BRIDGE (x2)" as if it were a lyric. Fixed by having that
  lookahead check `splitLeadingSectionLabel()` too, not just
  `detectSectionLabel()`. If you add a third way a line can turn out to
  "actually be a section, just not in a form that matches on the whole
  line," make sure *this* lookahead knows about it as well — it's a second,
  easy-to-forget place that has to independently agree.

  A sibling gap in the same two regexes turned up later, in a real song
  ("Always On Time"): `"BRIDGE (4X)"` — digits *before* the `x`, the
  opposite order from the already-working `"BRIDGE (x2)"`/`"INTRO (x4)"`
  shapes above. `SECTION_WORD_RE`'s suffix group already accepted a
  digits-then-`x` suffix bare (`"Bridge 4x"`), just never with a
  parenthesized form of it — and unlike `"INTRO (x4)"` (`x` then digits,
  which `splitLeadingSectionLabel()`'s `lineIsChordLine()` gate happens to
  accept, since `"x4"` alone matches `REPEAT_COUNT_RE`), `"4X"` alone
  doesn't match that same regex (anchored to start with `x`, not end with
  it), so the `splitLeadingSectionLabel()` fallback didn't catch this
  shape *either* — both `detectSectionLabel()` and
  `splitLeadingSectionLabel()` returned null for it, not just one. The
  chord-only line directly above it (`"Instrumental 1"`'s own bar
  progression) ended up paired with `"BRIDGE (4X)"` as its "lyric" the
  same way the `(x2)` case above used to, this time with no fallback path
  catching it at all. Fixed by teaching `SECTION_WORD_RE`'s own suffix
  group to tolerate an optional `\(...\)` wrapped around the whole
  count/`x` alternation (`\(?(?:...)?\)?`, mirrored into
  `SECTION_WORD_PREFIX_RE` too) rather than only around the entire label
  the way the leading `\[?`/trailing `\]?` already did — so `"BRIDGE
  (4X)"` is now a direct, whole-line `detectSectionLabel()` match
  (`"Bridge 4x"`) with no need for the prefix-split fallback at all. If a
  sixth shape turns up (e.g. parens around a suffix that *also* has
  trailing content after the closing paren), check both regexes again,
  not just one — this bug class has now hit both of them independently
  twice each.

  A sixth shape, same bug class a third time: `"Bridge 1A"`/`"Bridge
  1B"` — a *variant letter* suffix (two related-but-distinct takes on a
  bridge), not a repeat count, and neither regex's suffix group had any
  alternative for a bare trailing letter at all. Added directly to a song
  (see "Changes checks against this device's cache" above for how that
  song got there) using the `##` custom-name escape hatch specifically to
  dodge this gap — and within minutes, a real editor hand-editing that
  same song through the normal UI retyped it as plain `"Bridge 1A"`/
  `"Bridge 1B"` with no `##`, exactly the shape this gap doesn't cover,
  confirming editors can't be relied on to remember a manual escape hatch
  exists. Without a fix, `"Bridge 1A"` fails `detectSectionLabel()`
  outright (digit followed by a letter matches neither the digit-count nor
  the x-count alternative), then `splitLeadingSectionLabel()`'s prefix
  match consumes just `"Bridge 1"` (the plain digit-count alternative,
  tried before any letter-aware one existed) and leaves `"A"` as
  `rest` — which passes `lineIsChordLine()` on its own, since a bare `"A"`
  is *also* a valid chord root (the exact same ambiguity the `"BRIDGE
  (4X)"` gate above already has to watch for) — so the whole line splits
  into a truncated `"Bridge 1"` header plus a stray floating bare-chord
  `"A"` line with no lyric, instead of one `"Bridge 1A"` header. `"Bridge
  1B"` hits the identical trap since `"B"` is a valid root too.

  Fixed by adding a `([0-9]+)([A-WYZa-wyz])` alternative (digits directly
  followed by exactly one letter) to both regexes' suffix group, with the
  letter class explicitly excluding `x`/`X` so `"4x"`/`"(4X)"` keep
  matching the existing repeat-count alternative exactly as before — a
  letter class that included `x` would silently reclassify `"Bridge 4x"`
  as a variant-letter label (`"4X"`) instead of a repeat count, changing
  already-shipped, already-documented display text. **The new alternative
  has to be listed *first* in the alternation, not appended after the
  existing ones** — `SECTION_WORD_PREFIX_RE` has no trailing `$`, so
  without one forcing the engine to need the longest/only consumption
  that lets the whole pattern match, it just takes whichever alternative
  succeeds first and stops there. Listed second, the plain digit-count
  alternative would already have successfully matched just `"1"` (its
  own `(x)?` is optional, so it doesn't need a letter to succeed) and
  stopped, leaving `"A"` as `rest` before the engine ever tried the
  variant-letter alternative — confirmed for real by trying it in that
  order first and reproducing the exact truncated-header/stray-chord
  split this was meant to fix. `sectionLabelFromMatch()`'s group indices
  shifted accordingly (variant-letter groups first, then digit-count,
  then x-first) and `.toUpperCase()` normalizes the letter on display
  (`"bridge 1a"` → `"Bridge 1A"`), matching how the word itself is already
  case-normalized.

  Verified with a full-library audit comparing every song's complete
  `parseBody()` block output before and after this change (keyed by song
  `id`, not title — the audit's first pass wrongly flagged an unrelated
  song as a regression before it turned up the library has two genuinely
  different song entries sharing one title, a pre-existing duplicate
  unrelated to this fix, worth a separate look sometime but not touched
  here): the only real difference anywhere in the library was the
  intended one, `"Bridge 1A"`/`"Bridge 1B"` resolving to proper whole-song
  headers instead of truncated-plus-stray-chord splits.

  Three more unrelated chart-notation gaps turned up in the same audit, in
  one song (`MAGNIFICENT`): an en dash (`"–"`) used as a chord separator in
  one spot of an otherwise plain-hyphen progression — almost certainly a
  word-processor autocorrect artifact — now recognized alongside `-` in
  `SPECIAL_TOKENS`; chords glued together with `-` and no spaces
  (`"G-D/F#-Em"`, three chords in quick succession) — `splitFusedChordToken()`
  (previously hard-coded to split only on `.`) now also tries `-`, safe
  because `CHORD_RE`'s own quality character class never includes a literal
  `-`, so a hyphen inside a token is never part of one chord's own spelling
  (confirmed, same reasoning `.` already relied on); and a trailing `*`
  suffix on some chords (`"C*"`, `"G*"`) of unconfirmed meaning — recognized
  and transposed as the chord underneath with the `*` carried along on
  display (`unwrapAsterisk()`, same shape as `unwrapParens()`). That last
  one is the least certain of the three: nobody on the team had confirmed
  what the `*` is actually meant to convey at the time this shipped — if it
  turns out to mean something that *shouldn't* travel with the transposed
  root (e.g. referencing a footnote by position rather than describing the
  chord itself — though nothing elsewhere in this app has a footnote/
  annotation system to check that against), this would need revisiting.

  A fourth gap, same bug class, turned up later from a real song ("I Speak
  Jesus," an Intro/Interlude melody-note/단음 line meant to show which
  single notes to play rather than full chords): `( F# - G - A - C# D |
  F# - G - A - C# D)` and `( G  - A - G - C# D | F#               )`.
  Whitespace-tokenizing either line produces a standalone `"("` token (a
  space right after it) and either a closing paren glued to the last note
  with no opening paren on that same token (`"D)"`) or a fully standalone
  `")"` (separated from the last note by extra spaces) — three shapes none
  of which `isChordToken()` recognized: a bare `"("`/`")"` is length 1, so
  it can never satisfy `unwrapParens()`'s `text.length > 2` matched-pair
  check, and `"D)"` has no `"("` on its own token for that same check to
  find. One failing token anywhere on the line drops the *whole* line to
  `lyricOnly` (the same trap as always), so every melody note on both
  lines silently stopped transposing, while the chord lines around them
  (which happened to have both parens on the same token, or none at all)
  transposed fine — making it look like "melody notation doesn't
  transpose" as a category, when really it was these two specific
  half-glued/standalone paren shapes. Fixed with three small additions,
  deliberately parallel to the existing fixes above rather than a new
  mechanism: a bare `"("`/`")"` token added straight to `SPECIAL_TOKENS`
  (decorative, passed through untouched, same role as the `|` bar-line
  tokens already there); and two new helpers, `unwrapLeadingParen()`/
  `unwrapTrailingParen()`, for the half-glued case — distinct from
  `unwrapParens()` because that one specifically requires *both* parens on
  the same token, whereas these fire when only one side is there (`"(F#"`
  → strip the leading `"("`, carry it back on display; `"D)"` → strip the
  trailing `")"`, same). Wired into `isChordToken()`, `transposeChord()`,
  and `toNashville()` right alongside the existing `unwrapParens()`/
  `unwrapAsterisk()` checks, same pattern each time. Verified directly
  against the reported lines (both now parse as `chordOnly` blocks and
  transpose/Nashville-convert correctly, confirmed in the actual song view
  with a real transpose applied, not just the standalone token functions)
  and with a full-library audit (every `lyricOnly` block that's mostly
  chord-shaped tokens, the same symptom this whole bug class produces) —
  came back empty, so no other song in the seed library was silently
  hitting this one.

  A fifth gap, same bug class, turned up from the real, live "Jesus at the
  Center" song after an editor retyped its chart to include notation this
  app's parser still didn't support -- two unrelated shapes, both on the
  same song:
  1. A middle dot (`"·"`, U+00B7) used as a standalone hold marker in the
     Intro's bar notation (`"C · Dm C/E"` -- C held one extra beat, then
     Dm, then C/E), the exact same *meaning* as the already-supported `"/"`
     hold (`MULTI_SLASH_RE`), just a different character -- not the glued
     `"."` space-filler `despaceFillerDots()` already handles (that's for
     a dot glued directly to surrounding text with no spaces, like
     `"G.C.D7.G"`; this is its own whitespace-delimited token). Fixed by
     folding `"·"` into `MULTI_SLASH_RE` itself (`/^[\/·]+$/` instead of
     `/^\/+$/`) rather than a parallel regex, since isChordToken() and the
     bar-notation simplifier only ever check *whether* a token is a hold,
     never which character it's made of.
  2. `"F2(no3)"` -- a trailing parenthesized annotation (an omit-3rd
     voicing note) glued directly onto an otherwise-valid chord, with real
     chord text *before* the parens. This exact shape was already known
     from the mozfiles PDF transcription (see the Publish-flow section
     above for how that song came to exist) and was simplified away to
     plain `"F2"` at the time, on the theory that it was a one-off voicing
     detail not worth extending the parser for. It then turned up again,
     independently retyped the same way by a real editor in the actual
     live "Jesus at the Center" entry, at which point "simplify it away"
     stopped being a reasonable answer. Fixed with `unwrapParenAnnotation()`
     (next to `unwrapAsterisk()`, same principle: recognize the chord
     before the annotation, transpose/Nashville-convert it, carry the
     annotation through verbatim on display) -- `"F2(no3)"` transposed +2
     becomes `"G2(no3)"`, and in Nashville numbers becomes `"4-2(no3)"`
     (the digit-separator fix documented earlier in this file already
     applies here too, same code path). **Has to be checked before
     `unwrapTrailingParen()` in `isChordToken()`/`transposeChord()`/
     `toNashville()`, not after** -- every branch in those three functions
     commits to the first unwrap helper that returns non-null rather than
     trying the next one if that recursion fails, and `unwrapTrailingParen()`
     also matches `"F2(no3)"` (it only checks "ends in `)`, doesn't start
     with `(`"), stripping just the final character and leaving `"F2(no3"`
     with its own `"("` now unmatched -- which can never pass `CHORD_RE`
     (its quality character class excludes `"("`), so the whole token
     would keep failing to recognize it with the fix's own code present
     but ordered wrong. Confirmed by checking the two unwrap functions
     really do collide this way, not just inferring it.

  Verified with direct unit checks (`isChordToken('F2(no3)')`,
  `isChordToken('·')`, transposing and Nashville-converting `"F2(no3)"`)
  and a full-library audit comparing `parseBody()` output before and
  after, keyed by song id (not title again -- see the sixth-shape entry
  above for why) -- the only difference anywhere in the library was the
  intended one: every line in "Jesus at the Center" that used to drop to
  `lyricOnly` because of these two shapes (the whole Intro, every Bridge
  1A/1B/Interlude line with `"F2(no3)"` on it) now parses as a proper
  `chordOnly`/`pair` block, confirmed rendered correctly in the actual
  Chords view, not just the standalone token functions.
- **A song's declared key can simply be wrong, with no parsing bug
  involved at all — checked directly on request for "O Come All Ye
  Faithful"**, which is a different failure mode than the bar-notation
  mismatch documented above and shouldn't be assumed to share its root
  cause. Its `keySemitone` was `9` (A), but every chord in the body
  (`C5`, `C6`, `G/B`, `Am`, `G5`, `D5`, `F`, `F2`, `C/E`, `G`) is diatonic
  to C major, with none of A major's own (no `A`, `D`, `E`, `F#m`, `Bm`…)
  anywhere; the body's own first line even literally reads `"O Come all
  ye faithful - Key of C"`; and one of the song's own reference videos
  was already correctly tagged `"key": "0:0:0"` (C). Three independent
  signals agreeing on C, against one wrong field — fixed by changing
  `keySemitone` to `0` (`keyIsMinor`/`keyPreferFlat` were already
  correct). Verified via `songKeyLabel()`/the song view's key badge
  reading `"C"` afterward, and the rendered chart unaffected otherwise —
  plain chord tokens throughout, no `///`-style bar notation in this song
  at all, so nothing here touches the bug above. If a future audit finds
  another song whose declared key doesn't match its chords, check for
  *this* shape too — a flatly wrong `keySemitone` with nothing upstream
  to blame — before assuming every such mismatch traces back to the
  bar-notation bug; they're independent failure modes that happen to
  produce the same symptom.
- **A seventh variant of the "one bad token drops the whole chord line"
  bug class, checked directly on request for the same "O Come All Ye
  Faithful"**: Chorus 1's closing line, `"           C5 F2  [  to
  interlude]"`, had a free-text navigational note glued onto the end of
  an otherwise completely valid chord line. Whitespace-tokenizing it
  produces `"C5"`, `"F2"`, `"["`, `"to"`, `"interlude]"` — the last three
  are plain English, not chord-shaped, so all three fail `isChordToken()`
  and `lineIsChordLine()` drops the WHOLE line (its two real chords
  included) to `lyricOnly` — and with it, the following lyric line
  (`"Christ the Lord"`) never gets paired either, since pairing only
  happens when the preceding line is recognized as a chord line in the
  first place. Confirmed as isolated to the bracket note specifically by
  comparing against Chorus 2's structurally identical closing line
  (`"C G G5     C5   "`, no bracket, same `"Christ the Lord"` lyric right
  after it), which already parsed correctly as a proper `pair` block —
  nothing else differs between the two lines. Unlike every previously
  documented variant of this bug class, the unrecognized content here
  isn't one glued token (a fused chord, a trailing annotation, a
  half-glued paren) but **several separate whitespace-delimited tokens**
  of ordinary prose — none of the existing unwrap-helper machinery
  (`unwrapParens()`, `unwrapAsterisk()`, `unwrapParenAnnotation()`, etc.)
  is shaped to recognize free text as a single chord token, nor should it
  be stretched to.

  Fixed with `splitTrailingBracketNote(line)` (next to
  `splitLeadingSectionLabel()`, mirroring its shape but for a suffix
  instead of a prefix): `TRAILING_BRACKET_NOTE_RE` (`/\[[^\[\]]*\]\s*$/`)
  matches a bracketed run anchored at the very end of the line only (a
  bracket in the middle of a line is left alone — nothing here claims to
  understand what it means, just that one at the tail is a navigational
  aside and not part of the progression); if found, `parseBody()`
  classifies and tokenizes the line's *remainder* (the `core`, everything
  before the bracket) instead of the raw line, and — the key design
  choice — appends the stripped bracket text as one more literal token
  onto the end of the same `chordTokens` array `tokenizeLine()`/
  `splitFusedChordToken()` already build, rather than inventing a new
  block-level field for it. This was deliberate, not incidental:
  `realignChordOnly()` already applies its transform function to every
  token in `chordTokens` with no gating, and `transposeChord()`/
  `toNashville()` already fall through to returning any text they don't
  recognize as a chord completely unchanged (the same fallback every
  other decorative token in that array — bar lines, `N.C.`, repeat counts
  — already relies on) — so representing the note as an ordinary pass-
  through token means it flows through the *entire* existing rendering
  pipeline (`realignChordOnly()` → `renderBlocks()` → `computeSongRows()`
  → `rowToLineEl()` → `wrapRows()`) with zero new plumbing, and sidesteps
  the well-documented `wrapRows()` single-long-row-wrap-branch trap that a
  new per-row flag would have risked (the same trap that already bit this
  project twice, for the `melody` and `gapDots` flags — see "Chords/
  Parts/Lyrics show-hide toggles" above). `splitTrailingBracketNote()`
  only fires when the remainder with the bracket stripped still itself
  passes `lineIsChordLine()` — a line that's *only* a bracket note, with
  no real chord content before it, is left as plain `lyricOnly`, same as
  before.

  Verified directly: the line now parses as a `pair` block with
  `chordTokens` `[C5, F2, "[  to interlude]"]` and `lyric: "Christ the
  Lord"`; `transposeChord()`/`toNashville()` correctly convert `C5`→`D5`/
  `"1-5"` and `F2`→`G2`/`"4-2"` (a +2 semitone test shift) while passing
  `"[  to interlude]"` through completely unchanged in both modes; the
  rendered chart shows the note in the same chord-blue color as the real
  chords, correctly aligned above "Christ the Lord"; and a full-library
  `parseBody()` sweep confirmed no other song's parsing shape changed.
- **YouTube embeds use `youtube.com`, not `youtube-nocookie.com`, on
  purpose.** The privacy-enhanced `-nocookie` domain withholds the
  viewer's own YouTube session from the embed by design, which means a
  signed-in viewer (including anyone with YouTube Premium) always sees ads
  in the embed regardless of their browser's actual login state. Don't
  "fix" this back to `-nocookie` without knowing that tradeoff.
- **Video embeds need `playsinline=1` and a real minimum size.** Below
  roughly 260px wide, YouTube's embedded player doesn't render its own
  interactive controls and taps bounce out to the native app instead of
  playing inline (confirmed on a real Android device, not a browser
  quirk you can work around with CSS). `VIDEO_SIZES` encodes this — don't
  add a smaller preset without retesting on a real phone.
- **`route.date`'s "this week" default is only ever computed once, when the
  script first runs** — `let route = {view:'home', date: dateFromUrl() ||
  nearestSundayISO()}`, evaluated exactly once at load time, never again
  afterward. Every other path that falls back to a default re-reads
  `route.date` (already set, so `route.date || nearestSundayISO()` never
  actually re-triggers the fallback) rather than recomputing
  `nearestSundayISO()` fresh. On a tab kept open across midnight — very
  plausible for a bookmarked/PWA mobile tab left open for days without a
  real reload — the home view just keeps showing whatever Sunday was
  "nearest" back when the page first loaded, even once that's fallen
  behind the real current week. Reported for real: still showing last
  Sunday's setlist two days after that Sunday had passed. Fixed with
  `refreshStaleHomeDateIfNeeded()`, checked on regaining visibility/focus
  (`visibilitychange`/`focus` listeners near `route`'s own declaration) —
  deliberately NOT a timer, and deliberately gated two ways: (a) only acts
  when the calendar day has genuinely changed since last checked
  (`lastKnownTodayISO`), since visibility/focus events fire far more often
  than that — every app switch or screen lock on mobile — and (b) only
  advances `route.date` when it's *already in the past relative to today*
  (`route.date < today`), not merely "earlier than the freshly computed
  nearest Sunday" — a date you deliberately navigated to a few days ahead
  (a setlist staged for a Saturday, or any date beyond this week) would
  satisfy that weaker check too, well before it's actually stale, and get
  silently yanked back to "this week" out from under you. `route.date <
  today` is the strictly safer condition precisely because
  `nearestSundayISO()` is always `>= today` by construction — this never
  touches a date that's still current or upcoming, only one that can't be
  anything other than a stale leftover default.
- **The home view's default landing date is "nearest upcoming setlist,"
  not "nearest Sunday."** `nearestUpcomingSetlistDate()` (next to
  `datesWithSetlists()`, section: date helpers) looks at every date that
  already has a setlist built, keeps the ones `>= today`, and picks the
  soonest one — falling back to the original `nearestSundayISO()` only
  when nothing's been planned for any upcoming date. Added because an
  out-of-band setlist (a Saturday service staged ahead of the next
  Sunday) used to stay effectively hidden behind "this week" until its
  own Sunday rolled around, even though it was the setlist actually
  coming up next. Every call site that computes "the default date to
  land on" (the initial `route` literal, `refreshStaleHomeDateIfNeeded()`,
  the popstate handlers' no-state fallback, `render()`'s edit-view bounce-
  back, and the handful of `route.date || ...` defensive fallbacks in the
  song view/Present) uses this now, not `nearestSundayISO()` directly. Two
  exceptions, deliberately unchanged: the flat-setlist-migration bucket in
  `loadState()` (picks a date to file old pre-dated-setlist data under,
  not a "what should I show" decision) and the calendar popover's
  `#calToday` button, labeled "This week" — that's an explicit manual
  override promising the literal current week's Sunday, not the smart
  default, so it keeps calling `nearestSundayISO()` directly. If you add a
  new "what date should I show" call site, route it through
  `nearestUpcomingSetlistDate()` too, not `nearestSundayISO()`, unless
  it's genuinely one of these two exceptions.
- **The ‹/› date arrows step between actual setlist dates, not a flat
  7 days.** `stepToAdjacentSetlistDate(date, direction)` (next to
  `nearestUpcomingSetlistDate()`) looks for the nearest *other* date (in
  the given direction) that already has a setlist, and only falls back to
  the original `addWeeksISO(date, ±1)` when there isn't one — so the
  arrows still reach a blank future/past week to plan a new setlist or
  review an empty one, same as before this existed. Added for the same
  reason as `nearestUpcomingSetlistDate()` above, reported for real on
  the same out-of-band-setlist scenario: with a Saturday setlist (10/24)
  *and* the very next day's Sunday setlist (10/25) both already built,
  `›` from 10/24 used to skip straight past 10/25 to 10/31 (10/24 + 7)
  — so there was no way to step from "today's setlist" to "tomorrow's,
  already-built setlist" with the button that looks like it should do
  exactly that. This was first thought to also cover a separate-sounding
  complaint — wanting to land on tomorrow's setlist once today's service
  was over, instead of today's again — on the theory that a single
  explicit `›` tap solves it without needing any time-of-day logic. That
  turned out to only be half the story: it fixes manual navigation once
  you're already looking at the page, but says nothing about what shows
  on a fresh *open* of the app, which is the concept the home view was
  actually supposed to deliver on ("open the app, see what's next") and
  the part that was actually reported as the problem. See the next bullet
  for the fix that actually covers that case.
- **`getHomeDateCutoff()`/`isTodayPastCutoff()` decide when "today's
  setlist" stops being today's default**, since the arrows above only
  help once you're already on the page. Device-local, `"HH:MM"` (24h,
  default `14:00`), adjustable via the small time input under the
  calendar popover's "This week" button (`#homeDateCutoffInput`,
  `paintCalendar()`'s setup code). `nearestUpcomingSetlistDate()` now
  excludes today from its candidates once `isTodayPastCutoff()` is true,
  falling through to whatever's actually next (or `nearestSundayISO()` if
  nothing else is planned, same final fallback as before) — this is what
  makes a fresh open of the app in the afternoon land on tomorrow's
  setlist instead of today's finished one, which is the part the ‹/›
  arrow fix above couldn't reach. A single global cutoff rather than a
  per-setlist end time was a deliberate simplicity choice, explicitly
  confirmed rather than assumed — the rare day that runs long is expected
  to just nudge the one shared setting for that day, not require
  remembering to fill in a time on every setlist.
  `refreshStaleHomeDateIfNeeded()` (same section) also tracks
  `lastKnownPastCutoff` alongside `lastKnownTodayISO`, so a tab left open
  *within* the same day that crosses the cutoff while still showing
  today's setlist gets caught too, not just the already-handled midnight
  rollover — `cutoffJustCrossed` fires exactly once, right when the
  cutoff is newly passed, not on every later visibility/focus event that
  same evening. `nearestSundayISO()` itself is intentionally untouched by
  any of this — it's real-time-based by construction (`new Date()`
  directly), so it already reflects "right now" on every call; the cutoff
  concept only needed adding to the layer that decides whether *today
  specifically* should still count as a candidate.
- **`mergeSetlistsForPublish()` used to silently discard a pure
  reorder.** Scaffolding the merged result off `server` and only ever
  filtering by id (to drop local removals) or appending by id (to add
  local additions) meant a reorder with no add/remove alongside it never
  showed up in either operation — the published result was just `server`,
  byte-for-byte unchanged, however the editor had rearranged their own
  setlist with the up/down buttons. Reported for real: reordering and
  publishing the same setlist a date had been built around repeatedly
  looked like it had no effect. Reproduced directly against the merge
  function (a pure two-entry swap, no add/remove, published back
  identical to the pre-swap order) before fixing it, not guessed at from
  symptoms alone. Fixed by comparing this editor's local order against
  their own last-known-published baseline, restricted to the songs they
  share with it (comparing the full arrays doesn't work — any add/remove
  alone already makes them unequal) — if that order genuinely changed,
  the merge scaffolds off the local order instead of the server order
  (still respecting a concurrent removal or folding in a concurrent
  addition from someone else, same as before), otherwise it keeps
  deferring to whatever's live, exactly as before. Verified with eight
  scenarios covering every combination of local reorder/add/remove
  crossed with a concurrent server-side add/remove/reorder by someone
  else, not just the one reported case. Two editors reordering the same
  date concurrently still has no clean resolution — whichever publish
  lands second simply wins for order, the same "last publish wins"
  tradeoff already accepted elsewhere in this project (a song's own
  fields don't merge either).

  A second, more severe bug in the same function turned up later, also
  real and shipped: **a date this editor's device had simply never
  touched — no key at all in their local `STATE.setlists`, not even an
  empty one — got wiped off the published setlists entirely.**
  `const local = (STATE.setlists && STATE.setlists[date]) || []` treats
  "no key for this date" exactly the same as "key present, empty array" —
  but those mean two very different things: the second is a genuine
  local deletion (every song on that date removed, correctly meant to
  publish as gone), the first is "this editor has no opinion on this date
  at all," because their device never opened or built it. With `local`
  defaulted to `[]` either way, `removedSet` (every id in `base` not in
  `local`) came out as *all of `base`* for an untouched date whose
  baseline happened to be non-empty — read by the rest of the function as
  "this editor deliberately removed every song here," which zeroed out
  `result` and then dropped the date from `merged` entirely (the
  `if (result.length) merged[date] = result` at the end of the loop never
  fires for an empty result). Reported for real, and severe: one editor
  publishing from two different devices/browsers, where one device had
  never loaded several of the other device's more recently built dates,
  wiped those dates off GitHub every time *that* device published —
  eight setlist dates (2026-10-04 through 2026-11-15, including the
  *current* week by the time it was caught) disappeared and reappeared
  repeatedly across five real publishes as the two devices alternated,
  along with two songs that existed only in one device's local copy.
  Confirmed directly against the actual commit history (comparing each
  publish's `SEED_SETLISTS`/`SEED_SONGS` blocks against the ones before
  and after it) rather than guessed at, then recovered by hand: the
  missing songs and every missing date's song list were restored from the
  commit where they still existed. Fixed at the root by checking
  `Object.prototype.hasOwnProperty.call(STATE.setlists, date)` before
  computing `local` at all — a date with no key is now deferred to
  `server` wholesale (the same "untouched, so don't touch it" treatment a
  missing *top-level* field like `setlists` itself already gets in
  `loadState()`, just applied one level deeper, per date, within a field
  that already existed) and never enters the removal/reorder comparison;
  only a date whose key the editor's local draft genuinely has (`[]`
  included) still goes through that comparison exactly as before. If you
  add a per-date or per-key field anywhere else that's merged by
  comparing a local value against a baseline (the way `setlistKeyOverrides`
  already does, correctly, since it's compared key-by-key rather than as
  one array whose emptiness is ambiguous), make sure "key absent" and "key
  present but empty" stay distinguishable the same way — collapsing them
  with `|| []`/`|| {}` is exactly how both this bug and the earlier
  `setlistKeyOverrides` rollout-trap bug happened.
- **Songs had no merge logic at all until this was hit for real.** Unlike
  setlists and setlist key overrides (both fixed for exactly this class of
  bug already, see above), `publishToGithub()` used to serialize
  `STATE.songs` — this device's own local list, whatever it happened to be
  — straight into the `SEED_SONGS` block, wholesale, with no comparison
  against what was actually live. That's harmless as long as this device's
  local list is a superset of whatever's live, which is normally true (the
  page loads with the current live list already in it, and local edits
  only ever add to or change entries within it) — but breaks the instant a
  device's tab has been open since *before* a newer publish happened
  elsewhere. Shipped for real: a song added and published directly to the
  repo got published right back out of existence minutes later by a
  concurrent Publish from a device that simply hadn't reloaded since
  before that song existed — its local list was missing the song, so
  publishing overwrote the live file with that incomplete list. Confirmed
  directly: diffing the two commits showed the second one's only change
  was removing exactly the first one's added lines.

  Fixed with `mergeSongsForPublish()`, the same by-id treatment
  `mergeSetlistsForPublish()`/`mergeSetlistKeyOverridesForPublish()` already
  use, just keyed by song id instead of date/(date,songId):
  `extractSeedSongsFromText()` reads whatever's actually live at publish
  time (same marker-search approach as the setlist extractor), and for
  each id anywhere across server/local/baseline — this editor's own local
  version wins whenever their local list actually has that id (a genuine
  edit conflict between two editors on the *same* song still resolves
  last-publish-wins for that song's fields, the same already-accepted
  tradeoff as before); when local doesn't have the id, `publishedBaselineSongs()`
  (this editor's own last-known-published snapshot) decides whether that's
  a real local deletion (baseline had it, local doesn't → honor the
  delete, don't resurrect it from server) or pure staleness (baseline
  never had it either → this device never knew it existed, so defer
  entirely to whatever's live). The merged result is also what gets cached
  as this device's own new baseline and adopted into `STATE.songs`
  afterward (`STATE.songs = mergedSongs`), mirroring exactly how a
  successful setlist/override publish already adopts its own merged
  result locally — otherwise this device's view wouldn't reflect a
  just-deferred-in song from elsewhere until its next reload, and its own
  baseline cache would immediately read as stale again.

  Verified with four scenarios run directly against `mergeSongsForPublish()`
  (a song known only to the server deferred in correctly; a genuine local
  deletion honored even though the server still had it; a local edit to an
  existing song winning over the server's unedited copy; a brand-new local
  song included) and one full end-to-end run through the real
  `publishToGithub()` with the GitHub Contents API mocked via
  `page.route()` — reproducing the exact incident shape (local list
  missing a song that's actually live, plus an unrelated real local change
  to trigger the publish) and confirming the published output still
  contains the song that would previously have been wiped.
- **This is a single shared GitHub token model**, not per-user auth.
  Don't build anything that assumes a song or setlist's "owner" can be
  reliably identified beyond the free-text editor name stamped on the git
  commit.
- **`GH_REPO_OWNER`/`GH_REPO_NAME` are inferred from `location`, not
  hardcoded** (see "If you just forked this repo" above) — `inferGhRepoFromLocation()`
  reads them back out of `location.hostname`/`location.pathname` using
  GitHub Pages' own predictable URL shape, so a plain fork at a standard
  `*.github.io` address publishes to itself with zero constants to edit.
  This means a fork can never *accidentally* point at the original repo
  just by forgetting to update a constant — there's no constant to forget.
  What's left is the narrower case: a custom domain, where inference can't
  recover any owner/repo from an arbitrary hostname and falls back to the
  hardcoded `zzerross`/`hopescore` default, or someone explicitly setting a
  `*_OVERRIDE` that doesn't match where the page is actually hosted. For
  those, `publishToGithub()` checks `location.hostname` against the
  resolved `GH_REPO_OWNER` before publishing and **hard-blocks the
  publish** if they don't match — a single-button "Close" alert with no
  bypass, not a dismissible confirm. It's deliberately not a warning
  someone can click through: a confirm with a "continue anyway" button
  protects nobody, since the only people who'd ever see it are either a
  legitimate editor on the real site (who never sees it at all, because
  their hostname always matches) or exactly the custom-domain/mistaken-
  token case it exists to stop — and that case would just click through
  too. So there's no second button; publishing simply doesn't happen on a
  mismatch, period. The check is skipped for `file://`/localhost/
  `127.0.0.1`, so it never fires during local dev or the Playwright-based
  testing described below. If you ever change what `GH_REPO_OWNER` means
  or how the page is hosted (e.g. a custom domain via a `CNAME` file),
  update `inferGhRepoFromLocation()` and this check too, or it'll either
  stop firing when it should or start firing on your own legitimate
  deploy.
- **No automated test suite or CI ships in this repo.** Verification
  during development has consistently been ad-hoc Playwright scripts
  (headless Chromium), written per-change and run manually — not checked
  into the repo, since they're throwaway/scratch, not a maintained suite.
  If you set up testing for your fork, serve the file over a real local
  HTTP server rather than opening it as `file://` — several browser
  behaviors (fetch, service worker registration, YouTube embeds'
  `canEmbed` check based on `location.protocol`) only work correctly over
  http(s). Mock `https://api.github.com/repos/**` with Playwright's
  `page.route()` to test the publish flow without hitting a real repo.
- **No WebKit/Safari available for testing in this project's own dev
  environment, only Chromium** — if a bug is reported as Safari/iOS-
  specific, it can't be directly reproduced here; diagnosis has to lean on
  code review and known WebKit quirks, and a fix has to be verified for
  real on the reporter's own device, not just assumed from passing in
  Chromium.
- **`.song-badge` (the library row's editor-only setlist-order circle,
  `paintLibrary()`, section 7) needs `-webkit-appearance:none` — it's the
  one button in the whole app with both a transparent background and, in
  its unassigned state, zero text content.** Reported for real: on iOS
  Safari, an editor correctly logged in (confirmed the rest of that row's
  controls, including the ungated print-selection checkbox right next to
  it, worked normally) saw no circle at all where the order badge should
  be, making it impossible to build a setlist from that device. No
  `<button>` anywhere in this app has ever had its native appearance
  explicitly reset (`button{ font-family:inherit; }` is the entire global
  reset) — every other custom button either paints an opaque background
  (`.topbar-key-badge`, `.iconbtn`) or always has a visible icon/text
  character, either of which would mask iOS's own native button chrome
  (background gradient, corner radius, border) if it ever conflicts with
  the custom CSS. `.song-badge` is the only one with `background:
  transparent` and, before a song is added to the date's setlist, no
  content to render at all — exactly the combination most likely to come
  out fully invisible if iOS's native chrome overrides the custom
  `border`/`background` instead of yielding to them. Fixed by adding
  `-webkit-appearance:none; appearance:none;` (plus `padding:0;margin:0;`,
  since iOS's native button chrome can also impose its own default
  padding) directly to `.song-badge`, rather than a blanket `button{}`
  reset — every other button already renders fine, including on past
  reports, so a global change risks an unrelated regression this project
  has no way to check across real Safari versions. **Not verified on a
  real iOS device** (no WebKit/Safari engine is available in this
  project's own dev environment — see the entry above), only confirmed to
  still render and toggle correctly in headless Chromium (unaffected,
  since this never did anything there). If the badge is still invisible
  on a real iPhone/iPad after this, the cause is something else and this
  fix should be treated as ruled out, not re-applied harder.

## Read-only view layout invariants

Two hard requirements apply to every read-only view (Chords, Prompter,
Present, and the A4 print preview) that lays chord/lyric content into
columns or pages — not just the print view, even though that's the only
one currently affected in practice (see "If you're moving more views
toward A4 proportions" below). Keep both in mind before touching
`wrapRows()`/`wrapAligned()` or `paintPrintPreview()`'s section-grouping
(all section 6/7) — a real, shipped bug in each of these shape this
section, not a hypothetical concern.

1. **A part (a section header plus its chord/lyric rows — Verse, Chorus,
   Bridge, an auto-detected "Intro", etc.) must never be split across a
   column or page break.** If a part doesn't fit in what's left of the
   current column/page, the *whole part* moves to the next one — never
   half of it. In the print view this is `groupRowsIntoParts()` wrapping
   each part in its own `.print-part`, with that class's `break-inside:
   avoid` doing the actual enforcement at render time. The on-screen
   Chords view's own column layout (`flowFit()`/`chunkRows()`) already had
   an equivalent, independently-written safeguard before this was
   documented — it groups by *blank-line* boundaries rather than by
   section headers, which is usually equivalent (this app's convention is
   a blank line between parts) but isn't guaranteed to be if a song's body
   ever breaks that convention. If you ever unify these two mechanisms,
   prefer the section-header-based grouping (`groupRowsIntoParts()`) as
   the more precise definition of "part" — that's literally what the word
   means here. The one case this can't fix: a single part taller than an
   entire column/page — `break-inside:avoid` can only move content as a
   unit, it can't shrink it to make it fit, and nothing here attempts to.
2. **A single chord token must never be split across a wrapped line —
   ever.** `Dm7` rendered as `D` on one line and `m7` continuing the next
   is always a bug, no matter how narrow the column. This shipped for
   real: `wrapAligned()`'s break-point search used to be based only on the
   *lyric* line's spacing (the "primary" text passed to the old
   `findBreakPoints()`), not the chord line's — a chord sits wherever its
   change happens in the lyric, often mid-word, so a perfectly good lyric
   word-wrap point could land (and did land, in production) in the middle
   of a chord token on the line above it. `findBreakPoints()` now requires
   a cut position to be safe for *both* strings at once (`isSafeCutPoint()`),
   and if the column is so narrow that no safe point exists within budget,
   it searches forward past `maxChars` for the next one rather than ever
   slicing a token — the same thing a browser does on its own for an
   unbreakable long word under normal text wrapping (it overflows instead
   of getting mangled).

### If you're moving more views toward A4 proportions

The print view is the only one of the four read-only views that currently
lays content into real *pages* (not just columns) and enforces both
invariants above. If the A4 print view's layout holds up well enough to
become the shared layout engine for some or all of the on-screen views too
— an idea under consideration for this project, not yet started — both
invariants need to keep holding for whichever views adopt it; they're
requirements of the *layout*, not something specific to printing.
`wrapRows()`/`wrapAligned()` already don't know or care whether their
caller is on-screen or print, so invariant 2 travels for free to any new
caller. Invariant 1 (`groupRowsIntoParts()` + `.print-part`'s
`break-inside:avoid`) is currently wired up only inside
`paintPrintPreview()` and would need deliberately carrying over to
wherever else starts doing paginated or columned layout — it won't happen
automatically just by reusing `wrapRows()`.

### Auto/Manual is one toggle button, not two, and the pattern is the same in all three fit-mode views

Three places in the app let you pick between an auto-computed size and a
fixed one: the Chords view (`#fitToggle`), Present (`#presentFitToggle`),
and the A4 print view (`#printFitToggle`). All three render as a single
`<button class="iconbtn">` labeled `Auto`, highlighted (`.primary`) when
on — not two segmented buttons (`[Auto][Manual]`) like earlier in this
project's history. The two states (`fitMode` is always exactly `'auto'` or
`'wrap'` internally, everywhere) are mutually exclusive by construction, so
a second button for the off-state never said anything a plain on/off
toggle didn't already say — once this was pointed out, keeping it as two
buttons stopped making sense anywhere it appeared. The stored value stays
`'wrap'` (not renamed to `'manual'`) for continuity with existing
device-local `localStorage` data; only the displayed label reads `Manual`
(print toolbar) or is simply absent (Chords/Present just show the single
`Auto` button unhighlighted) — don't confuse the stored string with
whatever's actually displayed when reading this code.

**Turning Auto off freezes what Auto was just showing, not a stale stored
value.** Before this, clicking directly to leave Auto (not via A−/A+) fell
back to whatever fixed size/columns happened to be stored from a previous
Manual session (or a never-touched default) — which could be a completely
different size than what you were just looking at, a jarring jump. Now
each view's toggle handler seeds the Manual value from the real, just-
rendered Auto result before switching:
- Chords: `lastAutoFontSize` (set in `repaint()`'s Auto branch from
  `layoutChart()`'s own `result.size`) is written into this song's stored
  `chords` font size.
- Present: `presentLastAutoFontSize` (same idea, set in `paintPresent()`'s
  `requestAnimationFrame` callback) is written into this song's stored
  `chords` font size (only relevant with chords shown — chords-hidden is
  always Manual/fixed already, see `filterPresentRows()`'s caller).
- Print: `printLastAutoLayout` — Auto decides font size *and* column count
  independently per song, but Manual is one shared value for the whole
  batch, so there's no single unambiguous "current value" the way the
  other two views have one song in view at a time. The **first displayed
  song's** computed `{fontSize, columns}` is used as that seed — a
  reasonable representative pick, not a precise one.

A-/A+ continue to work exactly as before in every view (switch this song
to Manual, seeded from whatever delta was just applied — unrelated to the
freeze above, since an explicit delta already *is* the new value).

**A related gap this surfaced and fixed in passing**: the Chords/Present
font-size labels (`#fontSizeLabel`/`#presentFontLabel`) previously only
ever updated from the Manual-mode bump functions, so while Auto was active
they kept showing whatever was last stored for Manual — not the size Auto
was actually rendering at. This meant the number on screen didn't match
what the freeze-on-toggle-off above would capture. Both labels are now
also updated live, right after `layoutChart()`'s Auto branch resolves (see
`result.size` in both `repaint()` and `paintPresent()`).

### Print now honors a per-date key override

Reported directly: an editor set a per-date key override for a song (see
"Per-date key overrides" above — e.g. singing "How Great is Our God" in G
for tomorrow's setlist even though it's registered as A), then printed
that setlist to hand out charts, and the printed sheet still showed the
song's own registered key (A), not the override (G) — the exact key the
band was actually about to play in that date. This was the documented,
deliberate behavior up to this point: `renderPrintSongAt()`/
`searchAutoPrintLayout()` both always called `computeSongRows(song,
'original', null)`, hardcoded, regardless of `date` — the reasoning being
that Print had no transpose concept at all, and giving it one would be a
bigger, separate feature. A per-date key override turned out to be
narrower than that reasoning accounted for: it isn't "let the person
printing pick an arbitrary transpose," it's "this date's chart should
show the key the override already says is being played," which print
already has everything it needs to answer (the date being printed) without
growing a general transpose UI of its own.

Fixed by giving both functions a `date` parameter (threaded through from
`paintPrintPreview()`'s own `printDate` — already tracked module-level
state, set by `openPrintPreview(date, songIds)`, and used whether printing
a date's setlist or an explicit library selection, since either case still
has a "date this is being printed for") and, right where the old hardcoded
call was, checking `setlistKeyOverride(date, song.id)` first: an override
present renders via `computeSongRows(song, 'transposed',
effectiveSongKeyValue(song, date))` (the same shift the regular song
view's/Present's Transpose mode would use for that override), falling
through to the exact same `'original'`/`null` call as before when there
isn't one — so every song on every date that has never had an override set
prints byte-for-byte identical to before this fix. Applies to both print
fit modes (Manual's `renderPrintSongAt()` and Auto's
`searchAutoPrintLayout()`) since both used to have the same hardcoded call
independently.

Deliberately still narrower than a real "print in any transposed key"
feature — there's no UI in the print view itself to pick a key, only the
already-existing per-date override decides it, and only for a song that
actually has one set for the date being printed. General Transpose mode
(picked from the song view's/Present's own key badge) still has no effect
on Print, exactly as documented for the key/chord display modes elsewhere
in this file — this fix is specifically about the override, not about
Print gaining a transpose mode of its own.

Verified with Playwright: (1) setting an override for a song on one date
and printing that date (both as its setlist and as an explicit selection)
renders different HTML than printing the same song on a date with no
override, in both Manual and Auto fit modes; (2) printing the same
overridden song on two *different* unrelated dates, neither of which has
an override, renders identically (no accidental cross-date bleed); (3) a
full-library sweep — every song in the seed library, printed on a date
with no overrides at all, in both fit modes — completed with no thrown
errors and no empty output, confirming the new `setlistKeyOverride()`
lookup doesn't break rendering for the common (no-override) case.

### Printing has one entry point, not two

`renderHomeView()` used to have two separate ways into the A4 print
preview: the top-toolbar `🖨` button (`#btnPrintSetlist`, always printed
*this date's setlist*), and a second "Print preview (A4)" button that only
appeared in a bar beneath the library once you'd checked one or more songs
there (independent of any setlist — e.g. to proof a batch of new/edited
charts without staging them into a setlist first). Two buttons for
"print," picked by which one happened to be visible, was one too many.

`🖨` is now context-aware instead: if the library below has anything
checked (`selectedIds.size`), clicking it prints that selection; otherwise
it falls back to the date's setlist, exactly as before
(`openPrintPreview(date, selectedIds.size ? [...selectedIds] : undefined)`
— `openPrintPreview`'s own `songIds || null` turns that `undefined` back
into "use the setlist"). `syncPrintSetlistBtn()` keeps the button's
enabled state and tooltip (`Print this setlist` vs. `Print N selected
songs`) matching whichever mode it would actually act on right now; it's
called both from `paintSetlist()` (setlist changes) and
`paintSelectionBar()` (library selection changes), since either can flip
which mode that is. The library's own checkboxes, search, sort, and
select-all are untouched — only the print *trigger* moved, from a second
button to the existing one; the selection bar now just shows a count (no
`Clear` button — see below).

**No separate "Clear" button, on purpose.** Unchecking already covers
deselecting: one row at a time, or toggle the select-all checkbox off to
drop every *currently visible* one at once. A dedicated Clear button was
considered and dropped — `.library-select-bar` isn't sticky, so it scrolls
out of view right along with the select-all checkbox above it, meaning
Clear never actually saved a scroll-back-to-the-top trip the way a sticky
toolbar button might have. The one case unchecking doesn't cover as
directly: a selection built up across *several different search terms*
(searching "a," checking some, then searching "b" and checking more —
supported on purpose, see the comment on the select-all checkbox's own
`change` handler) — select-all only ever acts on what's currently visible,
so clearing a cross-search selection needs the search box cleared first,
then select-all toggled off. Left as a real but narrow rough edge rather
than reintroducing a button for it.

If you add a third way to build a song list to print (e.g. a future
"queue" — see the earlier queue discussion in this project's history), run
it through this same `🖨` + `selectedIds`-style pattern rather than adding
yet another print button.

### Experimental: per-song auto font size in the A4 print view

- **`Manual`** (the original default, unchanged behavior): one global font
  size and column count for every song in the batch, same as before this
  feature existed, adjustable with A−/A+ and the 1/2-column toggle.
  `renderPrintSongAt()` — relies on native CSS `column-count` to balance
  content across columns, since it only ever targets one sheet.
- **`Auto`**: decides, independently **per song**, the column count, page
  count, and font size that together get the content as large as possible
  while still satisfying *both* (a) the whole song fits, and (b) **no row
  needs to wrap at all** — not even one chord+lyric pair. Because Auto now
  decides columns itself, the 1/2-column toggle has nothing to apply to in
  this mode and is visibly disabled (`.seg.disabled`, toggled in
  `paintPrintPreview()`) rather than left clickable with no effect.

#### Auto's goal is the largest readable text, not the fewest columns

`searchAutoPrintLayout()`'s underlying premise: the person printing doesn't
care whether it's 1 column or 2, only that the text ends up as large as
page count allows — so column count is never a reason to stop searching
early. A song that already fits nicely in 1 column at some font might still
fit 2 columns at a *meaningfully bigger* one (each column only needs to
hold roughly half the lines), so **both column counts are always tried**,
and whichever reaches the larger font size wins (`bestForColumns()` finds
the best font for one fixed column count; `bestForPageBudget()` runs it for
both 1 and 2 columns and keeps the winner — a tie keeps 1 column, the
simpler layout, since it cost nothing to prefer it). This was deliberately
rebuilt from an earlier "ladder" version that stopped at the first column
count that fit *at all* (1 column first, 2 only as a fallback) — verified
against the real 37-song seed library that this under-used 2-column
headroom: several songs jumped by 2-6pt once 2-column was actually
compared against 1-column instead of only reached on 1-column's outright
failure (e.g. one real seed song went from 8pt/1-column to 14pt/2-column).

Page count is still a real escalation step, though, not folded into the
same "always try both" comparison — more pages always "helps" fit a bigger
font in the limit, which would defeat the one-sheet-per-song idea this
print view started from. So `bestForPageBudget(1)` (both column counts,
within a single page) is tried first; only if **neither** column count fits
within 1 page at any font down to `PRINT_FONT_RANGE`'s floor does the
search move to `bestForPageBudget(PRINT_AUTO_MAX_PAGES)` (currently 2) and
repeat the same 1-vs-2-column comparison there. If nothing satisfies both
conditions anywhere, it falls back to 2 pages/2 columns at the floor size
anyway, with wrapping allowed and any still-unplaced content appended to
the last page's last column — same "last resort" shape as `Manual` at too
large a font, or as the on-screen Chords view's own `flowFit()` fallback.

Because a song can now span more than one physical page, Auto can no longer
lean on native CSS `column-count` the way Manual does — deciding what
spills onto a *second* page requires knowing exactly where content gets
cut, which column-count balancing doesn't expose. So Auto measures and
places columns manually instead, mirroring the on-screen Chords view's own
`chunkRows()`/`countFittingChunks()`/`flowFit()` approach rather than
reusing it directly (print groups by `groupRowsIntoParts()`'s section-header
parts instead of Chords' blank-line chunks, and measures against a real A4
page's content height instead of the on-screen chart box):

- `countFittingPrintParts()` — binary-searches how many leading parts fit in
  one column (parallels Chords' `countFittingChunks()`).
- `flowPrintPage()` — fills up to a given column count for ONE page,
  newspaper-style, returning whatever didn't fit as `overflow` (parallels
  `flowFit()`).
- `bestForColumns()` — runs `flowPrintPage()` once per page for a *fixed*
  column count and page budget, feeding each page's `overflow` into the
  next, and returns the largest font size (and resulting page layout) that
  fits cleanly, or `null`.
- `renderAutoPrintSheets()` — renders the decided layout as one
  `.print-sheet-fit`/`.print-sheet` pair per page (`.print-cols`/`.print-col`
  flex children, placed at the already-decided widths — not CSS
  `column-count`, which would just try to re-balance content this code
  already placed deliberately). The title/description render only on the
  first page.

**A trap worth knowing if you touch this again**: the title/description
rows sit *above* the columns on page 1 only, but take up real height that
has to come out of page 1's budget before the columns get whatever's left.
An early version of this measured each page's columns against the *full*
page height on every page including page 1, which let page 1's columns
measure as "fitting" and then silently push past the real page boundary
once the title/description height was added back on render — invisible
on screen (the `.print-sheet-fit` wrapper just scrolls), but a real extra
page in the actual printed/PDF output, caught only by checking a real
`page.pdf()` page count, not by inspecting the DOM. `measurePrintHeadRowsHeight()`
+ `searchAutoPrintLayout()`'s internal `pageBudget(pageIndex, fs)` fixes
this: page 1's budget is `pageContentHeight - headRowsHeight`, every later
page gets the full `pageContentHeight`. If you change what renders above
the columns on page 1, make sure the budget calc still accounts for it.

Both Auto and Manual still reuse the same `wrapRows()`/`groupRowsIntoParts()`
primitives, so both read-only layout invariants above still hold regardless
of mode, column count, or page count.

This whole fit-mode toggle is deliberately stored in device-local
`STATE.settings.printFitMode`, not in the published `printPrefs` — the
per-song-vs-global question isn't settled yet (see the queue/per-view-
settings discussion this was born from), so it's kept as a local experiment
you can try without it affecting anyone else's view or getting published.
If/when a direction is settled, decide then whether this should move into
`printPrefs` (team-wide) or stay device-local permanently. This column/page
search is Auto-only by deliberate choice, not an oversight — Manual's whole
point is a user-chosen fixed size/column count, and "doesn't fit" isn't
really a Manual concept (it already accepts wrapping and scrolling overflow
by design).

## Making a change, end to end

1. Edit `hopescore.html` directly — no build step.
2. Syntax-check the script before testing in a browser:
   `node -e "require('fs').writeFileSync('/tmp/s.js', require('fs').readFileSync('hopescore.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1])" && node --check /tmp/s.js`
3. Open the file in a browser (ideally over `http://`, not `file://` — see
   above) and exercise the actual feature you changed.
4. Commit and push directly to your fork's default branch — GitHub Pages
   redeploys automatically. There's no PR/review gate in this project's
   own workflow (it's a small team's internal tool), but that's a choice
   you can change for your fork if you want one.
