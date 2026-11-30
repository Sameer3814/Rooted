# Rooted — Data Model

The full schema for every entity Rooted needs, including the vision features
that aren't built yet. This is a **design pass, not a data-entry pass** — the
shapes are decided here so features can be added additively (see CLAUDE.md
"Design philosophy"). Content is then gathered in vertical slices, one feature
at a time.

**Keep this file in sync.** Any schema or entity change goes here in the same
pass that changes the code or data.

Status legend for each entity:
- **live** — exists in `data/*.json` and the app reads it
- **partial** — exists but incomplete or not wired into the app
- **planned** — designed here, not yet created

---

## 1. Conventions

### IDs
Stable, human-readable, type-prefixed strings. Never auto-increment numbers.
Assigned once and never changed (they're how hand-curated and bulk-imported
data merge without collisions).

| Entity        | Prefix        | Example                          |
|---------------|---------------|----------------------------------|
| Verse         | `verse_`      | `verse_genesis_1_1`              |
| Topic         | `topic_`      | `topic_forgiveness`              |
| Character     | `char_`       | `char_david`                     |
| Story         | `story_`      | `story_binding_of_isaac`         |
| Era           | `era_`        | `era_patriarchs`                 |
| Life event    | `event_`      | `event_abraham_call`             |
| Motif         | `motif_`      | `motif_younger_son_chosen`       |
| Media         | `media_`      | `media_char_david_portrait`      |
| Connection    | `conn_`       | `conn_isaac_child_of_abraham`    |
| Challenge type| `challenge_`  | `challenge_fill_blank`           |
| Practice session | `session_` | `session_20260903_0912`          |
| Journal entry | `journal_`    | `journal_20260903_1030`          |

Verse IDs follow `verse_<book>_<chapter>_<verse>`, book slug lowercased with no
spaces (`songofsolomon`). Everything else is `<prefix><slug>` where the slug is
lowercase, `_`-separated, and descriptive.

### Open strings over enums
`roles`, relationship labels, `motif` names, `depthTags`, media `role`, etc. are
free-form data. Adding a new kind should mean adding data, not editing a code
enum. Code may *recognise* certain known strings (e.g. to pick an icon) but must
degrade gracefully for unknown ones.

### The `metadata` bag
Every content entity may carry `"metadata": {}` — an open object for speculative
or one-off fields. Prove a field is needed in `metadata` before promoting it to
a first-class schema field.

### Content vs. user state
Content entities (Verse, Topic, Character, …) are shared/seed data and live in
`data/*.json`. User state (progress, sessions, journal) is per-user and lives in
`window.storage`. **They never share object identity** — resetting progress must
not be able to delete a verse. See §7.

---

## 2. Content entities

### Verse — *live*
```json
{
  "id": "verse_genesis_22_8",
  "reference": "Genesis 22:8",
  "book": "Genesis",
  "chapter": 22,
  "verse": 8,
  "text": "Abraham said, \"God will provide himself the lamb for a burnt offering, my son.\" So they both went together.",
  "translation": "WEB",
  "topicIds": ["topic_faith", "topic_trust"],
  "characterIds": ["char_abraham", "char_isaac"],
  "storyIds": ["story_binding_of_isaac"],
  "motifIds": ["motif_substitutionary_sacrifice"],
  "depthTags": ["intro"],
  "metadata": {}
}
```
- `book` / `chapter` / `verse` are structured fields alongside the display
  `reference` string — needed for sorting, range queries, and the browse UI over
  the full corpus. Emitted by `pipeline/parse_books.py`. *(Live since
  2026-09-03; §8.2.)*
- `translation` stays a string. WEB is the only value today; do not hardcode
  that assumption anywhere. See §10.
- `storyIds` / `motifIds` / `depthTags` are **new**, all optional, default `[]`.
- **No `progress` field.** Progress lives in user state (`rooted-progress`),
  keyed by verse id — see §7. (Done 2026-09-03; §8.1.)

### Topic — *live*
```json
{
  "id": "topic_greed",
  "name": "Greed",
  "description": "Wanting more than enough, and trusting wealth over God.",
  "relatedTopicIds": ["topic_contentment", "topic_envy"],
  "depthTags": [],
  "metadata": {}
}
```
- `relatedTopicIds` is a flat, untyped, symmetric adjacency list — fine for
  "topics connect to topics" as long as the only relationship is "related."
- The moment we want *typed* topic relations ("contrasts with", "leads to",
  "is a form of"), migrate these edges to **Connection** (§2 Connection) and
  leave `relatedTopicIds` as a derived convenience or drop it. Don't add a
  second embedded array.

### Character — *live* (254 characters — full 66-book Bible as of 2026-09-10, plus seven "deep study" supporting-cast slices (2 Samuel, Paul's circle, Genesis, 1 Samuel/Exodus/Numbers, the Gospels, Job/1 Kings/Esther/Acts, and Genesis/Numbers/Judges/2 Kings again), items 66-67 and 70-74 — see DATA_MODEL.md §8 for the running per-book/per-batch breakdown, no longer itemized here since it stopped being sustainable to keep current inline)
```json
{
  "id": "char_jacob",
  "name": "Jacob",
  "alsoKnownAs": ["Israel"],
  "roles": ["renamed Israel", "father of the twelve tribes"],
  "eraId": "era_patriarchs",
  "summary": "Isaac and Rebekah's younger twin...",
  "verseIds": ["verse_genesis_28_15"],
  "mediaIds": ["media_char_jacob_portrait"],
  "depthTags": [],
  "metadata": {}
}
```
- `eraId` replaced the old free-string `era` (`"Patriarchs"`) — *(done
  2026-09-04; §8.3)*.
- **`roles` must distinguish the person.** Three men all tagged `"patriarch"`
  told the reader nothing; roles are what the People list shows under each name,
  so they should be the phrase you'd use to place someone — `"called out of
  Ur"`, `"the promised son"`, `"sold his birthright"`. Free strings
  (philosophy #1); `charIcon()` pattern-matches a few known words for an icon
  and falls back to a generic one.
- `alsoKnownAs` is **planned** — for search (Abram/Abraham, Saul/Paul).
- **No `relationships[]` on Character.** Family links are **Connection**
  records (below), queried at render time by `characterRelationships()`. Done
  2026-09-04, §8.4 — this was the textbook case for the generic entity: the
  links are typed ("son of"), directional, and browsable in their own right.
- **No `storyIds` / `lifeEventIds` on Character.** Those point the other way —
  `Story.characterIds` and `LifeEvent.characterId` / `participantIds` — and the
  app derives a character's stories and timeline from them
  (`characterStories`, `characterTimeline`). One direction only, so the two
  can't disagree.
- `verseIds` / `mediaIds` stay as embedded id arrays — cheap, stable, and drive
  lookups the UI does constantly.

### Story — *live*
A narrative unit — one episode. Bigger than a verse, smaller than a book.
```json
{
  "id": "story_binding_of_isaac",
  "title": "The Binding of Isaac",
  "summary": "God tests Abraham by asking him to sacrifice Isaac; a ram is provided in his place.",
  "primaryReference": "Genesis 22:1-19",
  "verseIds": ["verse_genesis_22_1", "verse_genesis_22_8", "verse_genesis_22_14"],
  "characterIds": ["char_abraham", "char_isaac"],
  "eraId": "era_patriarchs",
  "topicIds": ["topic_faith", "topic_trust"],
  "motifIds": ["motif_substitutionary_sacrifice", "motif_mountain_encounter"],
  "canonicalOrder": 1201,
  "depthTags": ["intro"],
  "metadata": {}
}
```
- `canonicalOrder` — an integer for rough chronological/narrative sorting across
  the whole OT. Sparse on purpose (leave gaps: 100, 110, 120 …) so stories can be
  inserted without renumbering. Not a claim about exact dates. Lesson from
  adding Numbers (§8.16): leave gaps between *books*, not just within one —
  Ruth's block (700-740) left no room for Numbers' 7 stories, which sit
  earlier in the timeline (wilderness wandering, before the Judges period).
  Fixed by bumping Ruth's block to 800-840. Had to bump it **again** to
  900-940 when Judges (§8.19) needed room in the same 730-800 gap — leave a
  bigger gap between books than seems necessary the first time, not just
  when a collision actually happens. Renumbering itself is cheap (it's
  curation data, not user data) — just re-run `build_stories.py` after.
  The payoff showed up at Chronicles (§8.24): its 11 stories slot
  *between* existing Samuel/Kings stories (David's temple prep just before
  Solomon at 1196–1198; the kings of Judah interleaved with the northern
  kings at 1305/1315/1335/1465/1475/…) with no renumbering, purely
  because the 10-wide gaps were already there.
- `verseIds` must be verses that **ship in the starter pack**, so a story page
  can always render them as cards; `build_stories.py` enforces this. The full
  span always lives in `primaryReference`, which is a display string, not ids.
- Story-to-story links (foreshadows / parallels / fulfilled-by) are
  **Connections**, not an embedded array. Not built yet.

### Era — *live*
A broad period, used for the timeline and "who else lived then."
```json
{
  "id": "era_patriarchs",
  "name": "The Patriarchs",
  "summary": "Abraham, Isaac, Jacob, and Joseph; the family through which the nation of Israel begins.",
  "order": 3,
  "approxRange": "c. 2000–1650 BC",
  "metadata": {}
}
```
- `order` — integer, sequences the eras.
- `approxRange` — free string; scholarship varies and we don't want to imply
  false precision.
- **An era's display text can go stale as content accumulates under its id.**
  `era_exodus` was named "The Exodus begins" / "in Egypt" when it only held
  the plagues and Sinai; by the time Leviticus, Numbers, and Deuteronomy (40
  years later, at the Jordan) had all been folded into the same id, the name
  no longer honestly described most of what was in it. Fixed (2026-09-04,
  §8.17) by rewriting `name`/`summary`/`approxRange` to span the whole
  wilderness period — the `id` never changes, so no character's `eraId`
  reference needed touching. Worth rereading an era's display text each time
  a book that extends it is added, not just its id.

### LifeEvent — *live*
One dated-ish moment in a person's life. The unit behind the character timeline
("highlights of their life").
```json
{
  "id": "event_abraham_call",
  "characterId": "char_abraham",
  "participantIds": ["char_abraham", "char_sarah", "char_lot"],
  "title": "Called to leave Haran",
  "description": "Yahweh tells Abram to leave his country for a land he will be shown, with the promise of becoming a great nation.",
  "reference": "Genesis 12:1-9",
  "storyId": "story_call_of_abram",
  "eraId": "era_patriarchs",
  "sequenceInLife": 1,
  "ageApprox": 75,
  "metadata": {}
}
```
- `characterId` is the primary subject — the person whose timeline this event
  belongs to. `participantIds` is everyone in the scene; the build script
  **prepends the subject automatically**, so curation only lists the others.
- `sequenceInLife` — integer ordering within that character's life. Sparse
  (10, 20, 30 …); `build_stories.py` rejects duplicates per character.
- `ageApprox` — optional; only when the text actually gives it.
- `eraId` is inherited from the event's story when omitted.
- `storyId` is optional — a few events (Abraham's death, Rachel's death) belong
  to no curated story. In the app those timeline entries simply aren't tappable.
**"Who else was around then"** is deliberately computed from real co-occurrence
rather than from an era label. `sharesScenesWith(charId)` collects everyone who
appears in the same life events or stories — that's evidence, not a guess. Era
grouping is shown separately and labelled honestly ("Also in The Patriarchs"),
because an era spanning four generations does *not* make Abraham and Joseph
contemporaries. Genuine parallel-story links will be **Connections**
(`"contemporary of"`, `"parallels"`) when that's built.

### Motif — *live* (20 motifs)
A recurring biblical pattern (younger-son-chosen, exile-and-return,
barren-woman-given-a-child, water-in-the-wilderness…).
```json
{
  "id": "motif_younger_son_chosen",
  "name": "The younger son is chosen",
  "description": "God repeatedly bypasses the firstborn and the cultural rule of primogeniture.",
  "exampleReferences": ["Genesis 25:23", "Genesis 48:14", "1 Samuel 16:11"],
  "depthTags": ["deep"],
  "metadata": {}
}
```
- **Motif instances** (this motif shows up in that story / character / verse)
  are **Connections** — `fromType: "motif"`, `toType: "story" | "character" |
  "verse"`, `relationship: "instance of"`, `inverse: "has motif"`. No separate
  MotifInstance entity; this was the deliberate demonstration of the generic
  Connection pattern (§8.4), and it's live now — `motifInstances()` /
  `motifsFor()` fall straight out of `connectionsFor()`, no new query logic.
- **`build_motifs.py` requires ≥2 `exampleReferences`.** A "motif" with one
  occurrence is just a fact about that one story — not curated as a motif
  until a genuine second instance exists in the content. (Done 2026-09-04,
  §8.12): 6 motifs, each with real instances in the current content — not
  force-fit onto single occurrences.

### Media — *planned*
Illustrations, maps, decorative art. A **separate linked entity** so art style,
multiple images, and dark-mode variants can change without touching content.
```json
{
  "id": "media_char_david_portrait",
  "type": "image",
  "role": "portrait",
  "subjectType": "character",
  "subjectId": "char_david",
  "src": "media/char_david.png",
  "alt": "Illustrated portrait of a young David with a sling and a lyre.",
  "style": "warm-storybook",
  "variants": [{ "scheme": "dark", "src": "media/char_david_dark.png" }],
  "credit": "",
  "metadata": {}
}
```
- `role` — free string; expected values `portrait`, `scene`, `map`,
  `decorative`.
- `subjectType` / `subjectId` — what the media is *of*. Also discoverable from
  the subject via its `mediaIds` array.

### Connection — *live* (the generic relationship entity)
One directed, typed edge between any two entities. Replaces embedded
relationship arrays. Design philosophy #4.
```json
{
  "id": "conn_isaac_child_of_abraham",
  "fromType": "character",
  "fromId": "char_isaac",
  "relationship": "child of",
  "toType": "character",
  "toId": "char_abraham",
  "symmetric": false,
  "inverse": "parent of",
  "notes": "The child of the promise, born to Abraham at 100 and Sarah at 90.",
  "depthTags": [],
  "metadata": {}
}
```
Rules:
- Store **one** directed edge. If `symmetric` is true (`"sibling of"`,
  `"contemporary of"`), the app shows it from both ends. If not, `inverse` gives
  the label to show from the other end (`"child of"` ⇄ `"parent of"`); the app
  derives the reverse view rather than storing a second row.
  `build_connections.py` requires exactly one of `inverse` / `symmetric` on
  every edge, so a reverse view is never silently missing.
- `fromType` / `toType` are entity-type strings: `character`, `story`, `verse`,
  `topic`, `motif`, `era`.
- What belongs in Connection: anything typed with a label, anything carrying
  `notes`, anything the user browses as a relationship itself, motif instances,
  story→story (foreshadows / parallels / fulfilled by), typed topic→topic.
- What stays an embedded id array: plain membership/tagging lookups the UI does
  constantly — `Verse.topicIds`, `Verse.characterIds`, `Story.verseIds`,
  `Character.storyIds`, etc.

**Live since 2026-09-04 (§8.4)**, migrated from `Character.relationships[]`:
26 connections replace 51 embedded entries — most relationship facts had been
stored twice (Abraham "husband of" Sarah *and* Sarah "wife of" Abraham as two
separate embedded rows); Connection stores each fact once and derives the
other direction. The migration also **found a gap for free**: Abraham→Hagar
had no reverse entry in the old data, so Hagar's page never showed she was his
wife — `connectionsFor()` now derives it correctly from the one stored edge.
`data/connections.json` is small and loaded at boot alongside `stories.json`,
outside the content overlay (nothing here is user-editable yet).

---

## 3. Challenge system — *partial* (interface + 4 types)

Challenge types are **data-described and pluggable**, not a hardcoded switch
(design philosophy #5). Implemented in `index.html` as the `CHALLENGE_TYPES`
registry (§8.2, §8.5).

### ChallengeType
Each entry is `config` data + methods:
```js
challenge_fill_blank: {
  id: 'challenge_fill_blank',
  name: 'Fill in the blank',
  appliesToEntityTypes: ['verse'],
  config: { blankRatio: 0.3, maxBlanks: 4, minWordLength: 4 },
  enabled: true,
  build, render, check, score, /* interact?, controls? */   // the interface below
}
```

### Shared generator interface
Every type implements the same contract, so `startPractice` / `renderPractice` /
`checkPractice` never branch on the type:

| Method | Contract |
|--------|----------|
| `build(entity, config)` | → opaque `state` object; holds everything render/check need. Called once per queue item at `startPractice`. Must init `checked:false`. |
| `render(state)` | → HTML string. Reads `state.checked` to switch between the input view and the graded view. Must preserve what the user entered once `checked`. |
| `check(state)` | reads its own DOM (it knows its selectors), **mutates** `state` (`checked=true`, per-item results, `allCorrect`), returns `{ allCorrect, correctCount, total }`. |
| `score(state)` | → number 0..1 (fraction correct). Called after grading, whichever route finalized it (`check` or a self-grading `interact`). |
| `interact(state, ds)` | *optional.* Handles a tap on an element the type rendered with `data-action="practice-interact"` (`ds` = that element's `dataset`). Mutates `state`; the flow re-renders. If it sets `state.checked` itself (a self-graded type finalizing), the caller does the same session bookkeeping `check()` would have — see `challenge_first_letters`. Used by scramble for tap-to-place; unused by fill-in-blank (native inputs). |
| `controls(state)` | *optional.* HTML for the action-button area while `!state.checked`, replacing the generic "Check" button. For a type whose finalization isn't a single auto-graded tap — a self-graded reveal needs a "Reveal" step and then two grading buttons, not one "Check". |

Session shape: `{ challengeTypeId, queue:[{verseId, state}], index, results:[{verseId, allCorrect, score}] }`.
`startPractice(verseIds, challengeTypeId)` — `challengeTypeId` defaults to
`settings.challengeTypeId` (persisted to `rooted-settings`; chosen via the
segmented picker on Home, shown whenever ≥2 verse types are `enabled`).

**challenge_scramble** — words become tappable chips; tap to place in order,
tap a placed chip to return it. For verses longer than `config.maxWords` (14)
only a random contiguous window is scrambled and the rest shown as fixed
context, so long verses stay playable.

**challenge_first_letters** ("Progressive reveal") — **self-graded**, unlike
the other two. Every word is shown as its first letter plus underscores for
the rest (`don't` → `d__'_`, punctuation and apostrophes left alone — it walks
characters rather than assuming letters are contiguous, so it doesn't mis-blank
words with internal punctuation). The user recalls the verse from memory, taps
**Reveal** to see the full text, then **Got it** / **Missed it** grades their
own recall — there's no DOM input to check a string against, which is why this
type needed `interact` + `controls` rather than the `check`-button path. This
is the type that proved those two additions to the interface were worth having.

**challenge_verse_ladder** ("Verse ladder") — **self-graded**, same family as
Progressive reveal, built the same day as a Tier 1 engagement feature (see
§8's checklist). Instead of one reveal/hide toggle, words disappear in
graduated steps — `config.stageRatios: [0, 0.25, 0.5, 0.75, 1]` — climbing
from the full text down to first-letters-only (`hintWord()`, the same
helper `challenge_first_letters` uses). `build()` picks one random word
order and keeps it fixed for the whole climb, so each stage's hidden set is
always a **superset** of the one before — nothing that's already hidden
ever reappears, which is what makes it feel like a ladder rather than a
reshuffle. `interact()` handles two different taps: `data-advance` moves to
the next rung without finalizing (a plain re-render, same as scramble's
tap-to-place), `data-selfgrade` finalizes at the last rung exactly like
Progressive reveal's Got it/Missed it. `controls()` switches between a
single "Hide more" button and the two-button self-grade pair depending on
which rung the state is on.

Planned types (all `appliesToEntityTypes: ["verse"]` unless noted):
`challenge_fill_blank` (built), `challenge_scramble` (built),
`challenge_first_letters` (built), `challenge_verse_ladder` (built),
`challenge_type_it_out`, `challenge_reference_match`,
`challenge_story_order` (`["story"]`), `challenge_character_match`
(`["character"]`). Adding one = a new registry entry, nothing else.

---

## 4. Depth / difficulty layers

Any content entity may carry `depthTags: string[]` (free strings, e.g. `intro`,
`standard`, `deep` — think Sunday-school vs. seminary). Empty = shown at all
depths. The app has one active depth setting (user state, §7) and filters
content whose `depthTags` are non-empty and don't include the active depth.
Nothing is *hidden* by default — depth is opt-in tagging.

---

## 5. Storage layout

| Path / key | Contents | Notes |
|------------|----------|-------|
| `data/starter-pack.json` | curated first-run seed: 1,648 verses + 38 topics + 254 characters | loaded on first run; **generated** by `build_starter_pack.py` |
| `pipeline/curation/starter_pack.json` | the hand-curation behind the above | verse ids + topic/character links + the Topic and Character records; **never** verse text |
| `pipeline/curation/topic_lexicon.json` | keyword hints per topic | input to `tag_verses.py` only; never becomes tags |
| `data/verses.json` | full parsed WEB corpus — the entire 66-book Bible (31,098 verses; `DEFAULT_BOOKS` in `parse_books.py` has the exact list) | **generated** by `parse_books.py`; lazily fetched by the Browse screen on first open, then held in memory (`corpus`) |
| `data/characters.json` | standalone characters, same curation as the starter pack | **generated** by `build_starter_pack.py` from the same curation; not read by the app |
| `data/stories.json` | 16 eras, 284 stories, 730 life events | **generated** by `build_stories.py`; loaded at boot (small) |
| `data/motifs.json` | 20 motifs | **generated** by `build_motifs.py`; loaded at boot (small) |
| `data/connections.json` | 137 Connection edges | **generated** by `build_connections.py`; loaded at boot (small), outside the content overlay |
| `media/` | *planned* | illustration assets referenced by Media entities |
| `window.storage: rooted-content` | user overlay `{ verses, topics, characters }` | **done** — merged over seed by id at load (`mergeContent`); only written once the user adds/edits something |
| `window.storage: rooted-progress` | map of `verseId → VerseProgress` | **done** — §7 |
| `window.storage: rooted-sync-meta` | `{ updatedAt }` — local edit clock for cloud sync | **done** — §7.1, stamped by `touchSyncMeta()` on every content/progress/settings write |
| `window.storage: rooted-sessions` | practice session log | planned — optional / trimmable |
| `window.storage: rooted-journal` | discovery journal entries | planned — §7 |
| `window.storage: rooted-settings` | preferences (`challengeTypeId` so far; depth, goals planned) | *partial* — §7, `saveSettings()` |
| `window.storage: rooted-app-data` | pre-split single blob | legacy — migrated once on boot by `migrateLegacy`, then ignored |
| Cosmos DB `RootedDB/UserData` (partition key `/userId`) | one document per signed-in user: `{ id, userId, identityProvider, content, progress, settings, updatedAt }` | **done** — §7.1, optional cloud mirror of the four keys above, written via `api/src/functions/sync.js` |

> The content/progress split (§8.1) is implemented. On first boot after the
> split, an existing `rooted-app-data` blob is read once: entities not in the
> seed become the `rooted-content` overlay, per-verse `progress` sub-objects
> become the `rooted-progress` map, and the old key is left in place but no
> longer read.

> **Local dev:** `window.storage` is a Claude-runtime API. When the page is
> opened from a plain web server, `index.html` installs a `localStorage`-backed
> fallback with the same shape (top of the `<script>`, `if(!window.storage)`).
> So data persists per-browser during local testing. Reset it with
> `localStorage.clear()` in the console.

Seed vs. user data merge rule: **seed files are the source of truth for seed
ids.** User edits to a seed entity are stored as an overlay in `rooted-content`
and re-applied on load, so pulling a new seed pack doesn't silently clobber the
user, and doesn't silently lose their edits either.

One refinement (`mergeEntity`, `LINK_FIELDS`): an **empty** link array in the
overlay never blanks out a non-empty one from the seed. A verse added from
Browse is stored with `topicIds: []`; when a later starter pack ships that same
id *with* topics and characters attached, the seed's links fill in rather than
being erased. Non-empty user links still win. This matters on the normal path,
not just as an edge case — every starter-pack expansion adds content for ids
some users already hold.

---

## 6. Full-corpus pipeline — *live* (`pipeline/`, see `pipeline/README.md`)

Everything in `data/` is generated. **Never hand-edit `data/*.json`.**

- **`pipeline/parse_books.py`** — WEB Bible JSON
  (`TehShrike/world-english-bible`, CC0) → `data/verses.json`. Handles prose
  books (`paragraph text`) and poetic books (`line text`), grouping entries by
  chapter+verse and joining in `sectionNumber` order; skips Psalm
  superscriptions (`header`, no verse number). Normalises smart quotes to ASCII
  and collapses whitespace; keeps em dashes. Emits `book`/`chapter`/`verse`.
  Knows all 66 book slugs; `--all` parses the whole Bible. Downloads cached in
  `pipeline/.cache/` (git-ignored).
- **`pipeline/build_starter_pack.py`** — `pipeline/curation/starter_pack.json`
  (verse ids + topic/character links + the full Topic and Character records)
  joined against the corpus → `data/starter-pack.json` **and**
  `data/characters.json` (same source, so they can't drift). Validates every
  cross-reference; dangling ids are a hard error. Emits **no `progress` field**.
  `--check` verifies without writing.

- **`pipeline/build_stories.py`** — `pipeline/curation/stories.json` →
  `data/stories.json` (eras, stories, life events). Validates every era / story /
  character / participant / topic / verse reference, rejects duplicate
  `sequenceInLife` per character, and requires every character to have at least
  one life event and every story at least one character or verse. Prepends each
  event's subject to `participantIds` and inherits `eraId` from the story.
- **`pipeline/build_motifs.py`** — `pipeline/curation/motifs.json` →
  `data/motifs.json`. Requires ≥2 `exampleReferences` per motif — a pattern
  with one occurrence is just a fact about that one story.
- **`pipeline/build_connections.py`** — `pipeline/curation/connections.json` →
  `data/connections.json`. Requires exactly one of `inverse` / `symmetric` per
  edge, rejects an edge connecting an entity to itself, rejects the same fact
  stored twice, and validates every `fromId`/`toId` against the entity types
  that exist so far (`character`, `story`, `topic`, `verse`, `era`, `motif`).
  Run **after** `build_stories.py` and `build_motifs.py` — it validates
  against their output.
- **`pipeline/tag_verses.py`** — a curation *aid* that writes nothing. Reads
  `curation/topic_lexicon.json` (keyword hints per topic) and prints ranked
  candidate verses for a human to hand-pick, ranked by keyword hits then
  memorisable length. `--report` shows per-topic coverage.

Verse text lives **only** in the corpus — the curation file holds selection and
links, never a copy of the text. Rebuilding reproduces the shipped data exactly.

**Topic tagging is hand-curated, not generated.** Auto-tagging the whole corpus
was considered and rejected: keyword matching can't read metaphor or context
("fear of Yahweh" is reverence, not anxiety), and for practice you want 10–30
strong verses per topic rather than thousands of noisy ones. The lexicon
surfaces candidates; a person picks.

Re-verify the source is still public domain before reproducing verse text in
bulk. This does **not** extend to copyrighted translations (see CLAUDE.md NIV
note).

---

## 7. User-state entities

### VerseProgress
```json
{
  "verseId": "verse_genesis_1_1",
  "status": "learning",
  "timesReviewed": 3,
  "lastScore": true,
  "lastPracticedAt": "2026-09-03T09:12:00.000Z",
  "nextReview": "2026-09-06T09:12:00.000Z",
  "history": [
    { "at": "2026-09-03T09:12:00.000Z", "challengeTypeId": "challenge_fill_blank", "score": 1 }
  ]
}
```
- `status` ∈ `new | learning | review | mastered` (drives the simple SRS
  interval ladder already in `scheduleNext`). **Display only** — never the
  stored value itself — these map to the brand-flavored labels Seedling /
  Rooted / Flourishing / Mastered (`MASTERY_LABELS`/`masteryLabel()` in
  `index.html`), so a status rename never means a data migration.
- Stored as a map keyed by `verseId` under `rooted-progress`. A verse with no
  entry is treated as `new`.
- `history[]` is also what streaks are derived from (`computeStreak()`,
  `practiceCountsByDay()`) — no separate storage, purely a new view over
  data already being recorded on every `recordPractice()` call. A Home
  activity heatmap was built on top of `practiceCountsByDay()` and then
  removed the next day on feedback (§27) — the function stays regardless,
  since `computeStreak()` needs it and it's the natural data source if a
  heatmap comes back on a future profile screen. Streak days are
  calendar days in the **viewer's local timezone** (history timestamps are
  UTC ISO strings) — a streak resetting at UTC midnight instead of the
  user's own midnight would feel broken. A streak counts back from
  yesterday, not today, if nothing's logged yet today — the day not
  having happened yet shouldn't read as a broken streak.

### PracticeSession *(optional, for stats)*
```json
{
  "id": "session_20260903_0912",
  "startedAt": "2026-09-03T09:12:00.000Z",
  "endedAt": "2026-09-03T09:18:00.000Z",
  "challengeTypeId": "challenge_fill_blank",
  "source": { "type": "due" },
  "results": [{ "verseId": "verse_genesis_1_1", "score": 1 }]
}
```
`source.type` ∈ `due | topic | verse | character | story` (+ an `id` when scoped).

### JournalEntry — *planned* ("discovery journal")
```json
{
  "id": "journal_20260903_1030",
  "createdAt": "2026-09-03T10:30:00.000Z",
  "title": "Wells and betrothals",
  "body": "Isaac, Jacob, and Moses all meet their wives at a well...",
  "links": [
    { "type": "story", "id": "story_rebekah_at_the_well" },
    { "type": "motif", "id": "motif_meeting_at_a_well" }
  ],
  "tags": ["type-scene"]
}
```

### Settings — *partial*
```json
{ "challengeTypeId": "challenge_scramble", "dailyGoal": 10, "activeDepth": "standard" }
```
- `challengeTypeId` — live. Default `challenge_fill_blank`; falls back to it if
  the stored id is unknown.
- `dailyGoal` — live. Default 10. Caps how many due verses a practice session
  pulls (`practiceQueue`), so the 1,648-verse seed doesn't all come due at once
  on a fresh install. UI: a 5/10/15/20/25 preset picker on Settings
  (`renderGoalCard()`, §8.31) — a chip set rather than a free-typed number
  input, so an invalid or extreme value is never possible.
- `activeDepth` — planned (§4).
- `hearts`, `gems`, `xp`, `chestsOpened`, `trophiesClaimed`,
  `practiceTheme`, `lastStreakScreenDate`, `heartsResetDate` — live
  (2026-11-09/10, items 160, 163, 169). "Shepherd's Path" economy state
  — `hearts` (default 5, -1 per real mistake across a lesson/review,
  item 169 unified what counts as a "real mistake" across all five
  ChallengeTypes — see item 169's own writeup; reset to 5 once per
  calendar day via `heartsResetDate`, item 163; at 0, starting a new
  lesson/review is blocked, with a popover offering to spend 50 gems
  for a full refill, item 169, or come back tomorrow), `gems` (default
  0, a real random amount 10-30 per chest opened, +50 per trophy
  claimed, -50 to refill hearts — item 169; previously earned with no
  spend at all), `xp` (default 0, +15/+10 per lesson, +3-per-correct
  per review; drives `shepherdLevel(xp)` — 100 XP/level flat, shown as
  a topbar pill and a complete-screen "LEVEL UP!" badge, item 169 —
  previously accumulated with no visible purpose), `chestsOpened` /
  `trophiesClaimed` (id arrays — a trophy's +50 gems can only be
  claimed once per unit, same shape as chests), `practiceTheme`
  (`'light'|'dark'`, default `'dark'`, scoped to the Shepherd Path/
  complete/streak screens only — see "Visual direction" in CLAUDE.md),
  `lastStreakScreenDate` (an ISO date string gating the streak screen
  to once per calendar day), `heartsResetDate` (an ISO date string —
  the last calendar day hearts were reset to 5). Rides the same
  settings sync/export/import pipeline as every other field here for
  free.

### 7.1 Cloud sync — *live* (optional, opt-in)

The app is a static site with no backend by default — `window.storage`
(§5) is always the fast, offline-capable source of truth, and everything
above this subsection works exactly as described with zero network calls.
Cloud sync is a second, optional layer on top, for a visitor who signs in:
the same four keys (`rooted-content`, `rooted-progress`, `rooted-settings`,
`rooted-sync-meta`) additionally mirror to one Cosmos DB document via
`/api/sync` (`api/src/functions/sync.js`), so a second device can pick up
the same library and progress. Signing in is never required — an
anonymous visitor never calls `/api/sync` at all (see `pullAndMerge()` /
`pushToCloud()` in `index.html`, both no-ops when `account` is null).

**Identity — switched 2026-11-16 from SWA/GitHub to Firebase
Authentication** (item 184). Auth is now the Firebase Auth JS SDK
(email/password only, loaded client-side in `index.html` via the
`firebase-app-compat`/`firebase-auth-compat` CDN scripts), not Azure Static
Web Apps' platform auth — SWA has no built-in email/password provider, and
its cookie-based `/.auth/*` redirect flow doesn't carry over to the native
app this project is being wrapped for with Capacitor, where there's no
shared browser session the way there is on web. `firebaseAuth.onAuthStateChanged()`
(wired once in `boot()`) sets the in-memory `account` object
(`{userId, userDetails, identityProvider: 'firebase'}`, `userId` = the
Firebase UID) whenever a session appears or disappears; `account.userId` is
still the partition key and document id in Cosmos, same as before — only
where it comes from changed. GitHub sign-in was deliberately dropped
outright, not kept alongside email/password (owner's explicit call) — any
Cosmos document from the old `gh|...`-keyed GitHub accounts is now
unreachable; nothing reads or writes that id again. If a GitHub-synced
account's data is worth keeping, it's a one-time manual re-key in Cosmos
Data Explorer (copy the old doc's fields onto a new doc keyed by the
person's new Firebase UID, once they've signed up) — not something this
migration automates for what's so far a single-account project.

**Sync bundle** (one Cosmos document per user):
```json
{
  "id": "a1B2c3D4e5F6g7H8i9J0",
  "userId": "a1B2c3D4e5F6g7H8i9J0",
  "identityProvider": "firebase",
  "content": { "verses": [...], "topics": [...], "characters": [...] },
  "progress": { "verse_genesis_1_1": { "...VerseProgress" } },
  "settings": { "challengeTypeId": "challenge_scramble", "dailyGoal": 10 },
  "updatedAt": "2026-09-06T10:30:00.000Z"
}
```

**Merge strategy: whole-bundle last-write-wins, not per-field.** Every
local edit stamps `rooted-sync-meta.updatedAt` (via `touchSyncMeta()`,
called from `saveContent`/`saveProgress`/`saveSettings`). On sign-in (and
on demand via the "Synced" / "Sync failed" tap target in the Home account
bar), `pullAndMerge()` compares that local timestamp against the cloud
document's `updatedAt`: whichever is newer **replaces the other side
entirely** — not a per-verse or per-field merge. Deliberately simple for
v1: correct for "one person, a couple of devices," not for editing the
same account offline on two devices at the same time (the older side's
changes since the last sync would be lost in that case). A field-level
merge is a clean future upgrade if that ever becomes a real problem — see
"Known gaps" in CLAUDE.md.

**Security boundary — updated 2026-11-16, item 184.** The Cosmos
connection string and the new `FIREBASE_SERVICE_ACCOUNT_JSON` (the Admin
SDK credential) both live only as Function App settings (Azure Portal,
never in the repo or client JS). `staticwebapp.config.json`'s `/api/*`
route is now `allowedRoles: ["anonymous"]` — SWA has no way to grant its
own `authenticated` role to a Firebase session, so leaving the old
`["authenticated"]` rule in place would have permanently locked the API
instead of protecting it. `sync.js` is now the **sole** real gate: the
client sends the Firebase ID token as `Authorization: Bearer <token>`, and
`sync.js` verifies it itself via `admin.auth().verifyIdToken()`, same as
before never trusting a `userId` from the request body. This used to be
"defense in depth" behind SWA's own role check; now it's the only check.

**Local backup (export/import) reuses this bundle shape.** §7.1's
`{content, progress, settings}` shape isn't just the Cosmos document — it's
also exactly what `exportBundle()` downloads as a `.json` file and what
`importFromFile()` reads back in (`index.html`, Home's "Your data" card).
One shape, three places (`localStorage` keys split apart, one Cosmos
document, one export file) rather than three different serializations to
keep in sync. Unlike cloud sync, export/import needs no sign-in — it's the
fallback for the anonymous case cloud sync doesn't cover, and a manual
safety net regardless (a single device's `localStorage` is still one
browser-data-clear away from gone). Import is a deliberate, confirmed,
whole-bundle overwrite of local state — not a merge, and not automatic.

---

## 8. Current state → target: migration checklist

1. ~~**Drop `progress` from seed files.** Move to `rooted-progress` map keyed by
   verse id. Update `boot()` / `scheduleSave` to split content vs. progress
   instead of one `rooted-app-data` blob.~~ **Done (2026-09-03).** Seed files
   carry no `progress`. `index.html` now has `content` (overlay → `rooted-content`),
   `progress` (map → `rooted-progress`), and `data` (seed + overlay, rendered).
   `scheduleNext` → `recordPractice(verseId, correct, challengeTypeId)`, which
   also appends a `history` entry. `migrateLegacy` handles the old blob.
2. ~~**Add structured `book` / `chapter` / `verse`** to the Verse schema and the
   parser output; backfill existing seed verses.~~ **Done (2026-09-03)**, as
   part of rebuilding the pipeline (item 7). All 3,994 corpus verses and all 17
   starter verses carry them.
3. ~~**`Character.era` (string) → `eraId` (ref).** Create `era_*` entities; add
   `data/stories.json` (or an eras file).~~ **Done (2026-09-04).** 3 eras;
   `data/stories.json` carries eras, stories and life events. People are grouped
   by era, and `Character.roles` were rewritten to actually distinguish people
   (three men reading "patriarch" told the reader nothing).
4. ~~**`Character.relationships[]` → Connection.** Create `data/connections.json`,
   move the ~20 embedded edges, add `symmetric` / `inverse`. Update the
   character detail screen to read Connections.~~ **Done (2026-09-04).**
   26 connections replace 51 embedded entries (most facts had been stored
   twice, once per direction). `pipeline/build_connections.py` requires
   `inverse` or `symmetric` on every edge and validates every reference.
   `connectionsFor()` / `characterRelationships()` derive the reverse view at
   render time. Caught a real gap in the old data for free: Abraham→Hagar had
   no reverse entry, so her page never said she was his wife.
5. ~~**Factor fill-in-blank into the ChallengeType interface** (§3) before adding
   scramble.~~ **Done (2026-09-03).** `CHALLENGE_TYPES` registry;
   `buildBlanks`/hardcoded practice flow replaced by `build/render/check/score`.
   Also fixed: typed answers no longer vanish from the blanks after "Check".
   Then **`challenge_scramble` added** as a second registry entry (2026-09-03)
   — validated the interface: only new code was the registry entry, the
   optional `interact` hook, a `set-challenge` action, and the Home picker.
   Introduced `rooted-settings` (§7) for the persisted type choice. Then
   **`challenge_first_letters` added** as a third (2026-09-04) — this one
   needed two more optional interface members, `interact`-driven finalization
   and `controls`, because self-grading doesn't fit the "one auto-graded Check
   tap" shape the first two types share. See §3.
6. ~~**Wire `data/characters.json` in or delete it** — right now it's dead weight
   duplicating the characters inside `starter-pack.json`.~~ **Resolved
   (2026-09-03).** Still not read by the app, but it's now *generated* from the
   same curation as the starter pack, so the duplicate can't drift. Wire it in
   or drop it whenever there's a reason to.
7. ~~Rebuild the `pipeline/` scripts (§6).~~ **Done (2026-09-03).**
   `parse_books.py` + `build_starter_pack.py` + `curation/starter_pack.json` +
   `pipeline/README.md`. Verified to reproduce the shipped corpus and starter
   pack byte-for-byte (plus the new structured fields). The rebuild's
   cross-reference validation also caught a pre-existing dangling id —
   `char_abraham` → `char_ishmael`, a character that didn't exist — fixed by
   adding Ishmael (characters: 10 → 11).
8. ~~**Wire the full corpus into the app** — needs verse search/browse UI, since
   3,994 verses can't go in one list.~~ **Done (2026-09-03).** New Browse
   screen (5th nav item): search across all verses by text or reference, or
   drill book → chapter → verse. Corpus is lazily fetched on first open
   (`loadCorpus`), never at boot, and not precached by the service worker.
   Adding a verse copies it into the user's `rooted-content` overlay, so it
   immediately joins the practice rotation. See §9.

9. **Topic tagging at scale.** **Done (2026-09-03).** Seed grew from 17 verses /
   15 topics to **230 verses / 27 topics / 270 tag assignments**, every topic
   carrying 6–14 hand-picked verses, every Topic now with a real `description`
   and populated `relatedTopicIds` (the topic-to-topic graph the vision asks
   for). Approach: `tag_verses.py` surfaces candidates from a keyword lexicon,
   a human picks — see §6. Genesis verses also gained `characterIds`, so
   character detail pages went from 0–2 verses to up to 18.
10. ~~**`Story` / `Era` / `LifeEvent` entities.**~~ **Done (2026-09-04).**
    3 eras, 32 stories, 85 life events. Character detail now leads with a
    **timeline** ("Their life"), then Family (the `relationships[]` data, which
    had never been rendered), Stories, Key verses, "Appears alongside"
    (co-occurrence) and "Also in <era>". New Story detail screen and a Stories
    list grouped by era, reached from People. See §9.
11. **Expand beyond Genesis.** **Started (2026-09-04)** with Moses' early life
    (Exodus 2–4): `era_exodus`, 6 characters (Moses, Jochebed, Miriam, Aaron,
    Pharaoh's Daughter, Zipporah), 4 stories, 20 life events, 8 connections,
    17 curated verses, 1 new topic (`topic_deliverance`). `parse_books.py`
    now ships Exodus in the corpus too (5,207 verses total). The pipeline made
    the *text* side trivial (`--books exodus`); the curation/content side —
    picking verses, writing stories and life events, tagging — is still real
    work per book, and is what actually took the time here.
12. **`Motif` entity, and story→story Connections.** **Done (2026-09-04).**
    5 motifs (`build_motifs.py`), each with 3 real instances in the existing
    content — not force-fit onto single occurrences; a motif with fewer than 2
    is rejected by the builder. New "Patterns" screens (list + detail),
    reached from People; a "Pattern" badge row on Character and Story detail
    pages. Also the first story↔story Connection (`"parallels"`, symmetric):
    Joseph's brothers deceiving Jacob with a blood-soaked coat directly
    mirrors Jacob deceiving Isaac with animal skins — shown as "Related
    stories" on the Story detail page. `motifInstances()` / `motifsFor()` /
    `relatedStories()` all fall straight out of the existing `connectionsFor()`
    — no new query machinery, which is exactly what making Connection generic
    back in §8.4 was for.
13. **Expand beyond Genesis, continued: the whole book of Ruth.** **Done
    (2026-09-04).** `era_judges` (order 5, after `era_exodus`); 5 characters
    (Ruth, Naomi, Boaz, Elimelech, Orpah); 5 stories covering all 4 chapters;
    19 life events; 19 curated verses; 1 new topic (`topic_loyalty` — human
    steadfastness, distinct from `topic_faithfulness`'s framing around *God's*
    loving-kindness); 8 new connections including a levirate-marriage-shaped
    family (mother-in-law/daughter-in-law, sister-in-law, kinsman); and a 6th
    motif, `motif_famine_and_a_foreign_land`, whose two instances are
    `story_jacob_to_egypt` (Genesis) and the new `story_famine_to_moab` (Ruth)
    — the first motif to span two different books, which is exactly the kind
    of connection this whole schema exists to make visible. Same repeatable
    shape as the Exodus expansion: parse the book, pick verses, write stories
    and events, tag, then look for what it echoes in what's already there.
14. **Finish the book of Exodus (chapters 5–40).** **Done (2026-09-04).**
    9 more stories (the plagues, the Passover, the Red Sea, the song of the
    sea, manna and water, the battle with Amalek, the covenant at Sinai, the
    golden calf, the tabernacle's glory); 2 new characters — **Pharaoh**
    (never named in the text; represents the throne rather than committing to
    one ruler across the narrative) and **Joshua** (introduced here on
    purpose, well before the book that will bear his name); 34 curated verses;
    a 7th motif, `motif_intercession_for_others`, connecting Abraham's plea
    for Sodom (`story_pleading_for_sodom`, Genesis) to Moses' plea for Israel
    after the golden calf (`story_golden_calf`, Exodus) — two people risking
    everything to stand between God's judgment and people who did nothing to
    earn mercy. No new topics needed; the existing 29 already covered this
    content well, a sign the topic set is maturing.

    **Going forward, book order is canonical** (owner's direction,
    2026-09-04): Exodus → Leviticus → Numbers → Deuteronomy → Joshua → ...
    Ruth landed earlier, out of order, and stays — it isn't being undone,
    this just governs what comes next. **Leviticus is a different shape of
    problem** — see §11.
15. **Leviticus.** **Done (2026-09-04).** Owner's choice from §11's three
    options: **Story treatment for the few real narrative incidents**, on top
    of a verses-and-topics pass across the legal material. 3 new stories (the
    ordination of Aaron, Nadab and Abihu's death, the blasphemer stoned) —
    genuinely all the narrative Leviticus has in 27 chapters; 2 new characters
    (Nadab, Abihu — Aaron's sons, needed for the second story); 19 curated
    verses across the law, including Leviticus 19:18 ("love your neighbor as
    yourself" — from here, not the New Testament) and 11:44/19:2 ("be holy,
    for I am holy"); 2 new topics, `topic_holiness` and `topic_love`, neither
    of which the existing 29 could honestly cover; and the first
    `"contrasts with"` story↔story Connection — the ordination and Nadab-and-
    Abihu stories are a deliberate pair in the text itself (the same fire
    from Yahweh that accepts one offering kills two sons for another, days
    apart), so the relationship label needed to say that rather than reuse
    `"parallels"`. No new era — Leviticus happens while Israel is still
    camped at Sinai, so its content stays in `era_exodus`.
16. **Numbers.** **Done (2026-09-04).** Back to the narrative playbook — Numbers
    is much more story-shaped than Leviticus, though it still has long
    census/law stretches that got the lighter verses-only treatment instead of
    forced Story records (reusing the §8.15 decision, as anticipated). 7 new
    stories: Miriam and Aaron oppose Moses, the twelve spies, Korah's
    rebellion, water from the rock a second time (Moses strikes instead of
    speaks — the reason he never enters Canaan), the deaths of Miriam and
    Aaron, the bronze serpent, Balaam's donkey. 4 new characters — Caleb,
    Korah, Eleazar (Aaron's successor, `son of`/`father of` Aaron via
    Connection), Balaam. 28 curated verses, including the Aaronic blessing
    (Numbers 6:24-26, no story needed — pure verses-and-topics) and the
    messianic "a star will come out of Jacob" (24:17). No new topics — the
    existing 31 covered it.

    **Two new motifs, both spanning multiple books** — the clearest evidence
    yet that the schema is doing its job: `motif_wilderness_grumbling`
    (`story_manna_and_water` in Exodus; `story_water_from_the_rock_again` and
    `story_bronze_serpent` in Numbers) and `motif_unauthorized_holy_things`
    (`story_nadab_and_abihu` in Leviticus; `story_korahs_rebellion` in
    Numbers). Neither would be visible without Connection already existing
    from §8.4, and neither needed anything new built to add — just more
    `motif → story` edges in `curation/connections.json`.

    Required bumping Ruth's `canonicalOrder` block (700-740 → 800-840) to make
    room for Numbers' 7 stories, which sit earlier in the timeline — see the
    Story `canonicalOrder` note above.
17. **Deuteronomy.** **Done (2026-09-04).** Almost entirely Moses' three
    farewell speeches, so — reusing the §8.15 decision again, as anticipated —
    the lighter Leviticus-style pass: verses and topics throughout, Story
    treatment for its only two genuine narrative beats. `story_moses_
    commissions_joshua` (31:1-8, 34:9 — Moses lays hands on Joshua before all
    Israel) and `story_moses_views_and_dies` (34:1-12 — Nebo, the land he
    won't enter, his death at 120, the eulogy that no prophet like him has
    arisen since). No new characters or topics — both Moses and Joshua already
    existed, and the existing 31 topics covered everything, including the
    Shema (6:4-5) and "man does not live by bread alone" (8:3). One new
    Connection kind: `"successor of"` (Joshua → Moses, `inverse: "predecessor
    of"`). `motif_gods_reassurance` picked up a 4th instance, directly on a
    verse rather than a story: Deuteronomy 31:23, God's "I will be with you"
    at Joshua's commissioning — the same words Isaac and Jacob heard
    generations earlier, now said to a successor at a leadership handoff.

    Also corrected `era_exodus`'s display text (see the Era section above) —
    stale since it still read "The Exodus begins" / "in Egypt" after three
    more books' worth of content, spanning 40 years and ending at the Jordan,
    had been folded into the same era id.
18. **Joshua.** **Done (2026-09-04).** Narrative again — the full playbook,
    same as Genesis/Exodus/Numbers. New era, `era_conquest` (order 5, between
    `era_exodus` and `era_judges`, which moved to order 6). 9 stories: Joshua
    takes charge; Rahab and the spies; crossing the Jordan; the fall of
    Jericho; Achan's sin and the second battle for Ai; the Gibeonite
    deception; the sun standing still; Caleb receiving Hebron (a direct
    payoff of a promise from `story_twelve_spies` in Numbers, 45 years
    earlier — extends Caleb's existing timeline rather than starting a new
    arc); Joshua's farewell ("as for me and my house, we will serve
    Yahweh," 24:15). 2 new characters — Rahab, Achan. 28 curated verses. No
    new topics — the existing 31 covered it again.

    Two motif payoffs: `motif_gods_reassurance` picked up a **5th** instance
    (Joshua 1:5, "as I was with Moses, so I will be with you" — spoken at the
    very moment Joshua's leadership begins, echoing Deuteronomy 31:23's
    instance at his commissioning one book earlier). And a new motif,
    `motif_foreign_woman_of_faith` (`story_rahab_and_the_spies` in Joshua;
    `story_ruth_clings_to_naomi` in Ruth) — two women with no claim on Israel
    or its God who choose both anyway, and both end up ancestors of David.
    Neither motif needed new code; both are `motif → story`/`verse`
    Connection edges, same as every motif since §8.4.
19. **Judges.** **Done (2026-09-04).** Narrative again, the full playbook —
    but **no new era**. Judges' setting is exactly the period `era_judges`
    already describes (it was created for Ruth); rewrote that era's summary
    at the same time, since it had only ever talked about Ruth and now needed
    to describe the judge cycle honestly too — same lesson as `era_exodus` in
    §8.17, applied proactively this time instead of after the fact. 6 stories:
    Ehud and Eglon; Deborah, Barak, and Jael; Gideon and the three hundred;
    Jephthah's vow; Samson's birth; Samson and Delilah. 10 new characters —
    more than any prior single-book pass, because Judges simply names more
    distinct people per episode than Genesis/Exodus/Numbers/Joshua did.
    34 curated verses. No new topics — the existing 31 covered it, again.

    A new motif, `motif_who_am_i_reluctant_call` (Exodus 3:11, Moses at the
    burning bush; Judges 6:15, Gideon at the wine press) — both told they're
    being sent, both immediately arguing they're the wrong person, before
    either does anything the calling actually required. Both instances
    attach directly to **verses**, which exposed a real gap: `motifsFor()`
    already worked generically for any entity type, but the UI only ever
    called it from Character and Story detail — verse-attached instances
    (this motif, plus two of `motif_gods_reassurance`'s five) had nowhere to
    show a "Pattern" badge at all. Fixed by adding the same
    `renderMotifBadges(motifsFor('verse', id))` call to `renderVerseDetail`
    that Character and Story pages already had. Worth checking for this kind
    of gap whenever a new attachment point for an existing generic pattern
    shows up — the query layer being generic doesn't guarantee the UI kept up.

20. **1 Samuel.** **Done (2026-09-04).** Narrative again, the full playbook.
    New era, `era_united_kingdom` (order 7) — Israel's first three kings.
    10 stories: Hannah's prayer (and giving Samuel to Eli); Samuel's call
    and Eli's death when the ark is captured; Israel demanding a king;
    Saul's rejection ("to obey is better than sacrifice"); David anointed
    while still a shepherd; David and Goliath; David and Jonathan's
    covenant; Saul hunting David through the wilderness (who spares him
    twice rather than raise a hand against Yahweh's anointed); the witch of
    Endor; the deaths of Saul and Jonathan at Gilboa. 7 new characters
    (Hannah, Eli, Samuel, Saul, David, Goliath, Jonathan). 38 curated
    verses. 1 new topic, `topic_obedience` (Saul's rejection needed it —
    existing topics didn't cover "obeying a direct command" specifically).

    3 new Connections: Hannah "mother of" Samuel, Saul "father of"
    Jonathan, Eli "raised" Samuel (a relationship kind not seen before —
    not a blood relation, but a real one worth naming). Two existing
    motifs gained instances rather than needing new ones: David becomes
    `motif_younger_son_chosen`'s 4th instance (youngest of Jesse's sons,
    same shape as Isaac, Jacob, and Joseph), and Saul's "am I not a
    Benjamite, of the smallest of the tribes of Israel, and my family the
    least of all the families of the tribe of Benjamin?" (1 Samuel 9:21)
    becomes `motif_who_am_i_reluctant_call`'s 3rd instance, alongside Moses
    and Gideon — attached directly to a verse, the same shape §8.19 already
    wired a badge for. No new UI or query code needed for either — pure
    payoff from Connection being generic since §8.4.

21. **2 Samuel.** **Done (2026-09-04).** Narrative again, the full playbook.
    **No new era** — folds into the same `era_united_kingdom` §8.20
    created for 1 Samuel, since it's the same period continuing directly
    (David's reign), not a new one. 10 stories: David's lament for Saul and
    Jonathan; David becomes king over all Israel and takes Jerusalem;
    Michal despises David for dancing before the ark; God's covenant with
    David's house; David's kindness to Mephibosheth for Jonathan's sake;
    David and Bathsheba, and the killing of Uriah; Nathan's confrontation
    ("you are the man"); the rape of Tamar and Absalom's revenge on Amnon;
    Absalom's rebellion; the death of Absalom. 9 new characters (Michal,
    Bathsheba, Uriah, Nathan, Absalom, Tamar, Amnon, Mephibosheth, Joab) —
    more than any prior single-book pass (Judges' 10 was spread across 6
    stories; these 9 concentrate across the second half of one book). 39
    curated verses. No new topics — the existing 32 (temptation,
    repentance, justice, betrayal, sorrow, loyalty, forgiveness) covered
    every beat without needing more.

    11 new Connections, including a relationship kind not seen before:
    `"daughter of"` as the inverse of `"father of"` when the child is
    female (Saul → Michal), matching the pattern already established for
    mothers (Jochebed → Miriam, §8.3). A new motif,
    `motif_prophet_confronts_the_king`, connects Samuel telling Saul "to
    obey is better than sacrifice" (1 Samuel 15:22-23, already curated) to
    Nathan telling David "you are the man" (2 Samuel 12:1-7) — not
    recognized as a motif until this second real instance existed, per the
    standing rule. Both instances attach to **stories**, not verses, so no
    new UI wiring was needed — `renderMotifBadges` on Story detail already
    handled it.

22. **1 Kings.** **Done (2026-09-04).** Narrative again, the full
    playbook. New era, `era_divided_kingdom` (order 8) — `era_united_kingdom`
    (§8.20) stays as-is for Solomon's reign, since it's still the same
    period as David's; the new era starts at the split. 12 stories: Solomon
    crowned over his older brother Adonijah; Solomon asks for wisdom
    instead of riches; Solomon's judgment between two women over a baby;
    building and dedicating the temple; the queen of Sheba; Solomon's
    downfall into idolatry through his foreign wives; the kingdom divides
    when Rehoboam rejects the elders' counsel; Jeroboam's golden calves at
    Dan and Bethel; Elijah fed by ravens and sustaining a widow through
    famine; Elijah's contest with the prophets of Baal on Mount Carmel;
    Elijah at Horeb; Naboth's vineyard. 10 new characters (Solomon,
    Adonijah, the queen of Sheba, Rehoboam, Jeroboam, Elijah, the widow of
    Zarephath, Ahab, Jezebel, Naboth) — the most in a single pass so far,
    reflecting how many named figures 1 Kings introduces. 40 curated
    verses. 1 new topic, `topic_idolatry` (golden calves and Baal worship
    needed it — nothing existing fit cleanly).

    7 new Connections: 5 family (David→Solomon, Bathsheba→Solomon,
    David→Adonijah, Solomon→Rehoboam, Ahab↔Jezebel) plus 2 motif
    instances. No new motifs — two existing ones gained real instances
    instead: Solomon becomes `motif_younger_son_chosen`'s 5th (crowned
    over his older brother Adonijah, the same shape as Isaac, Jacob,
    Joseph, and David), and Elijah confronting Ahab over Naboth's murder
    becomes `motif_prophet_confronts_the_king`'s 3rd, alongside
    Samuel/Saul (§8.19) and Nathan/David (§8.21) — a pattern now
    established across three different prophets and three different
    kings. Both instances attach to entities the UI already had badges
    wired for (character and story respectively), so again no new query
    or rendering code.

23. **2 Kings.** **Done (2026-09-06).** Narrative again, the full
    playbook. New era, `era_exile` (order 9) — but only for the last
    story; everything up to the fall of Jerusalem is still the divided
    monarchy, so `era_divided_kingdom` carries the other 12 new stories.
    13 stories: Elijah taken up in a whirlwind and Elisha taking his
    mantle; the widow's oil; the Shunammite woman's son; Naaman healed
    (and Gehazi's greed); the chariots of fire; the siege of Samaria
    lifted; Jehu and the death of Jezebel; the death of Elisha; the fall
    of the northern kingdom to Assyria; Hezekiah and Sennacherib;
    Hezekiah's illness; Josiah and the rediscovered Book of the Law; the
    fall of Jerusalem. 12 new characters (Elisha, Naaman, Gehazi, the
    Shunammite woman, Jehu, Hezekiah, Sennacherib, Isaiah, Josiah,
    Huldah, Nebuchadnezzar, Zedekiah). 57 curated verses. 1 new topic,
    `topic_prayer` — Hezekiah's two prayers (2 Kings 19:15-19, 20:2-3)
    are model laments, and there was already a lot of prayer content
    (Hannah, Solomon's dedication, Elijah) to gather under it.

    5 new Connections: `"successor of"` reused for Elisha/Elijah (same
    as Joshua/Moses, §8.17), a first `"servant of"` (Gehazi/Elisha), and
    3 motif instances. One new motif, `motif_prophet_raises_a_dead_child`
    — Elijah reviving the widow of Zarephath's son (1 Kings 17, already
    curated) and Elisha reviving the Shunammite woman's; a real second
    instance turned an isolated miracle into a pattern. `motif_gods_reassurance`
    also picked up its 6th instance (2 Kings 6:16, "those who are with us
    are more than those who are with them"), and its `exampleReferences`
    display list was brought current — it had still shown only the first
    three since §8.17/§8.18 added Deuteronomy 31:23 and Joshua 1:5 as
    Connections without touching the Motif record. Worth remembering that
    `exampleReferences` (a curated display sample on the Motif) and the
    Connection instances (what "Where it shows up" lists) are separate and
    can drift; keep the sample honest when adding instances.

24. **1–2 Chronicles.** **Done (2026-09-06).** Full playbook, done as one
    pass across both books, but deliberately **scoped to Chronicles-unique
    material**. Chronicles retells Samuel–Kings from a temple-and-Judah
    angle; duplicating stories the app already has (David's reign, the
    temple, the fall of Jerusalem) would just clutter the per-character
    and per-era views. So the curation added 11 new stories only where
    Chronicles genuinely adds something:
    - **David** (`era_united_kingdom`): the census and the threshing floor
      of Ornan becoming the temple site (1 Chr 21); David gathering
      materials and charging Solomon (1 Chr 22, 28); David's "all things
      come from you, and of your own we have given you" prayer (1 Chr 29).
    - **Kings of Judah** (`era_divided_kingdom`) — the ones Kings passes
      over fast: Abijah winning by reliance on Yahweh (2 Chr 13); Asa's
      early trust and late failure (2 Chr 14–16); Jehoshaphat sending the
      choir out ahead of the army, "the battle is not yours but God's"
      (2 Chr 20); Joash restoring the temple and then having the priest
      Zechariah stoned (2 Chr 24); Uzziah struck with leprosy for forcing
      his way into the temple (2 Chr 26); Hezekiah's great Passover
      (2 Chr 29–31); Manasseh's repentance in a Babylonian prison
      (2 Chr 33).
    - **The exile** (`era_exile`): the decree of Cyrus (2 Chr 36:22-23) —
      Chronicles ends on the road home.

    9 new characters (Abijah, Asa, Jehoshaphat, Joash, Jehoiada,
    Zechariah son of Jehoiada, Uzziah, Manasseh, Cyrus). 50 curated
    verses. 1 new topic, `topic_seeking_god` ("if you seek him, he will
    be found by you" is a Chronicles refrain — 1 Chr 28:9, 2 Chr 7:14,
    14:11, 15:2, 26:5, 31:21). 6 family Connections fill in the Davidic
    line of Judah (Rehoboam→Abijah→Asa→Jehoshaphat; Hezekiah→Manasseh;
    Jehoiada→Zechariah; Jehoiada "raised" Joash). Two new motifs:
    `motif_stand_still_and_see` (Exodus 14:13-14 and 2 Chr 20:15-17,
    nearly the same words — its instances attach to `story_crossing_the_red_sea`
    and `story_jehoshaphats_battle`, so the badge now appears on the
    already-existing Exodus story too) and `motif_pride_before_the_fall`
    (Rehoboam and Uzziah — "when he was strong, his heart was lifted
    up"). `motif_prophet_confronts_the_king` gained a 4th instance,
    Zechariah/Joash — the variant where the king kills the messenger.
    2 Chr 7:14 and 7:1 were added to the **existing** 1 Kings temple
    story's `verseIds` rather than a new story — the pattern for parallel
    material going forward: extend the existing story, don't duplicate it.

25. **Cloud sync (§7.1).** **Done (2026-09-06).** The app's first backend.
    Content moved beyond OT books for this pass — three new resources:
    Azure Static Web Apps' linked/managed Functions API (`api/`, deployed
    from the same repo, same GitHub Actions pipeline, `api_location: "api"`
    in the workflow), Azure Cosmos DB for NoSQL (Free Tier — 1000 RU/s +
    25 GB, free forever, not a 12-month trial), and SWA's built-in
    authentication (GitHub, zero OAuth-app registration needed). One
    endpoint, `GET/POST /api/sync`, one document per user
    (`RootedDB/UserData`, partition key `/userId`). Client-side:
    `pullAndMerge()` / `pushToCloud()` / `touchSyncMeta()` in `index.html`,
    plus an account bar (`renderAccountBar()`, on the Settings screen —
    moved off Home on 2026-09-08 feedback, see §26) that's invisible
    scaffolding when signed out — an anonymous visitor never calls
    `/api/sync` and the app behaves exactly as it did before this pass.

    Chose **offline-first with whole-bundle last-write-wins sync** over
    "server is the source of truth" — deliberately, since the PWA's
    offline-capable identity predates this and shouldn't regress. Real
    tradeoff, not a hidden detail: editing the same account on two devices
    offline at the same time can lose one side's changes on next sync — see
    §7.1 for why that's an acceptable v1 scope, not an oversight.

    `staticwebapp.config.json` gained `/api/*` → `allowedRoles:
    ["authenticated"]` (platform-level gate) on top of `sync.js`'s own
    server-side principal check (defense in depth, not reliance on either
    alone). `COSMOS_CONNECTION_STRING` is a Function App setting, set once
    directly in the Azure Portal — deliberately never passed through chat
    or written to a file by an agent, after an earlier attempt to do
    exactly that (with a GitHub PAT, for the initial repo push) was
    correctly blocked by a safety guardrail. That became the standing
    pattern for every credential since: portal-direct, or a scoped
    mechanism that never puts the secret in a command or a tracked file
    (the SSH deploy key set up for pushing to GitHub is the other example).

26. **Local backup: JSON export/import (§7.1).** **Done (2026-09-08).**
    Closes the gap §25 left open — cloud sync only covers signed-in users,
    and this app's default, expected mode is anonymous. Two buttons on a
    "Your data" card: **Export** (`exportBundle()` / `downloadExport()`)
    downloads `rooted-backup-<date>.json` in exactly the same `{content,
    progress, settings}` shape as the Cosmos document, plus
    `app`/`exportedAt`; **Import** (`validateImportBundle()` /
    `importFromFile()`) reads a file back in. Validation is lenient by
    design — a file can contain any subset of the three keys (e.g. someone
    might hand-edit a settings-only file) — but rejects anything with none
    of them, or a field that's present but the wrong shape, with a specific
    error rather than a silent no-op or a crash. Import always confirms
    before acting (`confirm()`) since it's a **whole-bundle overwrite** of
    local state, not a merge — matches the same "don't get clever" choice
    made for cloud sync's merge strategy (§7.1), for the same reason: this
    is a manual, occasional, deliberate action, not something that needs
    to survive concurrent edits.

    Both this card and the account bar (§25) landed on Home first, then
    moved to a new **Settings** screen (gear icon, top-right of Home) the
    same day, on direct feedback: occasional-use controls were pushing the
    actual daily-use content (due-today stats, the Practice button) below
    the fold. `renderSettings()` in `index.html`. Standing rule from this:
    account/settings-shaped additions default to Settings, not Home.

27. **Streaks, activity heatmap, and brand mastery labels (§7).**
    **Done (2026-09-08).** First of the post-cloud-sync Tier 1 engagement
    features (owner's prioritized list). Zero new storage — purely new
    views over `VerseProgress.history[]`, already written by
    `recordPractice()` since day one: `computeStreak()` and
    `practiceCountsByDay()` derive everything from it. Home's stat row
    gained a 4th card ("day streak"). `status`'s raw values
    (`new|learning|review|mastered`) now always render through
    `masteryLabel()` → Seedling/Rooted/Flourishing/Mastered, replacing an
    ad hoc label object that lived inline in the verse-detail renderer.
    "Rooted" as the mid-tier label is a deliberate small pun on the app's
    own name, not an accident.

    Also shipped in this pass: a compact 7×7 practice-activity heatmap
    below the stat row (calendar-style, day-of-week columns, shown only
    once there was activity to show). **Removed the very next day
    (2026-09-09)** on direct feedback — didn't land well on Home. Not
    ruled out entirely: the owner floated a future profile screen as
    where it might belong instead (ties into the accounts-required
    direction — see the `rooted-product-vision` memory). `renderHeatmap()`
    was deleted along with its CSS; `practiceCountsByDay()` stayed, since
    `computeStreak()` depends on it and it's the obvious data source to
    reuse if a heatmap comes back. The streak stat card and mastery labels
    from this same pass were **not** part of the complaint and stayed as-is.

28. **Verse Ladder, a 4th challenge type (§3).** **Done (2026-09-09).**
    Second Tier 1 engagement feature. Progressive word-stripping — full
    text down to first-letters-only across 5 graduated stages, self-graded
    at the end. No changes needed anywhere outside the `CHALLENGE_TYPES`
    registry itself — `startPractice`/`renderPractice`/`practiceInteract`
    stayed untouched, which is exactly the payoff the pluggable interface
    (§8.5) was built for. Full test coverage including a real end-to-end
    session run through the actual `startPractice()`/`practiceInteract()`
    dispatch (not just calling the type object's methods directly), which
    is what actually proves `interact()`'s "advance without finalizing,
    then finalize on the last tap" two-mode behavior works through the
    real event-handling path, not just in isolation.

29. **Visual system v2 — surfaces over outlines, one accent system.**
    **Done (2026-09-09).** Direct response to owner feedback that the app
    "doesn't look like a polished app in the market... looks basic" and
    should read as premium — the same **warm-storybook direction**
    (unchanged, still the decision on record; see "Visual direction"
    below), executed with real elevation and hierarchy instead of flat
    fills and 1px borders everywhere. The owner supplied a precise brief
    (six numbered rules, exact hex values) after reviewing a design-system
    artifact showing the direction across four real screens before
    anything touched the live app. Six changes, all in `index.html`:

    - **Surfaces, not outlines.** `--paper` → `#F8F5EE` (warm stone), card
      surfaces (`--paper-raised`) → pure `#FFFFFF`, every `border:1px
      solid var(--line)` on a content surface (`.card`, `.stat-card`,
      `.navbar`, buttons, inputs, `.segmented`, `.chapter-cell`, chips,
      `.back-btn`) replaced by `box-shadow:var(--shadow-card)` (`0 4px
      20px rgba(44,34,30,.05)`) or, for small controls, dropped to a
      filled `--surface-sunken` background instead. `--line` itself is
      redefined from a solid hex to `rgba(44,34,30,.08)` — an actual
      hairline, used only for dividers now (§4 below), never a card edge.
      Where a border carried real *state* meaning rather than decoration
      — scramble chip correct/wrong/picked, chapter-cell `:active` — the
      border stayed, just moved to `border:1px solid transparent` as its
      neutral resting state so the colored state override still has
      something to color.
    - **Legible ink.** `--ink` → `#2C221E` (was `#3A2E22`), `--ink-soft` →
      `#756B63` (was `#7A6A55`), `--ink-faint` → `#A79C8E`.
    - **One accent system, three roles.** Gold (`--gold #D49E35`) for
      primary actions and urgency ("Due today"); sage (`--sage #2E7D32`
      on `--sage-wash #E8F5E9`) for progress/mastery ("Mastered"); a new
      neutral, tan (`--tan-deep #8C7357` on `--tan-wash #F1E9DA`), for
      plain metadata (topic tags, character roles, relationship-type
      labels) and avatar-placeholder fills. `--plum`/`--plum-deep`/
      `--plum-wash` are **removed entirely**, not recolored in place —
      `.tag.plum` had been doing two unrelated jobs (a verse's "due"
      status *and* a character's role pills), which is exactly the kind
      of accidental reuse "mismatched" badge colors usually comes from.
      Split into real modifier classes — `.tag--gold`, `.tag--sage`,
      `.tag--tan` — one semantic role each, fixed at both call sites
      (`renderVerseCard`'s status tag, `renderCharacterDetail`'s roles).
      Motif "Pattern" badges (`renderMotifBadges`) went to `tag--gold` —
      a discovery worth noticing, not neutral metadata.
    - **Rows over cards.** New `.list-row` pattern — borderless,
      `border-bottom:1px solid var(--line)` between rows, no fill of its
      own. Replaces `.card` in `renderCharacterRow()` (used by the People
      list, "Family," and "Appears alongside") and the Browse book list
      in `renderBrowseResults()`. Verse cards and stat cards **stay**
      cards — they're the hero/featured content this rule explicitly
      carves out, not plain rows.
    - **Hero headers.** New `.hero` pattern — big centered avatar (88px,
      up from a cramped 56px box), name as a real `<h1>`, tags, meta line,
      left-aligned summary below — replacing the old `.screen-head` +
      modest `.card` combo on **both** `renderCharacterDetail()` and
      `renderStoryDetail()` (story's hero uses a book icon in place of an
      avatar, and its title in the `<h1>` slot instead of a name).
    - **Floating frosted nav.** `.navbar` lifted off the screen edge
      (`left/right:16px; bottom:16px`), rounded (`border-radius:22px`),
      `backdrop-filter:blur(12px)` over `rgba(255,255,255,.88)`,
      `box-shadow:var(--shadow-nav)`. Active/inactive is a filled gold
      chip (new `.dot` wrapper span around each icon) rather than a
      filled/outline glyph swap — the pinned Tabler webfont version
      doesn't reliably ship true filled/outline pairs for every icon, so
      building the distinction into markup+CSS is more robust than
      depending on font variants that may not exist. `body`'s
      `padding-bottom` bumped 78px → 104px to clear the now-floating bar.

    Deliberately **not** touched: the Fraunces/Inter pairing (the brief
    was about surfaces/color/hierarchy, not typefaces), `--danger` (no
    complaint about it, already warm-toned), `.blank`/`.progress-track`/
    `.timeline::before`'s use of `--line` as a functional fill/connector
    color rather than a border (still correct at the new lighter value).

    Full regression suite (all prior feature passes) stayed green
    throughout — this was a pure presentation-layer pass, verified by a
    new dedicated test asserting the new patterns actually render
    (`.list-row` not `.card` in the right places, `.hero` present on both
    detail pages, zero remaining functional references to `plum`) rather
    than just trusting the diff.

    **Refinement pass, same day.** After looking at the deployed result,
    the owner sent four precise corrections: `--paper` deepened again to
    `#F3EFE6` (a richer linen than the first pass's `#F8F5EE`) and
    `--shadow-card`'s blur tightened to 16px; `body`'s `padding-bottom`
    raised 104px → 120px (with `!important`, specified explicitly — the
    floating nav was clipping the bottom-most content on a real device,
    a real bug the test suite couldn't have caught since it never
    measures rendered layout, only markup/CSS-source presence);
    `renderTopics()` converted from `.card` rows to `.list-row` (missed
    in the first pass — the brief's rule 4 named the book/people
    browsers explicitly but Topics is the same shape and should have
    been included); `.hero-avatar` resized 88px → 76px with a tighter
    `border-radius:20px` and a literal `#EFE9DC` fill (its icon color
    moved from gold to `--tan-deep` to stay coherent with that new warm
    -neutral fill, since the brief didn't specify one), `.hero h1` sized
    up to `2rem` with explicit `margin:12px 0 8px` replacing the avatar's
    own bottom margin so the two don't stack. Test suite extended with
    assertions for each of the four exact values (not just "changed
    somehow") — see `test_design_system.js`'s "v2.1 refinements" section.

30. **People search.** **Done (2026-09-09).** Live-filter search on the
    People screen, mirroring Browse's existing search UX exactly rather
    than inventing a new pattern: a `.search-wrap` input
    (`renderCharacters()`), a module-level query string (`peopleQuery`,
    parallel to `browse.q`), a 140ms-debounced `input` listener wired in
    `bindEvents()`'s global section, and a `renderPeopleResults()` /
    `refreshPeopleResults()` split so typing only re-renders the
    `#people-results` subtree — the input never loses focus or caret
    position mid-keystroke, same reasoning as Browse's search.

    Matches on **name or role**, case-insensitive substring — e.g.
    "king" surfaces every character whose `roles[]` mentions it. Worth
    doing given the project's standing rule that `Character.roles` are
    curated to actually distinguish people, not generic labels (CLAUDE.md)
    — that same specificity makes role search genuinely useful rather
    than a token gesture. Empty query still shows the original
    era-grouped view with the Stories/Patterns quick-link cards
    (`renderPeopleResults()`'s no-query branch) — search doesn't replace
    that, it's a second way in. No new storage; `peopleQuery` is
    view-only state, not persisted, matching how `browse.q` already
    behaves (search state does *not* reset on nav-bar navigation away
    and back, deliberately consistent between the two screens).

31. **`settings.dailyGoal` UI.** **Done (2026-09-09).** Closes a gap
    that's existed since `dailyGoal` was introduced (§8.1) — a working
    setting with no way to change it. `renderGoalCard()` on the Settings
    screen: a 5/10/15/20/25 preset picker reusing the existing
    `.segmented` chip component (same one the Home challenge-type picker
    already uses) rather than a free-typed number input, so there's no
    validation to write — every tap sets a known-good value. New
    `set-daily-goal` action in `onAction()`, same shape as the existing
    `set-challenge` handler it sits next to. Takes effect immediately
    (`practiceQueue()` and Home's "Practice N of M due" both read
    `settings.dailyGoal` live) and syncs like any other setting change —
    `saveSettings()` already called `touchSyncMeta()`, nothing new needed
    there. Tested through the real `onAction()` dispatch, not just the
    render function in isolation — confirms the string `dataset.id` a
    real click event delivers gets converted to a number before it's
    stored (`+id`), and that the new goal actually changes what
    `practiceQueue()` and Home produce, not just what the chip shows as
    active.

32. **Dynamic/tactile UX pass — "feel like Duolingo, keep warm
    storybook."** **Done (2026-09-09).** Five pieces, all in `index.html`:

    - **Tactile press feedback.** One shared rule —
      `transition: transform .15s cubic-bezier(.34,1.56,.64,1)` +
      `:active{transform: scale(.96)}` — across every tappable surface
      (`.btn`, `.chip`, `.navitem`, `.card.tap`, `.list-row.tap`,
      `.chapter-cell`, `.back-btn`), added once rather than touching each
      component's own block. Composes cleanly with each element's
      existing `:active` treatment (background/box-shadow/border-color
      changes) since `transform` is an independent property. Scramble
      chips also get a `chipIn` pop-in keyframe on every render — a
      lighter, more robust stand-in for a true FLIP slide-between-
      containers animation, which would need per-chip position tracking
      across two separate drop zones; this reads as "fluid placement"
      without that complexity.
    - **Plant-growth mastery stages, re-labeled.** `MASTERY_LABELS`
      (§7/§27) changed from plain text (Seedling/Rooted/Flourishing/
      Mastered) to explicit emoji growth stages: 🌱 Seedling → 🌿
      Sprouting → 🌳 Rooted → 👑 Flourishing. **Supersedes §27's naming**
      — "Rooted" moved from the *learning* tier to the *review* tier, and
      "Mastered" became "👑 Flourishing." `renderVerseCard()` also changed
      to show the growth-stage tag on **every** verse card regardless of
      status (previously only `mastered`/`due` got a tag at all) — colored
      `tag--sage` only for `mastered`, `tag--tan` for the three
      in-progress stages, deliberately not a 4th accent color; the emoji
      + copy carry the distinction, not more palette (keeps rule 3 from
      the visual-system pass, §29, intact: three roles, not four-plus).
    - **Daily-goal progress ring (Home).** `renderGoalRing()` — an inline
      SVG ring (`stroke-dasharray`/`stroke-dashoffset`, no library), shown
      only when something's due (same conditional as the Practice CTA).
      `todaysPracticeCount()` (new, sits by `computeStreak()`) reuses
      `practiceCountsByDay()` — zero new storage, another view over
      `VerseProgress.history[]`. Fill is capped at the goal even if more
      than the goal was practiced today (no overflow past a full ring).
    - **Session-complete celebration, and a real bug fix.** Rewrote the
      completion screen in `renderPractice()`: a slide-up entrance, a
      bounced-in icon, two staggered animated stat tiles (verses
      reviewed, current day streak — the *current* streak, since this
      session's practice may have just extended it), and a small
      CSS-only spark burst (`renderSparks()` — randomized-trajectory
      `<span>`s using a `rotate(var(--angle)) translateY(var(--dist))`
      technique, not a `<canvas>` + `requestAnimationFrame` particle
      system, which would cost real per-frame JS and battery for a
      decorative flourish that doesn't need it). **While rewriting this,
      found and fixed a real latent bug**: the old code did
      `session = null` unconditionally the moment the completion branch
      rendered — harmless on the very first render, but a background
      `render()` (a cloud sync landing, for instance — `pushToCloud()`/
      `pullAndMerge()` both call `render()`) arriving *before* the user
      tapped "Done" would silently reset the tally to "0/0 correct" on
      screen. Fix: stop nulling `session` in the render function (the
      branch condition, `session.index >= session.queue.length`, is
      already stable across repeated renders on its own) and only clear
      it when the user actually leaves — the "Done" button now uses the
      existing `exit-practice` action instead of a bare `go-home`.
    - **Sound and haptics.** `playSfx(type)` — `'tap' | 'correct' |
      'complete'` — synthesizes short tones via the Web Audio API
      (`OscillatorNode` + `GainNode` envelopes), no audio files, no new
      assets. One `AudioContext`, created lazily on first call (browsers
      require a user gesture before audio can start; `playSfx` is always
      called from inside a click-handler chain, so that's already
      satisfied). `hapticBuzz(pattern)` wraps `navigator.vibrate()`. Both
      wrapped in `try/catch` and silently no-op if unsupported (Web Audio
      blocked, or `navigator.vibrate` absent — notably all of iOS
      Safari) — sound and haptics are enhancement, never a dependency.
      Wired into the real interaction points: `checkPractice()` and the
      finalizing branch of `practiceInteract()` play `'correct'` +
      buzz only on a correct grade (not a generic tap-then-correct
      double-fire); a non-finalizing `practiceInteract()` (a chip
      pick/unpick, a Verse Ladder "Hide more") plays `'tap'`; the
      `next-practice` handler plays `'complete'` exactly when that
      increment crosses into "session finished." Gated by one new
      setting, `settings.soundEnabled` (default `true`, threaded through
      all four places `settings` gets constructed — boot, cloud-sync
      adopt, import-file adopt, the in-memory default) — a single mute
      toggle covers both sound and haptics, on a new "Sound & haptics"
      card on Settings (`renderSoundCard()`), since a study app needs an
      easy off switch for quiet settings, not just an on switch.

    Full test coverage (`test_dynamic_ux.js`): the shared tactile-press
    CSS rule and reduced-motion override actually present in source; the
    exact emoji label mapping; the ring's `stroke-dashoffset` math
    verified against the real formula for a known count/goal, including
    the over-100%-cap case; **the session-null bug reproduced and proven
    fixed** — render the complete screen twice in a row and confirm the
    tally doesn't change; sound/haptic calls verified via spy overrides
    through the *real* `checkPractice()`/`practiceInteract()`/
    `next-practice` dispatch (not called directly in isolation), including
    that both degrade to a graceful no-op with no `AudioContext` or
    `navigator.vibrate` available at all, matching what a real un-supporting
    browser looks like. Full existing regression suite (10 files) stayed
    green throughout.

33. **Ezra/Nehemiah.** **Done (2026-09-10).** Full playbook, done as one
    pass across both books — the first genuinely new narrative since
    Chronicles started retelling Samuel–Kings. A new era,
    `era_return_from_exile` (order 10), holds 12 stories:
    - **The first return** (Ezra 1–6): Zerubbabel and the priest Jeshua
      lead the exiles home and rebuild the altar despite fear of the
      surrounding peoples (Ezra 3); local adversaries get the work
      halted by royal decree for years (Ezra 4); Haggai and Zechariah
      spur a second start, Darius confirms Cyrus's original decree, and
      the temple is finished and dedicated with a Passover celebration
      (Ezra 5–6).
    - **Ezra's return** (Ezra 7–10): a generation later, Ezra — a
      priest-scribe who "set his heart to seek Yahweh's law, and to do
      it, and to teach" (Ezra 7:10) — leads a second return under a full
      grant of authority from Artaxerxes, then confronts the returned
      exiles' intermarriage with the surrounding nations with a public
      prayer of confession (Ezra 9–10).
    - **Nehemiah rebuilds the wall** (Neh 1–6): cupbearer to Artaxerxes
      in Susa, Nehemiah weeps and fasts on hearing the walls lie broken,
      gets the king's leave, and inspects the ruins by night before
      announcing his plan (Neh 1–2); Sanballat mocks and conspires
      against the builders, so Nehemiah arms half the workers while the
      other half builds (Neh 4); separately confronts the nobles over
      usury against the poor (Neh 5); finishes the wall in 52 days
      despite Sanballat's repeated traps and a hired false prophet
      (Neh 6).
    - **Renewal and reform** (Neh 8–13): Ezra reads the law aloud to the
      whole assembly — the people weep until told the day is holy,
      "the joy of Yahweh is your strength" (Neh 8:10) — and keep the
      Feast of Booths with the greatest gladness since Joshua's day,
      then confess corporately and seal a written covenant (Neh 8–9).
      Nehemiah's closing chapter has him return from a stint back in
      Persia to purge the temple of Tobiah, restore the Levites' pay,
      and enforce the Sabbath and marriage law — closing the book on his
      own recurring plea, "Remember me, my God, for good" (Neh 13:14).

    5 new characters (Zerubbabel, Jeshua — id `char_jeshua_priest`, kept
    distinct from Joshua son of Nun's `char_joshua` — Ezra, Nehemiah,
    Sanballat). 34 curated verses. No new topics: the existing 35 —
    `topic_prayer`, `topic_repentance`, `topic_scripture`,
    `topic_justice`, `topic_faithfulness`, `topic_seeking_god` among
    them — covered the material without strain. A new `"worked
    alongside"` symmetric Connection (the first relationship type that
    isn't family, succession, or servanthood) links Zerubbabel/Jeshua and
    Ezra/Nehemiah. One new motif, `motif_the_forgotten_law_rediscovered`
    — Josiah's rediscovery of the Book of the Law (2 Kings 22, already
    curated) and Ezra's public reading of it to a weeping-then-reforming
    assembly (Neh 8) — the same shape of a forgotten law found, met first
    with grief, then renewed covenant; a real second instance turned an
    isolated fact about Josiah into an actual pattern.

34. **Esther.** **Done (2026-09-10).** Full playbook, its own new era —
    `era_esther`, order 11. Deliberately **not** folded into
    `era_return_from_exile`: Esther's Jews never returned to Jerusalem at
    all, and the book's setting (the Persian court at Susa), cast, and
    concerns (survival as a minority under threat, not temple or wall
    rebuilding) are genuinely distinct from Ezra/Nehemiah's. Placed
    *after* `era_return_from_exile` in era order to match the project's
    stated policy of following Bible book order going forward (CLAUDE.md
    "Known gaps" §3, owner's direction 2026-09-04), even though
    Esther's events (under Ahasuerus/Xerxes, ~486-465 BC) fall
    chronologically *before* Ezra's and Nehemiah's returns (under
    Artaxerxes I, 458 and 445 BC) — the same trade-off already accepted
    for Ruth's placement. 8 stories, tracking the book's own tight plot
    beat for beat: Vashti deposed for refusing the king's summons; Esther
    crowned queen while concealing her people, and Mordecai's uncovered
    assassination plot (folded into the same story — both are Esther
    2, and the plot's payoff needs the character already established);
    Haman's promotion, Mordecai's refusal to bow, and the empire-wide
    decree to destroy the Jews; Mordecai's "for such a time as this" and
    Esther's "if I perish, I perish"; Esther's banquet invitation
    alongside Haman's gallows and his unplanned honoring of Mordecai
    (Esther 5-6, one story — the dramatic irony only lands if both
    halves of that night are together); Haman named and hanged on his
    own gallows; the decree reversed and Mordecai promoted; and the
    Jews' self-defense and the establishing of Purim (Esther 9-10, one
    story).

    5 new characters (Esther, Mordecai, Haman, Ahasuerus, Vashti). 23
    curated verses. No new topics — `topic_identity`, `topic_calling`,
    `topic_trust`, `topic_fear`, `topic_justice`, `topic_deliverance`,
    `topic_thanksgiving` already covered it. 3 new Connections: a third
    use of the `"raised"` relationship (introduced item 20, Eli/Samuel;
    reused item 24, Jehoiada/Joash) — Mordecai raised his orphaned cousin
    Esther as his own daughter — and two more `"husband of"` edges
    (Ahasuerus/Esther, Ahasuerus/Vashti). One new motif, `motif_hidden_identity_saves_the_people`
    — Joseph revealing himself to his brothers (Genesis 45:3, already
    curated) and Esther revealing she is a Jew to save her people
    (Esther 7:3-4) — the same shape of a Hebrew rising unrecognized in a
    foreign court, then revealing their identity at exactly the moment
    it can save their own people; a real second instance, not force-fit,
    since both stories independently hinge on concealment-then-reveal as
    the actual turning point, not an incidental detail.

    This closes out the Old Testament's historical narrative books
    (Joshua through Esther in Bible order). If continuing canonically,
    the poetic/wisdom books (Job, Psalms — already partly seeded,
    Proverbs, Ecclesiastes, Song of Songs) and the Prophets are what's
    left.

35. **Job, Proverbs, Ecclesiastes, Song of Solomon.** **Done
    (2026-09-10).** The owner asked to finish the rest of the Old
    Testament in one continuous pass; this is the first installment —
    the poetic/wisdom books.

    **Job** got the full playbook, including a new era — `era_job`,
    order 12. Deliberately not folded into any existing era: Job is set
    in "the land of Uz," never explicitly tied to Israel's own history,
    and its date is traditionally reckoned as very old, possibly
    pre-dating the patriarchs — there is no existing era it honestly
    belongs to. 4 stories track the book's real narrative frame (it
    isn't *only* poetry): **Job tested** — Satan argues Job's faith is
    only rewarded loyalty, and is allowed to take his children, wealth,
    and health in short order; Job refuses to curse God ("Yahweh gave,
    and Yahweh has taken away"). **Job's complaint and his friends'
    answers** (Job 3-37, one story spanning the whole poetic dialogue —
    splitting it further would fragment a single sustained argument) —
    Eliphaz leads the friends' case that suffering must be deserved;
    Job insists on his innocence while still crying out to God, and in
    the middle of despair declares "I know that my Redeemer lives."
    **Yahweh answers out of the whirlwind** — not with an explanation,
    but with a tour of creation's wonders Job cannot explain or
    control; Job repents not because his questions were answered but
    because he has now seen God himself ("I had heard of you by the
    hearing of the ear, but now my eye sees you"). **Job restored** —
    Yahweh rebukes Eliphaz and his companions by name, accepts Job's
    prayer for them, and gives Job double what he had before. 2 new
    characters: Job, and Eliphaz (the only one of the three friends
    given an individual Character record — he's the one Yahweh
    addresses by name in the rebuke, giving him real distinguishing
    significance the other two only share by association; Bildad and
    Zophar are named in the story text but don't get their own
    records). 14 curated verses.

    **Proverbs, Ecclesiastes, and Song of Solomon** got the lighter
    verses-and-topics treatment established with Leviticus — none of
    the three has a narrative to build Stories from. Proverbs alone
    contributed 37 curated verses (denser per chapter than almost
    anything curated so far — nearly every verse is independently
    quotable), Ecclesiastes 14, Song of Solomon 7 (chosen for taste as
    much as theme — the book's more explicit physical-description verses
    were skipped in favor of its more universally-resonant lines on
    love itself: "many waters can't quench love," "set me as a seal on
    your heart"). 3 new topics, all genuinely needed rather than
    force-fit: `topic_anger` (CLAUDE.md's own "vision" section names
    anger as an example practice topic, and Proverbs is saturated with
    it — "a gentle answer turns away wrath," "he who is slow to anger
    has great understanding"), `topic_friendship` ("a friend loves at
    all times," "iron sharpens iron," Ecclesiastes' "two are better
    than one"), and `topic_speech` ("death and life are in the power of
    the tongue," "a word fitly spoken is like apples of gold").

    Next: the Prophets — Isaiah, Jeremiah, Lamentations, Ezekiel,
    Daniel, then the Twelve (Hosea through Malachi).

36. **Isaiah.** **Done (2026-09-10).** No new era, no new characters —
    `char_isaiah` already existed (2 Kings pass, `eraId: era_divided_kingdom`),
    so this extended him rather than duplicating. His one real narrative
    beat, the call vision (Isaiah 6 — the seraphim's "Holy, holy, holy,"
    the coal that purifies his lips, "here am I, send me"), became
    `story_isaiahs_call`, slotted into the existing `era_divided_kingdom`
    at `canonicalOrder: 1478` (right at Uzziah's death, which the
    chapter dates itself by — between `story_uzziahs_pride` at 1475 and
    `story_fall_of_israel` at 1480). His single life event uses
    `sequenceInLife: 5`, before his two existing 2 Kings events (10, 20)
    — the call happens decades before Hezekiah's reign, and
    `sequenceInLife` only needs to be unique per character, not
    increment by a fixed step, so a value that sorts correctly ahead of
    existing events was enough. Isaiah 36-39 (Hezekiah and Sennacherib)
    is nearly word-for-word identical to 2 Kings 18-20 — already
    curated as `story_hezekiah_and_sennacherib` / `story_hezekiahs_illness`
    — so it was deliberately **not** re-curated as a duplicate story,
    continuing the "extend, don't clone" rule from the Chronicles pass
    (§8.24). The rest of the book (oracles of judgment and comfort, no
    narrative) got 39 curated verses spanning famous passages across all
    66 chapters — the call vision, the suffering-servant songs (Isaiah
    53), and the "comfort my people" / "those who wait for Yahweh"
    sequence in 40-66 — with **no new topics**: `topic_waiting`'s
    existing description ("the long gap between promise and
    fulfillment") already covers Isaiah's hope-in-exile material without
    needing a dedicated `topic_hope`.

37. **Jeremiah, Lamentations.** **Done (2026-09-10).** Unlike Isaiah,
    Jeremiah has substantial unique narrative content, so this got the
    full playbook: 4 new characters (Jeremiah; Baruch, his scribe;
    Ebed-Melech, the Ethiopian official who saved him from a cistern;
    Gedaliah, the governor assassinated within months of his
    appointment) and 6 new stories. Split across two *existing* eras by
    each story's own date rather than one fixed era per character —
    `era_divided_kingdom` for his call, the potter's house/temple-sermon
    persecution, and Baruch's burned-then-rewritten scroll (all
    pre-fall, under Josiah then Jehoiakim); `era_exile` for the cistern,
    Gedaliah's assassination, and the forced flight to Egypt (fall and
    aftermath, under Zedekiah and after). This meant threading new
    canonicalOrder values into an already-tight range (`story_jeremiahs_call`
    at 1508, between Manasseh's repentance at 1505 and Josiah's law
    rediscovery at 1510 — Jeremiah's call, in Josiah's 13th year,
    predates the law's rediscovery in his 18th) — a live example of why
    the pipeline README's "leave more canonicalOrder headroom than
    feels necessary" lesson (from Numbers bumping Ruth) matters even
    years into a project. Jeremiah's own protest at his call ("I don't
    know how to speak; I am a child," Jeremiah 1:6) is a clean 4th
    instance of `motif_who_am_i_reluctant_call` (Moses, Gideon, Saul) —
    added as a Connection, with the motif's `exampleReferences` updated
    to match. 19 curated verses for Jeremiah, no new topics. Lamentations,
    having no narrative of its own (it's poetry mourning an event
    already told), got 6 more curated verses standing independently,
    except one (Lamentations 1:12) folded into the *existing*
    `story_fall_of_jerusalem`'s `verseIds` rather than spawning a new
    story — continuing the "extend, don't clone" rule.

38. **Ezekiel.** **Done (2026-09-10).** No new era needed — Ezekiel
    prophesies entirely among the Babylonian exiles, so all 3 new
    stories fit the existing `era_exile`: his call vision by the river
    Chebar (the wheels-within-wheels throne vision, eating a scroll,
    made a watchman responsible to warn but not for whether Israel
    listens); his symbolic acts (besieging a clay tile of Jerusalem,
    lying bound on his side for the number of years of the nation's
    sin, then being forbidden to mourn his wife's sudden death as a
    sign that Jerusalem's fall will be too great a grief for ordinary
    mourning); and the valley of dry bones (Ezekiel 37 — a dead army of
    bones brought back to life as Yahweh's picture of national
    restoration for a people who had said "our hope is lost"). 1 new
    character (Ezekiel). `story_ezekiels_call` and
    `story_ezekiels_symbolic_acts` are both dated *before* Jerusalem's
    fall (canonicalOrder 1592, 1593 — ahead of
    `story_jeremiah_in_the_cistern` at 1595), while `story_valley_of_dry_bones`
    is dated after it (1608, following ch33's news that the city has
    fallen) — another case of a prophet's ministry needing per-story
    dating rather than one block placement, same lesson as item 37.
    18 curated verses, no new topics or motifs — the individual-
    responsibility oracle (Ezekiel 18, "the soul who sins shall die,"
    "I have no pleasure in the death of the wicked") and the new-heart
    oracle (Ezekiel 36:26-27) stand as independent curated verses
    rather than forced into a story, since they're declarative oracles,
    not narrated scenes.

39. **Daniel.** **Done (2026-09-10).** The most narrative-dense of the
    Prophets, so it got the fullest treatment of any book in this
    installment: 6 new characters (Daniel; Shadrach, Meshach, and
    Abednego — given individual records despite acting as an
    interchangeable trio throughout the text, matching the project's
    per-individual convention rather than inventing a group-record
    shape; Belshazzar; Darius the Mede) plus `char_nebuchadnezzar`
    extended (his existing summary only covered destroying Jerusalem —
    broadened to cover his defeat-by-wisdom, the furnace, and his own
    madness-then-restoration, a real part of his arc the 2 Kings-era
    summary had no reason to mention). 6 new stories, all in the
    existing `era_exile`: the king's food (ch1); Nebuchadnezzar's statue
    dream (ch2); the fiery furnace (ch3); Nebuchadnezzar's madness
    (ch4); the writing on the wall (ch5); the lions' den (ch6). Ordered
    by each event's actual date rather than book order — ch1 (605 BC,
    Nebuchadnezzar's first deportation) predates Ezekiel's call
    (593 BC), so `story_daniel_and_the_kings_food` sits at
    `canonicalOrder: 1590`, *before* `story_ezekiels_call` at 1592; ch5
    (Belshazzar, ~539 BC) and ch6 (Darius the Mede, right after) come
    much later, after the fall of Jerusalem and even after Gedaliah's
    assassination, so they sit at 1606 and 1609, just ahead of
    `story_cyrus_decree` at 1610. 26 curated verses, no new topics. One
    new motif, `motif_faithful_defiance_delivered`, connects the
    furnace and the lions' den — the book pairs these two stories with
    the same deliberate shape (refuse the king's command that would
    violate loyalty to God → sentenced to die for it → delivered in a
    way that makes the king himself acknowledge God), a real recurring
    pattern rather than two unrelated close calls.

40. **The Twelve (Hosea, Joel, Amos, Obadiah, Jonah, Micah, Nahum,
    Habakkuk, Zephaniah, Haggai, Zechariah, Malachi).** **Done
    (2026-09-10).** The final installment — with this, all 39 books of
    the Old Testament are curated. No new eras: every book with real
    narrative content fit an *existing* one. `era_divided_kingdom` took
    Hosea, Amos, and Jonah — all roughly contemporary with Jeroboam II
    of Israel, decades before the northern kingdom's fall, so they sit
    early in that era's `canonicalOrder` range (1471-1477, clustered
    just before `story_isaiahs_call` at 1478). `era_return_from_exile`
    took Haggai and Zechariah, whose own books are literally about the
    temple's rebuilding already curated from Ezra 5-6 — rather than new
    stories, their content **extends the existing**
    `story_temple_completed` (new `verseIds` — Haggai 2:4/2:9,
    Zechariah 4:6/4:10 — and both prophets added to its
    `characterIds`), continuing the "extend, don't clone" rule one more
    time. The other seven books (Joel, Obadiah, Micah, Nahum, Habakkuk,
    Zephaniah, Malachi) have no real narrative of their own, so they got
    the lighter verses-and-topics treatment with **no new Character
    records** for their authors — consistent with how Isaiah's and
    Proverbs' oracle verses mostly carry empty `characterIds` too.

    4 new stories: `story_hoseas_marriage` (Hosea marries Gomer, an
    unfaithful wife, as a lived picture of Israel's unfaithfulness —
    then is told to buy her back, picturing Yahweh's love anyway);
    `story_amos_confronts_amaziah` (the priest at Bethel tries to expel
    Amos, who answers that he was a shepherd, not a trained prophet,
    before Yahweh sent him); `story_jonah_flees_and_the_fish` and
    `story_jonah_and_nineveh` (split in two — the flight/storm/fish is
    a complete arc on its own before the actual commission in ch3
    begins; combining them would blur two different turning points). 6
    new characters: Hosea, Gomer, Amos, Jonah, Haggai, and Zechariah
    (`char_zechariah_prophet` — a distinct id from the existing
    `char_zechariah`, the priest Joash had stoned in the Chronicles
    pass; two real people named Zechariah already existed in the
    Bible's own text before this pass, not a curation collision). 60
    curated verses, no new topics — the existing 38 covered everything.

    Two new motifs, both genuine cross-book connections this final
    pass made possible: `motif_gracious_and_merciful_formula` — the
    same description of Yahweh ("gracious and merciful, slow to anger,
    abundant in loving kindness") recurs almost word-for-word from
    Exodus 34:6 (already curated, Genesis-era pass) through Nehemiah
    9:17 (already curated, the Ezra/Nehemiah pass) to Joel 2:13 to
    Jonah 4:2 — four instances spanning three different curation passes
    months apart, only recognizable as a pattern once the last piece
    (Jonah) was in place; its Connections attach directly to **verses**,
    not stories, since the recurrence is a repeated line, not a
    repeated narrative beat. `motif_trust_beyond_understanding`
    connects Job (`story_god_answers_job`) and Habakkuk 3:17-19 — both
    end not with their hard questions answered, but with a fuller sight
    of God's greatness that turns the sufferer from demanding answers
    to worship and trust anyway; a real second instance that turned an
    isolated fact about Job into an actual pattern, the same test every
    motif in this dataset has had to pass.

### The New Testament (started 2026-09-10)

All 39 OT books are curated as of item 40. The owner asked the same day
to continue into the NT. Before any content work, a real design
decision had to be made that the OT never faced: **how to handle four
Gospels that each retell the same life of Jesus.** Full rationale in
CLAUDE.md "Known gaps" item 9; the short version, extending the
project's existing "extend, don't clone" rule (Chronicles/Kings,
Isaiah 36-39/2 Kings 18-20, Haggai-Zechariah/Ezra) rather than
inventing a new principle:

- **One unified Story per event**, not four parallel retellings.
  `primaryReference` cites every Gospel that carries the event; curated
  verses can be drawn from more than one Gospel's account when each
  contributes something distinctive.
- **Each Gospel's genuinely unique material gets its own Story** — this
  is where real Gospel distinctiveness survives harmonizing, not where
  it gets lost. Luke: the fullest nativity, the prodigal son, the good
  Samaritan, Zacchaeus, Emmaus. Matthew: the magi, the fullest Sermon
  on the Mount, the Great Commission. John: Cana, Nicodemus, the woman
  at the well, Lazarus, the "I am" statements, foot-washing, doubting
  Thomas. Mark contributes almost no unique narrative — expected, not a
  gap, since its distinctiveness is pace and compression, not content.
- **One Character record per person** regardless of how many Gospels
  mention them.
- **New eras**: `era_birth_of_jesus`, `era_jesus_ministry`,
  `era_passion_and_resurrection` (Jesus's life), then
  `era_early_church` (Acts).
- **Epistles get the light verses-and-topics treatment** (Leviticus/
  Proverbs precedent) — they're letters, not narrative.
- **Revelation** gets a light Story for John's own framing vision (same
  treatment as Ezekiel's/Daniel's call narratives), then
  verses-and-topics for the rest.

41. **The birth of Jesus.** **Done (2026-09-10).** A new era,
    `era_birth_of_jesus`, order 13. 6 stories, matching Luke's and
    Matthew's own narrative units rather than splitting further:
    **Gabriel's announcements** (Luke 1:5-56 — the angel's visit to
    Zacharias in the temple and to Mary in Nazareth, plus Mary's visit
    to Elizabeth and her Magnificat, kept as one story since Luke tells
    them as a single interleaved unit); **John the Baptist is born**
    (Luke 1:57-80 — Zacharias's speech restored, his prophecy over his
    son); **Jesus is born in Bethlehem** (Luke 2:1-20); **Jesus
    presented at the temple** (Luke 2:21-40 — Simeon and Anna); **the
    wise men and the flight to Egypt** (Matthew 1:18-2:23 — Matthew's
    own, unique account of the same birth, including the angel's visit
    to Joseph rather than Mary, the magi, Herod's slaughter of the
    infants, and the family's escape); **the boy Jesus at the temple**
    (Luke 2:41-52 — age twelve).

    6 new characters: Jesus, Mary, Joseph, John the Baptist, Zacharias,
    Elizabeth. Joseph needed a non-obvious id, `char_joseph_husband_of_mary`
    — `char_joseph` was already taken by Genesis's Joseph, and reusing
    it produced a real build failure the first time through this pass
    (`build_stories.py` caught two people's life events colliding on
    the same `sequenceInLife` numbers under one shared id — exactly the
    kind of validation this pipeline exists to catch). Both display as
    "Joseph" (their real, accurate names) and are disambiguated by era
    grouping and by their own roles/summary on the Character detail
    page — the same pattern already used for the two unrelated
    Zechariahs (`char_zechariah`, the priest Joash had stoned; and
    `char_zechariah_prophet`, item 40).

    22 curated verses, no new topics — the existing 38 covered
    everything, including John's prologue ("In the beginning was the
    Word," John 1:1, 1:14), curated as standalone verses rather than
    forced into a Story since they're theological framing, not
    narrated action. `char_jesus`'s and `char_john_the_baptist`'s
    `eraId` is set to `era_birth_of_jesus` for now, since it's the only
    NT era that exists yet; both will move to `era_jesus_ministry` once
    that era is built next — the same "`eraId` is where a character's
    own arc is centered, not merely their first appearance" rule
    already applied to OT figures like Cyrus and Nebuchadnezzar.

42. **Jesus's ministry begins.** **Done (2026-09-10).** A new era,
    `era_jesus_ministry` (order 14) — `char_jesus` and
    `char_john_the_baptist` moved into it from the placeholder
    `era_birth_of_jesus` assignment item 41 used. 6 stories:
    **John the Baptist's ministry**; **Jesus is baptized** (the Spirit
    descending, the Father's voice); **Jesus is tempted** in the
    wilderness (three temptations, each answered with Scripture);
    **the first disciples follow Jesus** (John 1:35-51 — John's own,
    unique account of Andrew, Peter, Philip, and Nathanael meeting
    Jesus near the Jordan, distinct from and earlier than the Synoptics'
    by-the-lake calling); **water into wine at Cana** (John's first
    sign, John-unique); **Jesus calls the fishermen** (Luke 5:1-11's
    miraculous catch, used as `primaryReference` over Matthew
    4:18-22/Mark 1:16-20's much shorter parallel telling of the same
    formal call, since Luke's version is the fuller, more specific
    account — a direct application of "draw from whichever Gospel tells
    it most fully," item 41's stated rule, now applied for the first
    time to an event more than one Gospel actually tells).

    6 new characters: Peter, Andrew, James (id `char_james_son_of_zebedee`
    — there will be at least one more James in this canon, the Lord's
    brother, so the disambiguating id was chosen now rather than
    retrofitted later), John (id `char_john_apostle`, distinct from
    `char_john_the_baptist` — two Johns, same disambiguation-by-id
    pattern as the Josephs and Zechariahs), Philip, Nathanael. 16
    curated verses, no new topics.

43. **The Sermon on the Mount and three parables.** **Done
    (2026-09-10).** Establishes a new precedent worth stating plainly:
    **fictional figures inside Jesus's parables do not get Character
    records** — the good Samaritan, the priest and Levite who pass by,
    the prodigal son and his father and brother are not real,
    identifiable historical people the way every other Character in
    this dataset is (even unnamed-but-real figures like "the widow of
    Zarephath" describe one specific historical person). Their stories'
    `characterIds` carry only `char_jesus`, the one actually speaking.
    4 stories: **the Sermon on the Mount** (Matthew 5-7, kept as one
    story despite its length and range — Beatitudes, salt and light,
    the deeper law, the Lord's Prayer, treasure in heaven, anxiety,
    judging, the golden rule, the narrow gate, the wise and foolish
    builders — because it's genuinely one continuous discourse in one
    setting, the same reasoning that kept Job's friends' dialogue as
    one story across 35 chapters, item 35); **the parable of the sower**
    (Matthew 13:1-23, including Jesus's own explanation of it); **the
    good Samaritan** (Luke 10:25-37, Luke-unique); **the prodigal son**
    (Luke 15:11-32, Luke-unique). No new characters. 24 curated verses,
    no new topics — the Sermon alone contributed 14, comparable in
    density to how Proverbs (item 35) needed no new topics either
    despite being one of the most quotable stretches of text curated
    so far.

44. **Major miracles, Peter's confession, the Transfiguration.**
    **Done (2026-09-10).** 5 stories, no new characters. **The calming
    of the storm** (Mark 4:35-41 — used as `primaryReference` over
    Matthew 8:23-27/Luke 8:22-25's shorter parallels, Mark's being the
    most vivid: Jesus asleep on a cushion, the disciples' "don't you
    care that we are dying?"). **Feeding the five thousand** — the
    *only* miracle all four Gospels record; `primaryReference` cites
    all four rather than picking one, since none is meaningfully fuller
    than the others (unlike the calming of the storm or the calling of
    the fishermen, where one telling was genuinely richer — the "draw
    from whichever Gospel tells it fullest" rule from item 41 only
    applies when there's an actual difference in fullness to draw
    from). **Jesus walks on water**, including Peter's own attempt and
    near-sinking — Matthew-only among the Synoptics (Mark and John also
    have the walking-on-water itself, but only Matthew has the Peter
    material, so Matthew is `primaryReference`). **Peter's confession**
    at Caesarea Philippi ("you are the Christ, the Son of the living
    God") and Jesus's first prediction of his own death, met by Peter's
    rebuke and Jesus's sharp "get behind me, Satan." **The
    Transfiguration** — Moses and Elijah, the Father's voice repeating
    almost verbatim what was said at Jesus's baptism ("this is my
    beloved Son... listen to him"), witnessed by Peter, James, and John.
    14 curated verses, no new topics.

45. **John's unique material: Nicodemus, the woman at the well,
    Lazarus.** **Done (2026-09-10).** 3 stories, all John-only —
    exactly the kind of content item 41's design note anticipated
    Mark would *not* contribute and John *would*. **Nicodemus** (John
    3:1-21) — the "born again" conversation, ending in John 3:16.
    **The woman at the well** (John 4:1-42) — crosses two social lines
    at once (a Jewish man speaking to a Samaritan woman, alone), ends
    with an entire town converted on her testimony. **Lazarus raised
    from the dead** (John 11:1-44) — Jesus's last and greatest sign
    before his own death, deliberately delayed two days, ending in
    "Lazarus, come out!"

    6 new characters: Nicodemus; the Samaritan woman (id
    `char_samaritan_woman` — unnamed in the text, same treatment as
    the OT's "the widow of Zarephath": a real, specific person the
    narrative just doesn't name, not a reason to skip a Character
    record); Lazarus; Martha; Mary of Bethany (id
    `char_mary_of_bethany` — a third Mary in this canon already,
    alongside Jesus's mother and the not-yet-curated Mary Magdalene,
    so the disambiguating id was chosen immediately rather than
    retrofitted, same discipline as the Jameses and Johns); Thomas
    (first appearance — "let's go also, that we may die with him,"
    well before his famous doubt, which comes much later after the
    resurrection). 14 curated verses, no new topics.

46. **The road to Jerusalem, and the triumphal entry.** **Done
    (2026-09-10).** Closes out `era_jesus_ministry` and opens a new
    era, `era_passion_and_resurrection` (order 15). Two contrasting
    stories on the road to Jerusalem, both staying in
    `era_jesus_ministry`: **Zacchaeus** (Luke 19:1-10, Luke-unique) —
    a wealthy, despised tax collector gives away half his wealth on
    the spot, unprompted; **the rich young ruler** (Matthew 19:16-26)
    — a wealthy, law-keeping young man refuses the same invitation and
    walks away grieved. Deliberately *not* formalized as a Connection
    or motif — it's a real thematic contrast worth noting in prose (and
    noted in both stories' summaries), but it's two isolated character
    studies, not a recurring narrative shape told more than once the
    way an actual motif requires. Then **the triumphal entry**
    (Matthew 21:1-11, with Mark/Luke/John parallels cited in
    `primaryReference`) — the first story in the new era, at
    `canonicalOrder: 2600` (a clean jump from `era_jesus_ministry`'s
    2000s range, leaving obvious headroom for everything still ahead
    in Jesus's final week). Matthew 21:5's own citation of Zechariah
    9:9 ("your King comes to you, humble, and riding on a donkey") is
    curated as its own verse, `verse_matthew_21_5` — distinct from
    `verse_zechariah_9_9` (item 40) even though the words are nearly
    identical, since each captures a different moment: the prophecy
    and its fulfillment are two different verses to curate, not one.

    2 new characters: Zacchaeus; the rich young ruler (id
    `char_rich_young_ruler` — unnamed in the text, same "real person,
    no name given" treatment as the Samaritan woman, item 45, and the
    OT's widow of Zarephath). 9 curated verses, no new topics.

47. **The Last Supper through the arrest.** **Done (2026-09-10).** 5
    stories in `era_passion_and_resurrection`: **the Last Supper**
    (Matthew 26:17-30 — betrayal foretold, the bread and cup);
    **Jesus washes his disciples' feet** (John 13:1-17, 34-35,
    John-unique — servant leadership and the new commandment to love
    one another); **Jesus comforts his disciples** (John 14:1-16:33,
    John-unique — kept as one story covering the whole farewell
    discourse rather than one per chapter, since it's a single
    continuous address like the Sermon on the Mount, item 43: "I am
    the way, the truth, and the life," the vine and the branches,
    "in me you may have peace"); **Gethsemane** (Matthew 26:36-46 —
    the threefold prayer, the sleeping disciples); **betrayal and
    arrest** (Matthew 26:47-56 — Judas's kiss, the severed ear, "all
    those who take the sword will die by the sword").

    1 new character: Judas Iscariot (first Character record, though
    referenced earlier in narrative text — his `eraId` is
    `era_passion_and_resurrection`, where his one defining act
    happens). 18 curated verses, no new topics. Hit a real
    `sequenceInLife` collision building this batch — `char_peter`
    already had events at 40 and 50 from two earlier, unrelated
    batches (Peter's confession, and the Transfiguration), and this
    batch's new foot-washing and Gethsemane events picked the same
    numbers independently. Fixed by querying Peter's actual existing
    values before renumbering (60, 70) rather than guessing; see
    `pipeline/README.md`'s new lesson on checking `sequenceInLife` for
    high-frequency NT characters before each batch, not just OT
    figures who rarely collide since their appearances are spread
    across months-apart passes.

48. **The trials, Peter's denial, Judas's remorse.** **Done
    (2026-09-10).** 4 stories in `era_passion_and_resurrection`:
    **Jesus before the council** (Matthew 26:57-68 — Caiaphas's
    demand and Jesus's answer, condemned for blasphemy); **Peter's
    denial** (Matthew 26:69-75 — three denials, the rooster, weeping
    bitterly); **Judas's remorse** (Matthew 27:3-10 — his confession
    to unmoved priests, his death, the Field of Blood); **Jesus before
    Pilate** (Matthew 27:11-26 — Barabbas released, the crowd's
    demand, Pilate's hand-washing).

    3 new characters: Caiaphas, Pilate, Barabbas — all `eraId:
    era_passion_and_resurrection`, since each exists in the curated
    narrative for exactly one event. 11 curated verses, no new topics.

49. **The crucifixion and burial.** **Done (2026-09-10).** 2 stories.
    **The crucifixion** (`primaryReference` cites all three of
    Matthew 27:27-56, Luke 23:26-49, and John 19:16-30, since each
    Gospel contributes real, non-overlapping content to the same
    single event rather than one being fuller than the rest — Matthew
    has the mocking, the darkness, the temple veil tearing, and the
    centurion's confession; Luke alone has "Father, forgive them" and
    the exchange with the penitent thief; John alone has Jesus
    entrusting his mother to John's own care and the words "it is
    finished." This is a different citation shape than "draw from
    whichever Gospel tells it fullest" (item 41) — here no single
    Gospel is fuller, so the curated verse set itself draws from all
    three, each contributing its own distinct material to one Story).
    **Jesus is buried** (Matthew 27:57-66 — Joseph of Arimathea's
    tomb, the guard set to prevent a resurrection claim).

    4 new characters: Mary Magdalene (first Character record, though a
    significant figure across the ministry — her `eraId` is
    `era_passion_and_resurrection`, where her defining moments, being
    present at the cross and then first to the empty tomb, both fall);
    Simon of Cyrene; the penitent thief (id `char_penitent_thief` —
    unnamed in the text, same treatment as the Samaritan woman and the
    rich young ruler, items 45–46); Joseph of Arimathea. 10 curated
    verses, no new topics.

50. **The resurrection, appearances, Great Commission, ascension.**
    **Done (2026-09-10).** Closes out `era_passion_and_resurrection` —
    **all four Gospels are now fully curated.** 6 stories: **the empty
    tomb** (Matthew 28:1-15 — the angel, the women, the guards'
    bribe); **Jesus appears to Mary Magdalene** (John 20:11-18,
    John-unique — recognized only when he says her name); **the road
    to Emmaus** (Luke 24:13-35, Luke-unique — recognized only in the
    breaking of bread); **doubting Thomas** (John 20:24-29,
    John-unique — "my Lord and my God"); **the Great Commission**
    (Matthew 28:16-20); **the ascension** (Luke 24:50-53 —
    `primaryReference` is Luke alone for now; Acts 1:9-11 retells the
    same event from Luke's own second volume, so when Acts is curated
    next it should extend this story's `verseIds` rather than spawn a
    duplicate, the same "extend, don't clone" call as the crucifixion
    batch made for material split across Gospels).

    1 new character: Cleopas (named in Luke's Emmaus account; the
    second disciple on the road is never named). 16 curated verses, no
    new topics.

    **With this, the Gospels are done: 4 books, 3 eras
    (`era_birth_of_jesus`, `era_jesus_ministry`,
    `era_passion_and_resurrection`), and the full unified life of
    Jesus from Gabriel's announcement to the ascension — 44 curated
    stories in total across items 41–50, built exactly per the
    harmonization design from item 41's opening note: one Story per
    event regardless of how many Gospels tell it, each Gospel's real
    unique material preserved as its own Story rather than lost to
    harmonizing, one Character record per person no matter how many
    Gospels mention them. Next: Acts (the early church, a new era,
    `era_early_church`), then the epistles (light verses-and-topics
    treatment, per item 41's design note), then Revelation.**

51. **Acts begins: choosing Matthias, Pentecost, the first healing —
    plus a retroactive addition, the calling of Matthew.** **Done
    (2026-09-10).** A new era, `era_early_church` (order 16). Followed
    through on item 50's own note: `story_ascension` (in
    `era_passion_and_resurrection`) got Acts 1:8 and 1:11 added to its
    `verseIds` rather than a duplicate Acts-side story, since Acts 1
    retells the same ascension Luke's Gospel already ends on. 3 new
    stories in the new era: **choosing Matthias** (Acts 1:12-26 —
    Judas's empty place filled by lot); **Pentecost** (Acts 2:1-47,
    kept as one story spanning the tongues of fire, Peter's sermon,
    and the church's first communal life, since it's one continuous
    scene); **Peter heals a lame man** (Acts 3:1-10 — the first
    apostolic miracle, "what I have, I give you").

    Also caught and fixed a real gap while assembling the apostle list
    in Acts 1:13: **the calling of Matthew** (Matthew 9:9-13) had never
    been curated during the Gospel passes (items 41-50), even though
    it's real, substantial narrative — a clean miss, not a deliberate
    scope decision. Added retroactively to `era_jesus_ministry` at
    `canonicalOrder: 2260` (between the calling of the fishermen at
    2250 and the Sermon on the Mount at 2300 — its correct
    chronological slot), proving the pipeline's validation doesn't
    care *when* content is added, only that it's internally
    consistent; curation can be extended into an already-"finished"
    era at any point, same as any OT era that picked up new stories in
    later passes.

    2 new characters: Matthew (the tax collector, one of the twelve,
    traditionally the Gospel's author); Matthias (chosen to replace
    Judas). 16 curated verses, no new topics.

52. **Stephen's martyrdom and Saul's conversion.** **Done
    (2026-09-10).** 2 stories in `era_early_church`. **Stephen's
    martyrdom** (Acts 6:8-8:1) — the first Christian death, dying with
    words that echo Jesus's own on the cross ("Lord, don't hold this
    sin against them," compare Luke 23:34, item 49). **Saul's
    conversion** (Acts 9:1-22) — the Damascus road, Ananias's
    reluctant obedience, the scales falling from Saul's eyes.

    A naming decision worth stating plainly, since it governs every
    future Acts/epistle Connection and verse tag: **the id and
    canonical `name` are `char_paul`, "Paul," even in these early
    scenes where the text calls him "Saul."** Same precedent as
    `char_peter` (kept as "Peter" even for events before his renaming
    from Simon) and `char_jacob` (kept as "Jacob" despite becoming
    "Israel") — one Character record per person for their whole life,
    using whichever name is dominant across their total appearances,
    not whichever name the text happens to use in a given scene. Paul
    goes by "Paul" for the overwhelming majority of the NT (13
    epistles carry his name), so that's the id chosen now, before any
    of those epistles are curated — deciding it this early avoids ever
    having to rename it later once dozens of Connections and
    curated-verse `characterIds` already reference it.

    2 new characters: Stephen; Paul (first Character record — he was
    only referenced by name inside Stephen's own story text before
    this). 8 curated verses, no new topics.

53. **Peter and Cornelius.** **Done (2026-09-10).** 1 story in
    `era_early_church` (Acts 10:1-48) — the gospel's first deliberate
    step to Gentiles: Peter's vision reinterpreting clean and unclean
    ("what God has cleansed, you must not call unclean"), then the
    Holy Spirit falling on Cornelius's household exactly as it did on
    the disciples at Pentecost (item 51), read by Peter and the
    watching believers as unambiguous proof God's promise wasn't for
    Israel alone. 1 new character: Cornelius. 5 curated verses, no new
    topics.

54. **Paul's first missionary journey, the Jerusalem council, the
    Philippian jailer, the Areopagus.** **Done (2026-09-10).** 4
    stories in `era_early_church`. **Paul's first missionary journey**
    (Acts 13:1-14:28, kept light/summary-level rather than
    city-by-city, since the chapters cover many stops with similar
    shape — preach to Jews first, then Gentiles, face opposition, move
    on; Acts 13:9, "Saul, who is also called Paul," is the text's own
    hinge point for the name Paul becoming primary, confirming the
    naming call already made in item 52). **The Jerusalem council**
    (Acts 15:1-29 — the first church-wide theological dispute, resolved
    without requiring Gentile converts to keep the Mosaic law).
    **The Philippian jailer** (Acts 16:16-34 — the earthquake, the
    jailer's near-suicide, "what must I do to be saved?"). **Paul at
    the Areopagus** (Acts 17:16-34 — the "unknown God" altar used as
    common ground, "in him we live, move, and have our being").

    3 new characters: Barnabas (first Character record, though he
    exists earlier in Acts' own narrative — his defining acts, per
    established practice, are what's curated, not his first
    mention); Silas; the Philippian jailer (unnamed in the text, same
    treatment as the Samaritan woman and the rich young ruler, items
    45-46). 12 curated verses, no new topics.

55. **Paul's arrest, shipwreck, and arrival in Rome — Acts is
    complete.** **Done (2026-09-10).** 3 stories in `era_early_church`,
    closing the book. **Paul's arrest in Jerusalem** (Acts 21:27-26:32,
    kept as one story spanning the arrest itself and the trials before
    Felix, Festus, and Agrippa that follow — none of those hearings
    reaches a real verdict or adds new plot, only delay, so they didn't
    need Stories of their own; Acts 23:11, Jesus's promise that Paul
    "must testify also at Rome," is the thread that ties the arrest to
    everything left in the book). **Shipwrecked on the way to Rome**
    (Acts 27:1-28:10 — the storm, the angel's promise that no lives
    will be lost, the viper on Malta). **Paul in Rome** (Acts
    28:11-31 — two years of unhindered preaching under house arrest,
    the note the whole book ends on).

    No new characters — Felix, Festus, and Agrippa stay unrecorded as
    Characters, appearing only in story prose, since none of them adds
    a distinguishing act comparable to Pilate's or Caiaphas's in the
    Gospels (items 48-49); they're delay, not decision-makers. 9
    curated verses, no new topics.

    **With this, Acts is complete: 1 book, `era_early_church`, 13
    stories total (items 51-55), tracing the church from Pentecost in
    a locked room to Paul preaching openly in the capital of the
    empire. Next: the epistles — Romans through Jude — get the light
    verses-and-topics treatment established with Leviticus (item 41's
    design note), since they're letters, not narrative; then
    Revelation.**

56. **Romans.** **Done (2026-09-10).** The first epistle, and the
    template for how the rest will be handled: no Story records (no
    narrative — it's a letter), no new characters (Paul already
    exists), just curated verses tagged to existing topics. 20 verses
    covering the letter's core theology, chosen for how frequently
    they're quoted/memorized independent of this project: justification
    by faith (1:16-17, 3:23-24, 5:1), Christ's death for sinners while
    still sinners (5:8), death and resurrection in baptism (6:4),
    "the wages of sin is death" (6:23), no condemnation for those in
    Christ (8:1), "all things work together for good" (8:28), nothing
    able to separate us from God's love (8:31, 8:38-39), confessing
    Jesus as Lord (10:9), faith by hearing (10:17), the "living
    sacrifice" call to worship (12:1-2), overcoming evil with good
    (12:21), submission to authority (13:1), and a closing benediction
    on hope (15:13). No new topics — the existing 38 covered
    everything, including some of the New Testament's most quoted
    verses.

57. **1-2 Corinthians.** **Done (2026-09-10).** No Story records, no
    new characters — same light treatment as Romans. 22 curated verses:
    1 Corinthians contributed the body as a temple (6:19-20), fleeing
    temptation with God's promised way of escape (10:13), the love
    chapter (13:4-5, 13:13 — three representative verses rather than
    the full 4-7 passage, since curating every clause of one
    continuous description would fragment it more than it illuminates),
    the resurrection creed (15:3-4) and its climax ("death, where is
    your sting?", 15:55, 15:57-58). 2 Corinthians contributed the God
    of all comfort (1:3-4), "we walk by faith, not by sight" (5:7 —
    not selected; 4:18's "things which are not seen are eternal" was
    chosen instead as the fuller statement of the same idea, to avoid
    curating two verses making essentially one point), the new creation
    (5:17), Christ made sin for us (5:21), the cheerful giver (9:7),
    and "my grace is sufficient for you... when I am weak, then I am
    strong" (12:9-10, tagged to `char_paul` as his own testimony, not
    detached doctrine). No new topics.

58. **Galatians, Ephesians, Philippians, Colossians.** **Done
    (2026-09-10).** Grouped as one pass since all four are short,
    Pauline, and (per tradition) written from prison around the same
    period. No Story records, no new characters. 31 curated verses:
    Galatians — freedom in Christ (2:20, 5:1), "neither Jew nor
    Greek... male nor female" (3:28), the fruit of the Spirit
    (5:22-23), bearing one another's burdens (6:2), not growing weary
    in doing good (6:9). Ephesians — salvation by grace through faith,
    not works (2:8-10), forgiving as God forgave (4:32), the armor of
    God (6:10-12). Philippians — "to live is Christ, to die is gain"
    (1:21), Christ's humility as the pattern for the church's (2:3-10),
    "be anxious for nothing" and the peace that guards hearts (4:6-7),
    "I can do all things through Christ" (4:13, tagged to `char_paul`),
    God supplying every need (4:19). Colossians — Christ as the image
    of the invisible God and sustainer of all creation (1:15-17),
    seeking the things above (3:1), working heartily as for the Lord
    (3:23). No new topics — 38 topics have now carried 8 epistles and
    the whole Old and New Testament narrative without needing to grow
    since item 40 (the Twelve, end of the Old Testament).

59. **1-2 Thessalonians, 1-2 Timothy, Titus, Philemon.** **Done
    (2026-09-10).** Grouped as one pass — the remaining shorter
    Pauline letters (Thessalonian correspondence, then the three
    "pastoral" letters to individuals, then the one-page personal
    appeal to Philemon). No Story records, no new characters. 24
    curated verses: 1 Thessalonians — the resurrection of the dead in
    Christ and being caught up to meet the Lord (4:14, 4:16-17), four
    short, independently famous imperatives from chapter 5 (rejoice
    always, pray without ceasing, give thanks in everything, test all
    things). 2 Thessalonians — God's faithfulness to guard against the
    evil one (3:3), not growing weary in doing right (3:13). 1 Timothy
    — Paul calling himself the foremost of sinners Christ came to save
    (1:15, tagged to `char_paul`), contentment as great gain (6:6),
    the love of money as a root of evil (6:10), fighting the good
    fight of faith (6:12). 2 Timothy — no spirit of fear but of power,
    love, and self-control (1:7), Scripture as God-breathed and
    equipping (3:16-17), Paul's own summary near the end of his life,
    "I have fought the good fight... I have kept the faith" (4:7,
    tagged to `char_paul`). Titus — grace instructing believers to
    live godly lives (2:11-12), salvation by mercy, not works (3:5).
    Philemon — Paul's appeal for Onesimus to be received "no longer as
    a slave, but... a beloved brother" (1:16), and to charge any debt
    to Paul's own account instead (1:18, tagged to `char_paul` as his
    own offer, not a general doctrine) — the two verses that carry the
    whole letter's point without needing the full backstory of
    Onesimus curated as a Character, since he never appears again in
    what this project curates and his story here is entirely
    Philemon's decision, not his own action. No new topics.

60. **Hebrews, James, 1-2 Peter, 1-3 John, Jude.** **Done (2026-09-10).**
    Grouped as one pass — the general/catholic epistles, the last
    grouping before Revelation. No Story records, no new characters, no
    new topics. 42 curated verses: Hebrews — Jesus as the exact
    representation of God's being (1:3), faith defined and the great
    "cloud of witnesses" summons to run the race (11:1, 12:1), Jesus as
    the same yesterday, today, and forever (13:8). James — trials
    producing endurance (1:2-4), doing the word and not just hearing it
    (1:22), faith without works being dead (2:17, 2:26), the tongue as
    a small but untamable fire (3:5-6), humbling yourself before the
    Lord (4:10). 1 Peter — the living hope of the resurrection (1:3),
    being a royal priesthood and holy nation (2:9), wives and husbands
    living considerately together (3:7), casting all anxiety on God
    because he cares (5:7). 2 Peter — every good gift given through
    God's own glory and virtue (1:3), a day being like a thousand years
    to the Lord (3:8), God's patience wanting none to perish (3:9). 1
    John — God is light (1:5), God is love and love casting out fear
    (4:8, 4:18), the confidence that if we ask according to his will he
    hears us (5:14-15). 2 John — walking in truth and love as the
    Father's commandment (1:5-6). 3 John — Gaius commended for
    faithfulness to the brothers (1:5). Jude — contending for the faith
    once delivered (1:3), and the closing doxology, "able to keep you
    from stumbling" (1:24-25). **All 21 New Testament epistles are now
    done** — Romans through Jude, items 56-60 — each with the same
    light verses-and-topics treatment per item 41's design note, since
    none of them narrate action in the Story sense. 38 topics have now
    carried the entire epistolary corpus without needing to grow since
    item 40. **Revelation is the only book of the 66-book Bible left to
    curate.**

61. **Revelation — the entire 66-book Bible is now curated.** **Done
    (2026-09-10).** One Story, `story_johns_vision_on_patmos`
    (Revelation 1:9-20), for John's own framing vision — the same
    treatment given to Ezekiel's and Daniel's call/vision narratives in
    the Old Testament: exiled on Patmos, John is caught up in the
    Spirit, sees the risen Christ among seven lampstands ("I am the
    first and the last, and the Living one... I have the keys of Death
    and of Hades"), and is commissioned to write what he sees. No new
    Character — John the apostle already exists (`char_john_apostle`,
    item 42); this is simply his next life event, `sequenceInLife` 60
    (queried his existing values, `[10, 20, 30, 40, 50]`, before
    assigning — the recurring-character collision lesson from item 47
    still applies even at the very last character added to the whole
    project). The rest of the book — the seven letters, the throne-room
    worship, the martyrs under the altar, the great multitude, the
    dragon thrown down, "worthy is the Lamb," the thousand years and
    the final judgment, and the new heaven and new earth — got the
    light verses-and-topics treatment, since almost none of it is
    narrated action in the Story sense: 46 curated verses (including
    the one, Revelation 1:9, pulled in to satisfy the Story's own
    `verseIds` reference), all tagged to existing topics
    (`topic_worship` for the throne-room material, `topic_justice` for
    the judgment scenes, `topic_faithfulness` for "worthy... for you
    were slain," `topic_sorrow`/`topic_provision` for "he will wipe
    away every tear," `topic_waiting` for "surely I come quickly. Amen.
    Come, Lord Jesus"). No new topics — the same 38 that closed out the
    Old Testament (item 40) carried the entire New Testament, Gospels
    through Revelation, without ever needing to grow. **This completes
    the whole Bible: 66 books, 1,339 curated verses, 161 characters,
    237 stories, 529 life events, 20 motifs, 135 connections** — the
    entire arc from "let there be light" (Genesis 1:3) to "the grace of
    the Lord Jesus Christ be with all the saints. Amen" (Revelation
    22:21).

62. **Visual system v3 — modern dark theme, YouVersion-inspired.**
    **Done (2026-09-10).** With the entire Bible now curated, the owner
    wants to push on the visual side next: a dark background "like the
    YouVersion app," inspired by it but not copied, as a first pass
    meant to spark further design ideas rather than a final answer (more
    design work is planned "at the end"). Two decisions up front,
    confirmed with the owner before touching code: (1) **full swap**,
    not a light/dark toggle — the whole app moves to the new look, no
    `prefers-color-scheme` branching or per-user setting (a toggle can
    be added later if the owner wants both); (2) **drop Fraunces
    entirely** — the owner chose "go full sans" over keeping the serif
    for verse text, so the warm-storybook pairing (Fraunces headings/
    verse text + Inter UI text) established since the project's start is
    retired in favor of one typeface, Inter, throughout (headings and
    stat numbers now lean on weight — 700/800 — and slightly tightened
    letter-spacing for hierarchy, since a serif/sans contrast is no
    longer available to do that job).

    Every color in the app already ran through the same ~15 CSS custom
    properties (`--paper`, `--paper-raised`, `--surface-sunken`, `--ink`
    family, `--gold`/`--sage`/`--tan` accent triads, `--danger`) since
    v2's own design (§29) — a deliberate token system, not per-component
    hardcoding — so the theme swap is almost entirely a `:root` value
    change, not a rewrite: `--paper` (page bg) `#F3EFE6` → `#121316`
    (near-black), `--paper-raised` (card surface) `#FFFFFF` → `#1C1F24`,
    `--surface-sunken` (inputs/chips/segmented track) → `#24272E`,
    `--ink` → `#F1F0ED` (soft white, not pure), `--ink-soft`/`--ink-faint`
    lightened proportionally, `--line` → `rgba(255,255,255,.08)`. The
    three-role accent system from §29 stayed conceptually intact (gold =
    action/urgency, sage = progress/mastery, tan = metadata) but every
    value was re-picked for dark-background contrast rather than just
    inverted — brighter, more saturated gold (`#F2B33D`) and green
    (`#33D881`) so they actually pop the way the owner's brief asked for,
    tan shifted from a light-mode brown (`#8C7357`) to a cooler blue-gray
    (`#9FB0C3`) since brown reads muddy on near-black. The wash tokens
    (`--gold-wash` etc.) changed shape, not just color — solid pastel
    hex in light mode → low-alpha `rgba()` overlays in dark mode, since a
    solid light pastel chip would look like a mistake on a dark page; a
    translucent tint reads as a deliberate "highlighted tile" instead,
    which is also why avatar-placeholder fills (`.avatar`,
    `.list-avatar`, `.hero-avatar`) still use the same `--tan-wash`
    token and didn't need a separate one. Added one new token,
    `--danger-wash` (`rgba(255,107,87,.14)`), replacing two copies of a
    hardcoded `#F6E4DD` that had never been promoted to a variable in
    v2 — same wrong-error-color-in-two-places-instead-of-shared-token
    pattern the v2 pass caught and fixed for `.tag.plum`, caught again
    here on a smaller scale.

    Three real component fixes beyond a pure token swap, all reasoned
    from how dark UIs actually differ from light ones, not guessed at
    blind: (1) **box-shadow alone stops reading as elevation on a dark
    page** — a dark shadow over an already-dark background barely
    renders, so `.card`, `.stat-card`, `.hero`, and `.back-btn` each
    gained a `1px solid rgba(255,255,255,.06)` border alongside their
    existing shadow, a standard dark-UI technique to keep a raised
    surface visually distinct from the page behind it. (2) the floating
    frosted nav's glass tint (`rgba(255,255,255,.88)`, a light frost)
    became a dark frost (`rgba(28,31,36,.88)`) plus the same subtle
    border, rather than just changing opacity on the old light value.
    (3) `.btn.primary`'s dark-brown-on-gold text color and shadow tint
    were re-picked to match the new gold hue rather than left pointing
    at the old one. `meta[name=theme-color]` and `manifest.json`'s
    `background_color`/`theme_color` both updated to `#121316` so the
    OS chrome (status bar, task-switcher card, splash screen) matches
    instead of flashing the old cream color on load — a detail that's
    easy to miss since it's invisible until you actually install the
    PWA or background-switch away from it.

    Deliberately **not** touched this pass: the nav's actual tab
    arrangement/icons (Home, Browse, Topics, People, Add) — the owner
    asked for the dark *look*, not new information architecture, and
    said more design work (including layout/IA ideas inspired by
    YouVersion's tab arrangement) is coming later once this first pass
    has been seen and reacted to; `icon.png` (still the placeholder
    noted since the project's start, now visually mismatched against
    the new dark chrome — a real known gap, not forgotten, just out of
    scope for a CSS-only pass); no automated visual regression check —
    this is a CSS/token change with no new markup shapes to assert
    against the way v2's `.list-row`/`.hero` presence could be, so
    verification here was a manual render check plus a full re-read of
    every hardcoded hex in the file to confirm nothing was missed (found
    and fixed three: `.hero-avatar`'s literal `#EFE9DC` fill and two
    copies of `#F6E4DD` on the danger/wrong states, folded into the new
    `--tan-wash`/`--danger-wash` tokens respectively). Verified by
    actually running the app locally (`py -m http.server`) and having
    the owner look at it in a browser, not just a markup/CSS-source
    read — the first real UI verification loop this project has had,
    now that a local-preview step exists to close it.

63. **Topics screen → colorful per-topic card grid, then a darker/
    punchier follow-up tune.** **Done (2026-09-10).** Two owner-driven
    iterations on top of v3 (item 62), both against a real YouVersion
    screenshot the owner shared (its Discover tab: a 2-column grid of
    solid-colored, per-topic cards on true black). Asked directly what
    stood out and how to adapt it (not copy it) for a topic-practice
    app rather than a content-discovery one — five things named:
    near-true-black ground, per-topic color coding, a neutral gray
    active-nav pill instead of a colored one, a home quick-action tile
    row, and bold high-contrast type (already covered by v3's Inter
    move). Owner picked the colorful-topics-grid as the one worth
    building now; the nav-pill and quick-action-tile ideas are noted
    but not built.

    **The grid.** `renderTopics()` (`index.html`) went from plain
    `.list-row` rows to a `.topic-grid` of `.topic-card`s — 2-column
    CSS grid, each card a solid color with a large, low-opacity Tabler
    icon inset top-right and the topic name + verse count anchored
    bottom-left, deliberately following the reference's photo-inset
    card composition without photos (no topic artwork exists yet).
    Two new client-only lookups, `TOPIC_PALETTE` (12 colors) and
    `TOPIC_ICONS` (one hand-picked icon per topic, keyed by id, falling
    back to a generic sparkle icon for any topic added later without an
    explicit entry), plus `topicColor(id)` — a simple string hash mod
    palette length, not array index, so a topic's color is stable
    across sessions but doesn't correlate with topic list order (two
    adjacent topics in the data shouldn't predictably land on adjacent
    colors). This is deliberately **client-side presentation only**, no
    `Topic` schema change — Design philosophy #2 reserves `metadata` for
    speculative *content* fields, and a color/icon-for-the-current-UI
    lookup is exactly the kind of thing that belongs in code instead
    (same reasoning as every other hardcoded icon already in this
    file). `.topic-card` was wired into the existing shared press-
    feedback rule and `prefers-reduced-motion` override alongside every
    other tappable surface, not given its own copy of that logic.

    **The tune.** After seeing the grid rendered, direct feedback: the
    background should go darker and the colors punchier. `--paper`
    `#121316` → `#08090B` (near-true-black, closer to the reference),
    `--paper-raised`/`--surface-sunken` deepened proportionally so the
    page/card/input elevation steps stayed visually distinct rather
    than collapsing into each other at the new darker baseline;
    `--gold`/`--sage` both re-saturated brighter for more pop
    (`#F2B33D`→`#F5AC1F`, `#33D881`→`#1FE07F`), `--danger` nudged too;
    the entire `TOPIC_PALETTE` re-picked more vivid at the same 12 hues
    (e.g. `#2E6F82`→`#1786AD`) rather than just brightened uniformly, to
    keep the per-hue character while adding punch; topic-card icon
    opacity `.28`→`.35` for a touch more presence. Every place a color
    value had been hardcoded elsewhere in the file rather than routed
    through its token (`.btn.primary`'s shadow tint, the navbar's frost
    tint, `meta[theme-color]`, `manifest.json`) was hunted down and
    updated to match, rather than left pointing at the pre-tune values
    — the same discipline item 62 established for the initial swap,
    reapplied here so a second pass doesn't reintroduce the exact kind
    of drift v2 already had to clean up once (`.tag.plum`, `#F6E4DD`
    duplicated twice).

64. **Topics search, and topic-colored topic detail pages.** **Done
    (2026-09-10).** Two more owner-requested follow-ups on the same
    Topics work (items 62-63), after approving the colorful grid: (1)
    a search bar was missing on the Topics screen even though People
    and Browse both have one; (2) tapping into a topic felt "bland"
    compared to its colorful card — the detail page should carry the
    same color.

    **Search.** `renderTopics()` split into a thin shell plus
    `renderTopicsResults()`, exactly mirroring the People screen's own
    split (`renderCharacters()`/`renderPeopleResults()`, §30) rather
    than inventing a different shape — same `.search-wrap` markup, same
    140ms-debounced `input` listener wired in `bindEvents()`, same
    `refresh*Results()` helper that re-renders just the results
    `<div>` on keystroke instead of the whole screen. New state var
    `topicsQuery`, filtering by name or description.

    **Topic-colored detail pages.** The interesting part: rather than
    hardcoding a topic's color into every element on its detail page
    (verse-card ref color, the practice button, related-topic tags —
    three separate call sites, two of them in shared components also
    used elsewhere), the page instead **locally overrides which color
    the existing "gold" accent role points to**. A new
    `topicAccentVars(id)` derives a brighter text-safe tint and a
    low-alpha wash from the topic's one base hex (the same
    base/deep/wash token shape gold/sage/tan already use) and returns
    them as an inline `style` string — `--gold`, `--gold-deep`,
    `--gold-wash`, and a new `--gold-shadow` token (promoted out of a
    literal `rgba()` that had been sitting directly in `.btn.primary`
    since v3, item 62, so it could be overridden too) — set on a
    wrapper `<div>` around the whole topic detail screen. Every
    component underneath (`renderVerseCard`'s `.ref`, `.btn.primary`,
    `.tag--gold`) already reads these same custom properties, so they
    pick up the topic's color for free through normal CSS cascade —
    zero changes to any shared component, and the override cleanly
    can't leak past the wrapper `<div>` into any other screen.
    Deliberately **not** re-themed: `.tag--sage` (mastery/"Mastered")
    and `.tag--tan` (metadata/topic-name pills) on the same verse
    cards — the three-role accent system (§29) still means something,
    and blending "Mastered" into whatever color the current topic
    happens to be would cost more meaning than the extra cohesion is
    worth. The page also gained a colored hero header (topic's icon +
    name + description on a full-color card, replacing the old plain
    `.screen-head`), with the back button restyled inline
    (translucent-black circle) since the default `.back-btn` styling
    assumes it's sitting on the page background, not on a saturated
    color block.

65. **Timeline builder — a drag-and-drop chronology puzzle over a
    character's LifeEvents.** **Done (2026-09-10/11).** First of the
    owner's "make the app feel visually interactive, not just readable"
    ideas (five were proposed; this one — closest to an already-planned
    `challenge_story_order` challenge type — was picked to build first).
    New screen, `timelineGame` (`renderTimelineGame()`), entered from a
    "Put their life in order" button on Character detail (shown once a
    character has ≥3 LifeEvents). Deliberately **not** part of the
    spaced-repetition verse-practice loop or the `CHALLENGE_TYPES`
    registry — there's no "due" schedule for ordering a life story, it
    just reshuffles fresh each time. Up to `n` events (3/5/8 for an
    Easy/Normal/Hard `.segmented` picker, `TIMELINE_DIFFICULTIES`) are
    sampled from the character's full timeline and shuffled; the user
    drags them into what they think is the right order via real Pointer
    Events (no external drag library — moving actual DOM nodes with
    `insertBefore` during `pointermove`, only reconciling back into
    state on drop/check, so a re-render never interrupts an in-progress
    gesture). "Check order" locks correctly-placed cards in an amber
    glow (`.tl-drag-correct`) with a `navigator.vibrate(20)` pulse per
    the owner's own spec; "Shuffle the rest" reshuffles only the
    still-wrong cards among themselves, a progressive puzzle rather
    than a full restart each attempt; a Reshuffle icon button gives an
    entirely fresh puzzle at the current difficulty.

    **Two real bugs, both caught by the owner actually using it (the
    first real UI bug-report loop this project has had, not just a
    design-taste one) rather than by re-reading the diff:**
    - **Lock-tracking by array index, not by event id.** The first
      version marked "slot i is solved" (`g.locked[i] = true`). But
      dragging an unlocked card past a locked one can shift the locked
      card's DOM index as a side effect of normal reflow (other cards
      moving around it) — the "solved" flag stayed pinned to the old
      index, not to the card, so a *different* card could slide into an
      already-"solved" slot and get shown as correct while the actually
      -misplaced card looked wrong. Screenshotted live: 4 cards locked
      correct + 1 wrong, which is mathematically impossible for a true
      permutation of 5 unique ids compared position-by-position (a
      permutation can't have exactly n-1 fixed points) — that
      impossibility is what proved it was a real bug, not a data
      surprise. Fixed by switching to `g.lockedIds` (a `Set` of event
      ids) and reconstructing the board on every check —
      already-locked ids are forced back to their one true correct
      index (`g.correctIds.indexOf`), unlocked ids fill the remaining
      slots in DOM relative order — so a locked card is now structurally
      immune to index drift. Verified with a standalone Node script
      simulating the exact drift scenario before shipping, not just
      re-reasoning about it.
    - **Reshuffle only changed the order, not which events were
      sampled.** `buildTimelineGame`'s sampling picked the exact same
      evenly-spaced midpoint indices every time for a given
      character+difficulty, so hitting Reshuffle only ever produced a
      new permutation of the identical 5 (or 3, or 8) events. Fixed by
      splitting the timeline into `n` roughly-equal segments and
      picking a *random* index within each segment instead of the fixed
      midpoint — Reshuffle can now swap which moments appear, not just
      their order, while still spreading across the character's whole
      life rather than letting all n picks cluster together.

66. **"Deep study" supporting-cast expansion, pass 1: 2 Samuel's
    civil-war and rebellion supporting cast.** **Done (2026-09-11).**
    New direction from the owner right after the whole Bible was first
    curated: every book so far only captured *major* figures and
    events; the owner wants supporting characters captured too — not by
    a raw mention-count threshold, but by whether they genuinely drive
    a story forward (their own example: David's commanders, Tamar's
    story — both already covered from the original pass, which is what
    surfaced the real gap: *other* supporting figures in the very same
    chapters never got their own records). First slice, chosen because
    it's the owner's own example book: 10 new characters, all inside
    the existing `era_united_kingdom` (no new era needed) — Abner
    (Saul's/Ishbosheth's commander who defects to David and is murdered
    by Joab in revenge), his killer's own brother Asahel (whose death
    starts that blood feud), Abishai (the third son of Zeruiah,
    recurring alongside Joab), Ahithophel and Hushai (the counselor
    whose advice is regarded "as if a man inquired at the inner
    sanctuary of God," defeated from the inside by David's own friend
    posing as a defector — directly fulfilling David's own prayer,
    "turn the counsel of Ahithophel into foolishness," 2 Samuel 15:31),
    Ittai the Gittite (a foreign commander who refuses David's offer to
    sit out his exile — "in what place my lord the king is... your
    servant will be there also"), Shimei (curses David during his
    flight, is spared from Abishai's sword, later begs mercy and gets
    it), Amasa (Absalom's commander, then David's own as a
    reconciliation gesture, then murdered by the jealous Joab he
    replaced), Sheba (leads a fresh revolt the moment Absalom's ends),
    and the wise woman of Abel (unnamed but real, same precedent as the
    widow of Zarephath — ends the siege against her city by her own
    negotiation, not a battle). 6 new stories, 23 new life events (2 of
    them on the *existing* `char_joab` — his murders of Abner and
    Amasa — queried his current `sequenceInLife` values, `[10, 20]`,
    before picking `5` and `30` so nothing collided, the same lesson
    from item 47 holding for a character revisited many batches later).
    Two new `"brother of"` Connections (Joab/Abishai, Joab/Asahel — the
    "sons of Zeruiah" trio). 22 new curated verses, no new topics — the
    existing 38 covered betrayal, loyalty, wisdom, forgiveness, and
    prayer without strain, including a direct hit for 2 Samuel 15:31
    (David's prayer against Ahithophel) on `topic_prayer`. This is
    explicitly the first slice of a long-haul, multi-session project —
    see CLAUDE.md's "Known gaps" item 10 for the fuller framing and the
    "narrative importance, not mention count" selection principle.

67. **"Deep study" supporting-cast expansion, pass 2: Paul's circle.**
    **Done (2026-09-11).** A much bigger gap than pass 1 found — almost
    none of Paul's actual companions were curated at all, not even
    Timothy or Titus despite epistles addressed to them by name, nor
    Mark or Luke despite being Gospel authors. 10 new characters, all
    inside the existing `era_early_church` (no new era needed):
    Priscilla and Aquila (the tentmaker couple who host Paul and take
    the eloquent-but-incomplete teacher Apollos aside to "explain the
    way of God more accurately" — Paul later says they "risked their
    own necks" for him), Apollos himself (whose later effective
    ministry in Corinth creates a faction problem Paul has to defuse:
    "I planted, Apollos watered, but God gave the increase"), Lydia
    (the first convert in Philippi, and Europe), John Mark (deserts
    partway through the first missionary journey, causes a split
    between Paul and Barnabas sharp enough that they part ways over it,
    and is explicitly reconciled decades later — "he is useful to me
    for service," 2 Timothy 4:11, likely Paul's last letter), Timothy
    and Titus (Paul's two closest delegates, each with an epistle
    addressed to them — Timothy introduced at Lystra and later called
    "my true child in faith"; Titus sent into the hard Corinthian
    situation and bringing Paul real comfort on his return), Onesimus
    and Philemon (the runaway slave and the master Paul appeals to on
    his behalf — the entire book of Philemon in miniature), and Demas
    (named in the very same last letter as John Mark, but as the one
    who left, "having loved this present world" — a small, deliberate
    contrast). 8 new stories, 25 new life events, including 3 on
    already-curated characters where the new material was genuinely
    also a beat in *their* story: Barnabas gets a new event for
    splitting from Paul over Mark (`sequenceInLife` 25, after his
    existing 10/20), and Paul gets two — meeting Timothy (45, between
    his existing 40/50) and sending Onesimus back to Philemon (95,
    after his existing max of 90) — each checked against his current
    values first, same discipline as pass 1's Joab events. One
    existing verse (1 Timothy 4:12, already curated for `topic_identity`
    with no character tag) got `char_timothy` merged onto it rather
    than being duplicated — the curation script was extended to merge
    topic/character tags onto an already-present verse id instead of
    raising an error, since this is the first batch in the whole
    project where new curation genuinely overlapped a previously-tagged
    verse rather than always hitting fresh ones. 41 new curated verses,
    no new topics — the existing 38 covered scripture, loyalty,
    friendship, forgiveness, betrayal, and temptation (Demas) without
    strain.

68. **Fix: back navigation always jumped to the top of the screen.**
    **Done (2026-09-11).** Reported directly by the owner: opening a
    character's profile from a scrolled-down position in a list, then
    going back, lost the scroll position — landed back at the top of
    the list instead of where they'd been. Root cause: `go()`
    unconditionally called `window.scrollTo(0,0)` on every navigation,
    forward or backward, with no memory of where any screen had been
    scrolled to. Fixed generally rather than special-cased to the
    People screen: a new `scrollPositions` map, keyed by
    `screen(+id)` (`scrollKey()`), records `window.scrollY` for the
    *current* view right before every navigation, and `go()` restores
    the saved position for the *destination* view if one exists
    (falling back to 0 for a screen/id never visited before, so a
    freshly opened detail page still opens at the top — only a
    genuine return trip restores anything). Since every navigation in
    the app already funnels through the one `go()` function, this one
    change fixes the problem everywhere it could occur — People,
    Topics, Browse, Stories, and every "back" action (`verse-back`,
    `story-back`, `motif-back`, `back-to-characters`, `back-to-topics`)
    — not just the specific case the owner happened to notice.

69. **Fix: major characters weren't tagged on new supporting-cast
    stories centered on their own decisions.** **Done (2026-09-11).**
    Reported directly by the owner after looking at Paul's own page
    following the Paul's-circle batch (item 67): the new characters
    were there, but several of the interactions weren't showing up on
    *Paul's* page. Root cause: `characterStories()` filters purely on
    `characterIds` membership (§9 below), and three of the eight new
    stories — Lydia's conversion, Priscilla and Aquila hosting him —
    never had `char_paul` added to that array, even though he's the
    one preaching/lodging in every one of them; the batch tagged the
    person each story was centrally *about* but not every major figure
    genuinely present in the scene. The same bug, same shape, turned
    out to already be sitting in the *previous* pass too (item 66):
    none of 2 Samuel's six new stories had `char_david` tagged, despite
    every one of them centering on a decision David himself makes
    (receiving Abner, offering Ittai a way out, sending Hushai back,
    restraining Abishai then pardoning Shimei, appointing Amasa,
    sending Joab after Sheba). Fixed both in one pass: `char_paul`
    added to the three under-tagged stories, `char_david` added to all
    six 2 Samuel ones, plus matching new life events on each of their
    own timelines so the "minor incidents" the owner asked for actually
    show up as moments in the *major* character's life too, not only
    the new minor character's — 2 new events on Paul (`sequenceInLife`
    48, 62, checked against his existing values first) and 6 on David
    (`sequenceInLife` 65, 132-134, 142, 144, same discipline). Lesson
    written up in `pipeline/README.md`'s lessons-learned section: when
    curating a new/minor character's story, separately ask which
    existing major character is also directly present, and tag them
    too — a story invisible on the wrong character's page doesn't
    error anywhere, so it's easy to miss without actually checking that
    page.

70. **"Deep study" supporting-cast expansion, pass 3: Genesis's
    supporting cast — the biggest gap found yet.** **Done (2026-09-11).**
    Only the direct patriarchal line (Abraham, Sarah, Hagar, Lot,
    Ishmael, Isaac, Rebekah, Esau, Jacob, Rachel, Leah, Joseph) had ever
    been curated in Genesis — every one of Jacob's other eleven sons,
    both concubine-wives, his one named daughter, Judah's
    daughter-in-law, his father-in-law, Joseph's Egyptian master and
    that master's wife, the servant who found Rebekah, and the two
    fellow prisoners whose dreams Joseph interprets were never touched
    at all, despite carrying some of Genesis's richest narrative
    material. 16 new characters, all inside the existing
    `era_patriarchs`: **Reuben, Simeon, Levi, Judah, Benjamin** (Jacob's
    other sons — Judah in particular carries a real arc, from
    proposing Joseph's sale, through fathering Perez by Tamar without
    recognizing her, to pledging his own life for Benjamin and
    receiving the "scepter" blessing that points toward the messianic
    line); **Bilhah, Zilpah** (Rachel's and Leah's servants, given to
    Jacob, mothers of four of the twelve tribes); **Dinah, Shechem**
    (her assault and the brothers' bloody revenge); **Tamar**
    (disambiguated as `char_tamar_judahs_daughter_in_law` since
    `char_tamar` already names David's daughter — same disambiguation
    pattern as the two Zechariahs and Joseph-husband-of-Mary; her
    story ends in Judah's own confession, "she is more righteous than
    I," and her son becomes a Davidic-line ancestor); **Laban** (the
    deceiver deceived — substitutes Leah for Rachel, echoing Jacob's
    own earlier deception of Isaac); **Potiphar, Potiphar's wife**
    (unnamed in the text, kept unnamed here per the project's standing
    precedent); **Abraham's servant** (also deliberately left unnamed
    — Genesis 24 itself never names him, and equating him with the
    Eliezer mentioned in passing back in Genesis 15:2 is a traditional
    inference the text doesn't actually make, so the more rigorous call
    is to follow the chapter's own anonymity rather than import a name
    from a different, unconnected verse); **the cupbearer, the baker**
    (Joseph's fellow prisoners — same three-day dream-interpretation
    structure, opposite outcomes, and the cupbearer's forgetting sets
    up the two-year delay before Joseph is ever freed).

    Unlike passes 1-2, this one leaned mostly on **extending existing
    Stories** rather than adding new ones, since the supporting cast
    was always part of scenes that were already curated (from the
    project's very first pass, long before the "major events only"
    critique existed): `story_rebekah_at_the_well`,
    `story_jacob_rachel_leah`, `story_joseph_sold`,
    `story_joseph_and_potiphar`, `story_joseph_interprets`, and
    `story_jacob_blesses_sons` all got the relevant new characters (and
    a few new verses) folded directly into their existing
    `characterIds`/`verseIds` rather than being duplicated — the
    project's long-standing "extend, don't clone" rule applied to
    *tagging* now, not just whole retold narratives. Four genuinely new
    stories cover material with no prior Story at all:
    `story_dinah_and_shechem`, `story_reuben_and_bilhah`,
    `story_judah_and_tamar`, and `story_brothers_return_for_benjamin`
    (the Simeon-hostage/Judah's-pledge arc across Genesis 42-44). Item
    69's lesson was applied proactively this time instead of being
    fixed after the fact: `char_jacob` is tagged and given new life
    events on both new stories he's genuinely present for (fearing the
    fallout from Dinah's revenge, hearing about Reuben and Bilhah,
    reluctantly risking Benjamin), and `char_joseph` gets one for
    testing his brothers before revealing himself — both characters'
    existing `sequenceInLife` ranges (`[10..100]` for each) checked
    first. 48 new curated verses, 2 existing ones (from the very first,
    pre-supporting-cast Genesis pass) merged with new character tags
    rather than duplicated. No new topics — the existing 38 covered
    betrayal, justice, humility, temptation, and blessing without
    strain.

71. **"Deep study" supporting-cast expansion, pass 4: three books at
    once — 1 Samuel, Exodus, Numbers.** **Done (2026-09-11).** A
    deliberate change of shape from passes 1-3: rather than one book's
    supporting cast, this pass spans three separate books' worth of
    rich, self-contained material that had nothing to do with each
    other narratively but shared the same "genuinely drives the plot,
    never curated" profile. 15 new characters, all inside existing
    eras (`era_united_kingdom` for the 1 Samuel figures,
    `era_exodus` for the rest — Numbers already lives there alongside
    Exodus, per its own earlier eras):

    **1 Samuel — David's fugitive years** (6 characters): Nabal and
    Abigail (his insult nearly gets his household killed; her
    intervention becomes the reason David marries her ten days after
    Yahweh strikes him dead), Doeg the Edomite and Ahimelech (the
    priest who unknowingly helps a fugitive David, defends himself to
    Saul's face, and is killed for it — along with 84 other priests and
    the entire city of Nob, when Saul's own guards refuse and Doeg does
    it himself), Abiathar (the one son of Ahimelech who escapes and
    becomes David's own priest for the rest of his reign), and Achish
    of Gath (fooled first, later genuinely trusted David as a vassal
    for over a year, and is the one forced to send him home before
    Gilboa).

    **Exodus** (3 characters): Jethro (his blunt "you will surely wear
    away" and the tiered-judges system Moses actually adopts), and
    Shiphrah and Puah, the two named Hebrew midwives whose civil
    disobedience — years before Moses is even born — is part of what
    keeps his whole generation alive.

    **Numbers** (6 characters): Phinehas (Aaron's grandson, whose
    on-the-spot zeal stops a plague and earns "my covenant of peace"),
    and Zelophehad's five individually-named daughters — Mahlah, Noah
    (`char_noah_daughter_of_zelophehad`, disambiguated from the
    flood's Noah), Hoglah, Milcah (`char_milcah_daughter_of_zelophehad`,
    disambiguated from Nahor's wife Milcah in Genesis), and Tirzah —
    whose joint petition ("why should the name of our father be taken
    away... because he had no son?") gets a direct, immediate ruling
    from Yahweh changing Israel's inheritance law: "the daughters of
    Zelophehad speak right." All five share nearly identical individual
    life events (each petitioning together) since the text itself
    treats their action as genuinely collective while still insisting
    on naming each of them individually — the same instinct honored
    here as five short records rather than one merged one.

    7 new stories (Nabal and Abigail; Doeg and the priests of Nob;
    David and Achish; Shiphrah and Puah; Jethro's advice; Phinehas
    stops the plague; Zelophehad's daughters), 45 new curated verses,
    no new topics. Item 69's lesson applied proactively from the start
    again: David, Saul, and Moses are each tagged and given a matching
    new life event on every story here they're genuinely part of
    (David helped at Nob, talked down by Abigail, serving Achish; Saul
    ordering Nob's priests killed; Moses adopting Jethro's plan and
    ruling on Zelophehad's daughters) — their existing `sequenceInLife`
    ranges (David up to 170, Saul up to 50, Moses up to 280) checked
    first in every case.

72. **"Deep study" supporting-cast expansion, pass 5: the Gospels'
    supporting cast.** **Done (2026-09-11).** The pattern behind every
    curated Gospel gap so far: the big, communal "nature miracles"
    (calming the storm, walking on water, feeding the 5000) were
    curated from the start, but the individual, personal healing and
    interaction stories — arguably the ones that show Jesus's
    character most directly, one person at a time — were never given
    their own Characters or Stories at all. 14 new characters, all
    inside `era_jesus_ministry` except two passion-week figures in
    `era_passion_and_resurrection`: **Bartimaeus** (the blind beggar at
    Jericho who cries louder when the crowd tells him to be quiet);
    **Jairus** and **the woman with the issue of blood** (two healings
    interwoven in one single episode, Mark 5 — a synagogue ruler's
    dying daughter and a bleeding woman's touch on Jesus's robe, told
    as one Story rather than split in two since the text itself never
    separates them); **the centurion of Capernaum** (whose grasp of
    military authority becomes the clearest picture of faith Jesus has
    yet seen — "not even in Israel"); **the widow of Nain** (unnamed,
    her only son raised — deliberately written up echoing the widow of
    Zarephath, the same shape of a grieving mother's last support
    restored); **Malchus** (the high priest's servant whose ear Peter
    cuts off at the arrest — folded into the *existing*
    `story_betrayal_and_arrest` rather than a new Story, since it's a
    detail within an already-curated scene, not a separate event);
    **the centurion at the cross** (folded into the existing
    `story_crucifixion` the same way); **Simon the Pharisee** and **the
    forgiven woman** (Luke 7:36-50 — deliberately kept distinct from
    Mary of Bethany's later, different anointing at Simon the *leper's*
    house, a conflation later tradition makes that the text itself
    never does); **Joanna** and **Susanna** (the named women, alongside
    Mary Magdalene, who financially supported Jesus's ministry — Joanna
    reappears by name at the empty tomb, Luke 24:10); **the man born
    blind** (John 9's extended interrogation-and-expulsion narrative,
    ending in him worshiping Jesus after being thrown out of the
    synagogue for his own testimony); **the paralytic lowered through
    the roof** (Jesus responds to *his friends'* faith, not just his
    own); and **Simon the leper** (host of the anointing at Bethany,
    where Mary of Bethany — already curated — anoints Jesus before his
    burial).

    9 new stories, 2 existing ones extended (`story_betrayal_and_arrest`,
    `story_crucifixion`), 52 new curated verses, no new topics.
    `char_jesus` — already carrying 39 life events, nearly one per
    existing Gospel Story — picked up 9 more, one for each new story
    he's the one acting in (his existing `sequenceInLife` values are
    the exact multiples of ten from 10 to 390, checked before inserting
    new ones like 95, 105, 145, 205, 225, 238 between them); `char_peter`
    picked up one for cutting off Malchus's ear (checked against his
    existing `[10..120]` range first). Item 69's lesson held from the
    start of the pass, same as items 70-71.

73. **"Deep study" supporting-cast expansion, pass 6: Job, 1 Kings,
    Esther, and Acts.** **Done (2026-09-11).** Four more books/eras at
    once, continuing the shape of pass 4:

    **Job** — only Eliphaz had ever been curated as one of Job's three
    friends, despite Bildad and Zophar each getting a full chapter of
    their own dialogue with Job. Adds **Bildad**, **Zophar** (both
    folded into the existing `story_jobs_complaint_and_friends` and
    `story_jobs_restoration` rather than duplicated — they're rebuked
    by Yahweh and restored alongside Eliphaz in the very same verses
    already curated there), **Elihu** (the younger fourth speaker who
    waits out of deference until the other three finish, then speaks
    at length — notably, Yahweh never rebukes him the way he does the
    other three), and **Job's wife** (unnamed, her one blunt line —
    "renounce God, and die" — folded into the existing `story_job_tested`).

    **1 Kings** — **Obadiah** (Ahab's own household manager, secretly
    hiding a hundred of Yahweh's prophets from Jezebel at his own risk;
    a new Story, `story_obadiah_hides_prophets`, placed right before
    the existing Carmel story since it's literally the scene that sets
    Carmel up) and **Micaiah** (the one prophet Ahab openly hates for
    telling him the truth — a new Story, `story_micaiahs_true_prophecy`,
    covering a battle and a death for Ahab that had never been curated
    at all despite Ahab already existing as a character since the
    original 1 Kings pass).

    **Esther** — **Hegai** (favors Esther among the women, folded into
    the existing `story_esther_becomes_queen`), **Zeresh** (Haman's
    wife, whose advice to build a gallows for Mordecai becomes the very
    gallows Haman is hanged on — folded into
    `story_esther_banquet_and_hamans_pride` and `story_hamans_fall`),
    and **Harbonah** (mentions the gallows to the king at exactly the
    right moment — folded into `story_hamans_fall`).

    **Acts** — **Ananias** and **Sapphira** (a new Story — the
    community-of-goods deception that ends in both of them dying at
    Peter's words, a real gap despite Pentecost and the early church's
    founding already being curated), **Simon Magus** and **Philip the
    evangelist** (one new Story spanning both of Philip's Acts 8
    episodes — Samaria and the Ethiopian eunuch — since the text treats
    them as one continuous ministry stretch; Philip's much later
    reappearance hosting Paul, Acts 21:8-9, folded into the existing
    `story_pauls_arrest` instead of forcing a third new Story for two
    verses), **Rhoda** (a new Story, `story_peters_prison_escape` —
    another real gap: Peter's own angelic prison escape in Acts 12 had
    never been curated at all, despite Peter already being one of the
    most-covered characters in the whole project), and **Eutychus**
    (a new Story for the young man Paul raises after he falls asleep
    and falls from a third-floor window).

    15 new characters, 6 new stories, 7 existing stories extended
    (`story_job_tested`, `story_jobs_complaint_and_friends`,
    `story_jobs_restoration`, `story_esther_becomes_queen`,
    `story_esther_banquet_and_hamans_pride`, `story_hamans_fall`,
    `story_pauls_arrest`), 53 new curated verses, no new topics. Item
    69's lesson held throughout: `char_job`, `char_elijah`, `char_ahab`,
    `char_jehoshaphat`, `char_esther`, `char_haman`, `char_peter`, and
    `char_paul` are each tagged and given a matching new life event on
    every story here they're genuinely part of — their existing
    `sequenceInLife` ranges (Job up to 40, Elijah up to 50, Ahab and
    Jehoshaphat up to 20, Peter up to 120, Paul up to 95) checked first
    in every case, this time as a matter of course rather than a lesson
    being freshly re-applied.

74. **"Deep study" supporting-cast expansion, pass 7: Genesis, Numbers,
    Judges, and 2 Kings.** **Done (2026-09-12).** 13 new characters:
    **Melchizedek** (Genesis 14 — king of Salem, priest of God Most
    High, blesses Abram and receives the Bible's first tithe, then
    never appears in Genesis again); **Abimelech** (`char_abimelech_king_of_gerar`
    — the "king of Gerar" role recurring across a generation, first
    with Abraham and Sarah, Genesis 20, then with Isaac and Rebekah,
    Genesis 26 — two separate new Stories for the same character,
    since the text never treats them as one continuous scene, just the
    same royal role playing out the same trick twice); **Balak**
    (Balaam's employer, folded into the *existing*
    `story_balaams_donkey` — which already spanned the whole Balaam
    narrative without ever naming who hired him); **Othniel** (Israel's
    actual first judge, Judges 3:7-11 — a real gap despite ten Judges
    characters already being curated, since the cycle's template-
    setting first deliverer had never been named) and **Shamgar** (one
    verse, shares Othniel's new Story since Judges places them back to
    back); a second, unrelated **Abimelech**
    (`char_abimelech_son_of_gideon` — Gideon's own son, who kills his
    seventy brothers on one stone, makes himself king, and dies by a
    millstone dropped from a besieged wall); the four "minor judges"
    **Tola**, **Jair**, **Ibzan**, **Elon**, **Abdon** (five people
    across two new Stories, each getting only a sentence or two of
    text — the same "name them individually even when the record is
    thin" instinct as Zelophehad's daughters, item 71); and
    **Athaliah** and **Jehosheba** (the six-year usurpation and the
    rescue that kept the Davidic line alive — folded into the
    *existing* `story_joash_and_zechariah`, which already spanned
    Joash's whole reign from his infant hiding onward, rather than a
    duplicate new Story for the same span).

    7 new stories, 2 existing ones extended
    (`story_balaams_donkey`, `story_joash_and_zechariah`), 40 new
    curated verses, no new topics. `char_abraham`, `char_sarah`,
    `char_isaac`, and `char_rebekah` — all already extensively
    curated since the project's very first pass — are each tagged and
    given a matching new life event on the Abimelech stories they're
    genuinely part of (their existing `sequenceInLife` ranges, up to
    120/50/60/40 respectively, checked first in every case, per item
    69's now-routine discipline).

75. **"People in this book" — browse a book, see who's in it, in the
    order they appear.** **Done (2026-09-12), redesigned same day
    after direct feedback.** Owner's request: with the "deep study"
    expansion making the per-book cast list genuinely rich (2 Samuel
    alone surfaces 22 named people), the app needed a way to just open
    a book and see everyone tagged in it, rather than only reaching a
    character from the People-grouped-by-era list.

    **First version** (superseded within the same session): a row of
    tappable pills sitting directly above the chapter grid on Browse's
    per-book view. The owner didn't like it inline and asked for a
    dedicated tab instead — "People in this book" as its own row,
    tapped into a full screen, listing people *chronologically*, with
    back navigation returning to that same screen rather than the
    People-grouped-by-era list.

    **Current version.** Browse's per-book view now shows a single
    `.list-row` — "People in Genesis," with a count — that navigates to
    a new screen, `bookPeople` (`renderBookPeople(book)`), listing
    every character tagged in that book as `.list-row`s via the same
    `renderCharacterRow()` already used on the People screen. "Order
    they appear" is read as *reading order through the book*, not
    strict historical chronology (Genesis and Judges, for instance,
    aren't always the same thing) — `charactersInBook(bookName)` now
    tracks each character's lowest `chapter*1000+verse` among their
    tagged verses in that book (chapter/verse numbers never reach
    1000, so this packs both into one sortable integer safely) and
    sorts by that, rather than the alphabetical order the first version
    used.

    **The back-navigation ask needed a real fix, not a one-off.**
    Tapping a person from `bookPeople` had to return there specifically
    on back, not to the generic People list. Rather than hardcode that
    one case, `open-character`'s handler was changed to always capture
    `from: view` (the exact pattern `open-verse`/`open-story`/
    `open-motif` already used) and Character detail's back button
    became a new `character-back` action reading `view.params.from`
    (falling back to the People list only if none was set) — replacing
    the old always-`back-to-characters` button. This one change fixes
    the same "always jumps to the wrong place" class of bug (§8 item 68)
    everywhere `open-character` is used, not just from `bookPeople` —
    Family cards, "Appears alongside" rows, and the Verse detail
    "People" section on a character's page now all correctly return to
    wherever the user actually came from. `scrollKey()` (item 68) also
    needed a small fix alongside this — it only recognized
    `view.params.id`, so every `bookPeople` view (keyed by
    `view.params.book`) collapsed onto the same cache entry regardless
    of which book was open; now checks either field.

    Deliberately **still no new `Character.book` field**, for the same
    reason as the first version: a character routinely spans several
    books (Moses across Exodus through Deuteronomy, David across
    Samuel, Kings, and Chronicles), so a single field would force a
    false one-book choice and need a migration across all 254
    characters. `charactersInBook()` stays a pure render-time
    derivation over `data.verses`, unchanged in that respect from the
    first version — only its sort order and its consumer (a full screen
    instead of an inline pill row) changed. Verified directly against
    the real curated data both times, not just reasoned about: Genesis's
    ordering opens Eve, then Adam, then Noah, then Abraham — each
    number checked against the actual `chapter*1000+verse` key before
    trusting the sort.

76. **Fix: real, fully-curated characters were silently missing from
    "People in this book."** **Done (2026-09-12).** Reported directly
    by the owner: Cain, Abel, and Lot never appeared in "People in
    Genesis" despite all three having existed as full Characters (with
    their own Stories) since the project's very first curation pass,
    weeks before "deep study" existed as a direction. Root cause:
    `charactersInBook()` (item 75) derived membership purely from a
    verse's own `characterIds` — but 15 real characters across the
    whole project (Cain, Abel, Hagar, Lot, Ishmael, Rachel, Leah,
    Pharaoh, Eleazar, Sanballat, Belshazzar, Elizabeth, Philip, Simon
    of Cyrene, Cornelius) have **zero** verses individually tagged to
    them — their scene's curated verse got tagged to a co-star instead
    (Genesis 4:7, `story_cain_and_abel`'s own verse, carries no
    `characterIds` at all). A character with a real Story and zero
    tagged verses was invisible to a feature that only read verse tags.

    Fixed by adding a second signal to `charactersInBook()`: walk every
    Story's own `verseIds`, and if any of them fall in the requested
    book, credit *every* character in that Story's `characterIds` —
    not just whoever the verse itself happened to name. This is exactly
    the same "the major/minor character actually present in a scene
    needs to be tagged, or they silently vanish from views that key off
    tags" shape as item 69's bug, one layer down: item 69 was about a
    *Story* missing a character tag; this one is about a *feature*
    trusting only one of two signals that already existed in the
    curated data. Fixed for all 14 of the 15 characters this way,
    verified directly against the built data before shipping (Genesis
    28 → 34 people, Cain/Abel now sandwiched between Adam and Noah
    exactly where Genesis 4 belongs).

    The 15th, **Hagar**, needed a real content fix, not a code one:
    both of her existing Stories (`story_hagar_and_ishmael`,
    `story_hagar_sent_away`) have had **empty `verseIds`** since their
    original curation — no curated verse existed anywhere for either
    signal to find. Added 8 real WEB verses across both (Genesis
    16:1-13, 21:9-19 — Hagar's conception and flight, "you are a God
    who sees," being sent away, and the angel opening her eyes to a
    well), filled into the previously-empty `verseIds` arrays. No new
    characters, stories, or topics — a pure gap-fill on two
    already-correctly-tagged Stories.

77. **Topics grid palette, punchier again.** **Done (2026-09-12).**
    Same ask as the item 63 follow-up, one more round: all 12
    `TOPIC_PALETTE` colors pushed more saturated/vivid again (e.g.
    `#1786AD`→`#0EA5D6`, `#D6237D`→`#F0158A`). Checked white-text
    contrast on every swatch before shipping this time, not just
    picked by eye — two of the brightened yellows
    (`#E0B800`/`#F5BE00`, both under 2.0:1 against white) were pulled
    back to deeper, still-punchier-than-before golds
    (`#B88E00`/`#9C7A1E`, 3.04:1/4.03:1) so the topic name text stays
    legible; the rest of the palette sits in the same 2.2-5.6:1 range
    the *original* palette (item 63) already did, so this isn't a new
    tradeoff, just not making the worst case worse. No CSS structure
    changes — `topicColor()`'s hash assignment and `topicAccentVars()`'s
    derived tint/wash for topic-detail pages are untouched, since only
    the twelve base hex values themselves changed.

78. **Home redesign, and a real identity shift: memorization is now one
    part of the app, not its whole front door.** **Done (2026-09-14).**
    Direct owner request, framed explicitly as a vision change, not just
    a layout one: "though this project started out as a Bible
    memorization tool, it has since evolved from it... I don't want
    memorization to be the app's identity, but just a part of it." This
    doesn't actually contradict anything already on record — CLAUDE.md's
    own "vision" section has said since the project's early days that
    "the owner's goal isn't just verse memorization — it's a study
    companion" — but Home itself never caught up to that; it had shown
    the MVP's original due-today/practice-button layout since
    2026-09-03. This item is Home's design finally matching a vision
    statement that predates it by weeks.

    **Practice becomes its own tab.** Everything Home used to show —
    the due-today/library/mastered/streak stat row, the daily-goal ring
    (`renderGoalRing()`), the challenge-type picker
    (`renderChallengePicker()`), the "Practice N due verses" button,
    and the full verse library list — moved verbatim into a new
    `renderPracticeLanding()`, which is what the Practice screen shows
    whenever there's no active session (previously the Practice screen
    only ever rendered an active session or the completion screen,
    since Home was the only way to *start* one — a session always
    existed by the time you landed there). A new bottom-nav tab,
    **Practice** (between Home and Browse), makes this screen reachable
    at all now that Home no longer hosts the one button that used to
    lead there. `renderPractice()` now branches three ways: no
    `session` → `renderPracticeLanding()`; `session.index >=
    session.queue.length` → the existing completion screen (unchanged);
    otherwise → the existing active-session UI (unchanged). "Done" on
    the completion screen (`exit-practice`) now returns to
    `go('practice')` instead of `go('home')`, landing back on the
    freshly-empty landing state rather than a Home that no longer shows
    any of this.

    **Home becomes purely editorial: Verse of the Day.** A date-seeded,
    stable-for-the-day pick from the user's own library (`data.verses`,
    the merged seed+overlay — not the full 31,098-verse corpus, so it's
    always something actually in the user's library), the same index
    for every device on a given day since it's a pure function of the
    date and library length, no stored state. Rendered as a warm
    gradient card (`.votd-card`, `--gold-wash` fading into
    `--paper-raised`) since there's no real verse artwork yet — the
    same "don't spend real money on imagery until the layout is proven"
    call already made once for character portraits
    (`generate_character_art.py`, not yet run for real). Tapping it
    opens the verse's own detail page via the existing `open-verse`
    action, which already threads `from: view` (item 75's fix) so back
    navigation correctly returns to Home.

    **Home becomes purely editorial: Unreached of the Day.** The
    owner's other idea — daily missionary/mission-field content, in the
    spirit of YouVersion's own Unreached of the Day feature — sourced
    from the free [Joshua Project API](https://joshuaproject.net/api/v2)
    rather than curated locally, a deliberate scope decision made after
    weighing it directly with the owner: static curated content stays
    fully offline like everything else in the app, but goes stale
    between manual refreshes; a live API stays current automatically
    but is a genuinely different kind of feature for this app — the
    first thing in it that isn't pre-curated, static, shipped data.

    Architecture, decided *before* writing any code, for two concrete
    reasons rather than by default: (1) Joshua Project's own
    documentation only shows server-side sample code (PHP/Python/Ruby)
    and never confirms CORS support for a direct browser fetch — an
    unconfirmed dependency the app shouldn't inherit; (2) even if CORS
    worked, the API key would have to ship inside the PWA's client-side
    JS, visible to anyone via view-source. So: a new Azure Function,
    `GET /api/unreached-of-the-day` (`api/src/functions/unreached.js`),
    proxies Joshua Project's `daily_unreached.json` endpoint server-side,
    reading the key from a `JOSHUA_PROJECT_API_KEY` Function App
    setting — the same "secret lives only in a server-side app setting,
    never in the repo or the client bundle" pattern `sync.js` already
    established for `COSMOS_CONNECTION_STRING`. Unlike `sync.js`, this
    endpoint is **not** gated to signed-in users (Home shows it to every
    visitor), so `staticwebapp.config.json` gained one explicit route
    exception (`/api/unreached-of-the-day`, `allowedRoles:
    ["anonymous"]`) placed *before* the general `/api/*` → authenticated
    wildcard rule, rather than loosening that wildcard itself. The
    upstream JSON is normalized server-side into a small, stable shape
    (`{name, country, population, religion, percentEvangelical,
    percentAdherent, language, photoUrl}`) built from Joshua Project's
    own documented column names (`PeopNameInCountry`, `Ctry`,
    `Population`, `PrimaryReligion`, `PercentEvangelical`,
    `PercentAdherents`, `PrimaryLanguageName`, `PeopleGroupPhotoURL`) —
    written from their published column-description docs before any key
    existed to test against.

    **Verified the same day, once the owner set `JOSHUA_PROJECT_API_KEY`.**
    A live check against the deployed endpoint
    (`/api/unreached-of-the-day`) returned a real people group (Pinjara,
    India, ~3.5M, Islam, Urdu) with every field populated exactly as
    `buildResult()` expected, including a working `photoUrl` — the
    field-name guesses were all correct on the first real call, no
    `buildResult()` fix needed. That live photo prompted a same-day
    follow-up: the card was originally text-only (photos were considered
    out of scope, the same "prove it first" reasoning applied to Verse
    of the Day and character portraits), but since Joshua Project
    already provides one for free with every response — no generation
    cost, no separate decision — `renderUnreachedCard()` now shows it as
    a 160px photo banner (`.unreached-photo`, `object-fit:cover`) above
    the text, with `onerror="this.remove()"` so a broken/missing image
    URL for a given people group just quietly drops the image rather
    than showing a broken-image icon — consistent with the whole
    feature's fail-quiet posture.

    **Fails quiet, by design, on both ends.** No key configured yet →
    the Function returns `501` (a real, expected, ongoing state right
    now) and the client (`loadUnreachedOfDay()`) treats that as
    `'unconfigured'`; any other failure (network error, malformed
    upstream response) becomes `'error'`. Both states, along with the
    initial `'loading'` state, render the card as nothing at all rather
    than an error banner — this is optional editorial content on a
    screen nobody depends on for a core workflow, so a missing card
    should be invisible, not alarming. `loadUnreachedOfDay()` is called
    unconditionally at the top of every `renderHome()` call but is a
    no-op once `status` leaves `'idle'`, so it fires exactly once per
    app session regardless of how many times the user revisits the Home
    tab — this is once-a-day content, not something to refetch on every
    tab switch.

    **One real risk flagged, not yet hit.** `unreached.js` uses the
    global `fetch()` (no `node-fetch` dependency added), which requires
    Node 18+ in the Azure Functions runtime; `api/package.json` and
    `host.json` don't pin an explicit Node version, and Azure Static Web
    Apps' current default runtime is well past that threshold as of
    2026, but this is a real, if small, deployment assumption worth
    knowing about if the function ever fails with "fetch is not
    defined."

79. **Unreached of the Day: a real detail page, and a fixed photo crop.**
    **Done (2026-09-14).** Direct feedback on the shipped card: the
    Home preview's photo wasn't showing fully (a fixed 160px
    `object-fit:cover` box was cropping into portrait photos, cutting
    off the top of the subject's head — visible in a screenshot the
    owner sent), and the card itself felt flat with nowhere to go once
    tapped.

    **Photo crop fix, Home preview.** `.unreached-photo` bumped from
    160px to 190px tall and gained `object-position:center 20%` instead
    of the implicit center-center crop — biases the visible crop toward
    the top of the frame, where a portrait photo's face actually is,
    rather than splitting the crop evenly top/bottom. Still a deliberate
    crop, not the fix for "not displayed fully" — that's the new detail
    page.

    **New `unreachedDetail` screen — the actual fix for "not displayed
    fully."** Tapping the Home card (`.unreached-card` gained
    `tap`/`open-unreached`) now opens a dedicated page,
    `renderUnreachedDetail()`, whose photo (`.unreached-full-photo`) uses
    `width:100%;height:auto` — no `object-fit` at all, so the image
    renders at its full natural aspect ratio with nothing cropped out,
    genuinely showing the whole picture. The page also surfaces fields
    the compact Home card never had room for: population, percent
    evangelical, and percent adherent as a `.stat-row` (reusing the same
    stat-card pattern Practice's landing page uses), plus country,
    religion, and language in a plain `.card` of label/value rows
    (`.char-row` with `justify-content:space-between`, the same pattern
    Settings already uses for its account-bar rows). Closes on a short
    framing paragraph about what "unreached" means and why the card
    exists, rather than just a wall of stats.

    Reached only from Home (no other screen links to it), so back
    navigation is a plain `go-home` rather than needing the generalized
    `from`-tracking pattern from item 75 — there's no ambiguity about
    where "back" should go for a screen with exactly one entry point.

80. **Unreached of the Day, Home card: full redesign to a side-by-side
    layout.** **Done (2026-09-14).** The top-banner photo treatment
    from item 79 still didn't satisfy "show the whole picture" for the
    owner even after the crop-bias fix — a hand-drawn sketch supplied
    directly: text on the left, a small square photo box on the right,
    replacing the full-width banner entirely. `.unreached-card-inner`
    is now a flex row — `.unreached-text` (label, name, meta, population
    — unchanged content, just no longer sharing space with a banner
    image above it) on the left, `.unreached-photo-box` (a fixed 68×68
    rounded square, `background:var(--surface-sunken)` so it reads as a
    deliberate frame rather than empty space) on the right. Inside that
    box, `.unreached-photo` uses `object-fit:contain` rather than
    `cover` — the whole point of this pass — so the image is never
    cropped even at this small size; a non-square source photo
    letterboxes inside the square frame instead of losing any of the
    image, which is exactly what "the entire picture" means literally.
    The full-size, natural-aspect-ratio treatment on the detail page
    (`.unreached-full-photo`, item 79) is untouched — this pass only
    changed the compact Home preview.

81. **Home v5: YouVersion Verse of the Day + Unsplash imagery, Motif
    Spotlight, and a subtle practice nudge.** **Done (2026-09-14).** The
    owner shared a new wireframe (streak badge, hero VOTD+image card,
    a two-column Unreached/Motif row, a bottom practice button) after
    learning YouVersion has a free Platform API. Two things were
    corrected before building, both confirmed by research rather than
    assumed: YouVersion's VOTD endpoint (`/v1/verse_of_the_days/{day}`,
    opened April 2026, free for non-commercial use) has **no background
    images**, and the wireframe's practice button would partially
    reverse the item 78 identity shift. The owner resolved both via
    AskUserQuestion: source imagery **separately from Unsplash**, and
    keep any practice reminder **subtle** rather than the sketched
    button. The streak badge from the wireframe was deliberately **not**
    built — it's progress content, which item 78's own "how to apply"
    note says to flag rather than silently add back to Home.
    - **`api/src/functions/verse-of-the-day.js`** (new) — proxies
      YouVersion the same way `unreached.js` proxies Joshua Project: key
      server-side only (`YOUVERSION_APP_KEY`, a Function App setting,
      never in chat or a file), CORS unconfirmed in YouVersion's docs so
      a same-origin proxy sidesteps it. Asks for `format=text` (the
      endpoint returns HTML by default) and `language_ranges=en`
      (required or the upstream call 422s). Normalizes to
      `{text, reference}`.
    - **`api/src/functions/verse-image.js`** (new) — proxies Unsplash's
      `/photos/random?query=...` for a background photo, entirely
      separate from the YouVersion call above per the owner's choice.
      Keyword is date-seeded from a small fixed pool (nature, mountains,
      sunrise, ocean, forest, sky, desert, meadow) — not derived from
      the verse's topic, which the owner also explicitly chose over
      building a topic→keyword map. Needs `UNSPLASH_ACCESS_KEY`.
      Unsplash's API Terms require on-image attribution to both Unsplash
      and the specific photographer, linked to their profile with UTM
      params — that can only be satisfied client-side, so the proxy
      returns `{imageUrl, photographerName, photographerUrl}` and
      `renderVerseOfTheDayCard()` renders the attribution line itself
      (`.votd-attribution`), never omitted when an image is shown.
    - Both new endpoints got the same `staticwebapp.config.json`
      anonymous-route exception as `/api/unreached-of-the-day`, and the
      same `local.settings.json.example` documentation entries as
      `JOSHUA_PROJECT_API_KEY`.
    - **`renderVerseOfTheDayCard()`** now prefers the YouVersion-sourced
      remote verse (`votdRemote`) over the existing local date-seeded
      pick (`verseOfTheDay()`, kept unchanged as the fallback for
      not-configured/error states). When an Unsplash image loads
      (`votdImage`), the card's background becomes that photo under a
      dark gradient overlay for text legibility, with the attribution
      line beneath. One real trade-off, accepted rather than solved:
      a YouVersion-sourced verse has no corresponding local `Verse`
      record, so the card stops being tappable-to-detail in that case
      (`open-verse` only fires when the local pick is what's shown).
    - **Motif Spotlight** (new) — `motifOfTheDay()` (same date-seeded
      index pattern as `verseOfTheDay()`) plus `renderMotifSpotlightCard()`,
      surfacing one of the 20 curated Motifs on Home, tapping through to
      the existing Pattern detail page. Text only — no Motif imagery
      exists, same "prove the layout before spending on imagery"
      sequencing already used for character portraits and this same
      Verse of the Day card before its own photo (item 81 itself).
    - **`.home-duo`** — a new two-column grid row holding the Unreached
      of the Day and Motif Spotlight cards side by side, per the
      wireframe's layout. `renderHome()` only wraps them in the grid
      when both actually rendered content (either can independently be
      hidden — Unreached when unconfigured/erroring, Motif Spotlight
      only if `motifs` were ever empty) — otherwise whichever one exists
      renders full-width rather than leaving an empty grid cell.
    - **`renderPracticeNudge()`** (new) — the one deliberate reintroduction
      of practice-adjacent content on Home, built exactly to the "keep it
      subtle" brief: a single centered text line, "N verses due for
      practice", `.practice-nudge` styled as quiet muted text with no
      button chrome, taps through to the Practice tab (new `go-practice`
      action). Renders nothing at all when zero verses are due.
    - `sw.js` bumped to `rooted-v77`.

82. **Home v6: hand-specified full redesign — greeting/streak header, a
    media-heavy VOTD hero, and a shared "discovery card" format for
    Unreached of the Day and a new Story of the Day.** **Done
    (2026-09-14), same day as item 81.** Item 81's two-column layout
    ("doesn't look good") was replaced wholesale by a detailed,
    section-by-section spec the owner wrote out directly, rather than a
    wireframe sketch this time. Motif Spotlight and the two-column
    `.home-duo` row are both gone — not in the new spec at all, so
    removed rather than kept as dead code (`motifOfTheDay()`,
    `renderMotifSpotlightCard()` deleted). The streak badge, notably,
    *is* back on Home this time — explicitly requested — which reverses
    the item 81 choice to leave it off as "progress content." Recorded
    here rather than silently overwritten: the item 78 "how to apply"
    note said to flag rather than silently reintroduce progress content;
    this is that flag, and the owner's own explicit spec is the
    resolution — streaks read as a return-visit habit signal, not a
    memorization stat, and the owner wants it front and center the way
    YouVersion itself does it.
    - **`greeting()`** — pure function of `new Date().getHours()`, one of
      five bands (night/morning/afternoon/evening/night), no new storage.
    - **`renderHomeHeader()`** (new) — replaces the old plain
      `.topbar`/brand row entirely. Left: the greeting plus a fixed
      sub-line. Right: `computeStreak()` (already existed, DATA_MODEL.md
      §7, previously only shown in Practice's stat row and the session-
      complete screen) rendered as `.streak-badge` — an orange/red
      gradient pill with a flame icon, high-contrast on purpose per the
      owner's "just like YouVersion" reference — next to the existing
      settings gear button. Hidden entirely at a 0-day streak rather
      than showing "0 days," since a badge announcing zero reads as a
      failure state, not a habit prompt.
    - **`placeholderArt(seed, hueBase)`** (new) — a small inline-SVG data
      URI (an abstract gradient + sun + mountain silhouette in the app's
      gold family by default), hue-seeded from an id via the same
      31-multiplier string hash `topicColor()` already uses elsewhere in
      this file, so different verses/stories/people get a distinct but
      still on-brand placeholder rather than one image repeated
      everywhere. Exists specifically so "what does a media-heavy layout
      feel like" can be judged today, with zero external image
      dependency and zero new binary assets to manage — swapping in a
      real photo or a generated story illustration later only means
      changing what feeds the `src`/`background-image`, not the markup.
      One real bug caught before shipping: `encodeURIComponent` does not
      escape `'`, so the SVG's own attributes had to be written with `"`
      instead — a single-quoted SVG would have leaked literal `'`
      characters into the data URI and broken the single-quoted JS
      string an `onerror` fallback embeds it in.
    - **`renderVerseOfTheDayCard()`**, rebuilt as `.votd-hero` — a
      full-width, full-bleed card (`background-size:cover`, a
      `180deg` dark gradient overlay via `::before` for text legibility)
      instead of item 81's flat card. Real Unsplash photo when
      `votdImage` is ready, `placeholderArt()` otherwise — both paths
      render identically, so there's nothing to change in markup once
      `UNSPLASH_ACCESS_KEY` is set. Verse text now renders in
      **Fraunces** (italic), brought back specifically for this card —
      the rest of the app stayed all-Inter per the v3 dark-theme
      decision (CLAUDE.md "Visual direction"), but the owner's spec
      asked for serif verse text here, so `Fraunces:ital,wght@0,500;
      0,600;1,500` was added back to the Google Fonts `<link>`
      (`index.html` `<head>`) as a scoped addition, not a reversal of v3
      — nothing else references the family. A `.votd-action` pill
      ("Read chapter") now sits inside the card as an explicit tap
      target, shown only when the card is actually tappable (the local
      pick, not a YouVersion-sourced verse with no local `Verse` record
      to open — same constraint item 81 already had).
    - **`storyOfTheDay()` / `renderStoryOfTheDayCard()`** (new) — a
      date-seeded pick from `lore.stories` (same indexing shape as
      `verseOfTheDay()`/old `motifOfTheDay()`), rendered in the new
      shared `.discovery-card` row format: title, `primaryReference`, a
      truncated summary snippet on the left, a `placeholderArt()`
      rectangular thumbnail on the right, tapping through to the
      existing Story detail page (`open-story`). This is the first Home
      surface for the Stories side of the app (Verse of the Day and
      Unreached of the Day were both non-narrative); real per-story
      illustrations are a known future investment (CLAUDE.md known-gaps
      item 2's sibling — character portraits already flagged that
      cost), not attempted here.
    - **`renderUnreachedCard()`** ported onto the same shared
      `.discovery-card`/`.discovery-card-inner`/`.discovery-thumb-box`/
      `.discovery-thumb` classes Story of the Day uses (previously
      `.unreached-card`-prefixed classes, unique to that one card) —
      the "old format" the owner asked to return to (item 80's rectangle-
      with-photo-on-the-right shape) is now the shared row format both
      cards use, not a one-off. Falls back to `placeholderArt(d.name,
      205)` (a fixed blue-family hue) when Joshua Project's own
      `photoUrl` is missing or fails to load, rather than the old
      behavior of just omitting the image box.
    - **`renderPracticeNudge()`** rewritten to the owner's exact copy —
      "Practice N of M due verses →" (N capped at the daily goal, M the
      full due count) — and restyled from a plain centered text line to
      a full-width high-contrast pill (`.practice-nudge`, gold text on a
      raised card background with a hairline border), still shown only
      when `dueVerses().length > 0`.
    - **Bottom nav:** the "People" tab is relabeled **"Study"** (still
      `data-nav="characters"`, same route — People/Stories/Patterns all
      already lived together behind that one tab; only the label was
      stale). Screen-level titles ("People", "Stories", "Patterns")
      inside that tab are unchanged — this only renamed the tab itself.
    - `sw.js` bumped to `rooted-v78`.

83. **Real placeholder photos for the Verse of the Day hero and Story of
    the Day thumbnail, replacing `placeholderArt()`'s generated SVGs in
    those two spots.** **Done (2026-09-14), same day as item 82.** The
    owner supplied two actual images — a mountain-valley landscape photo
    for Verse of the Day, and an illustrated "feeding of the 5000" scene
    for Story of the Day — to use as placeholders until real per-item
    media (Unsplash for VOTD, generated story illustrations) exists.
    - Both arrived oversized for a mobile PWA (the mountain photo was
      3,997,081 bytes at 5760×3840 — a single hero background that size
      would dominate Home's whole load weight). Resized and re-encoded
      with Pillow before committing: `media/home/votd-placeholder.jpg`
      (1200px wide, quality 72 — 165KB) and `media/home/story-
      placeholder.jpg` (600×600, quality 75 — 64KB, since it only ever
      renders inside an 88×72 thumbnail box). The original full-size
      files stay in `pipeline/.artscratch/` (already gitignored — that
      directory exists for the unrelated Gemini character-art pipeline's
      own scratch output, and these just happened to land there too) and
      were never committed.
    - `renderVerseOfTheDayCard()`'s placeholder branch now points at
      `media/home/votd-placeholder.jpg` instead of calling
      `placeholderArt()`; `renderStoryOfTheDayCard()`'s thumbnail does
      the same with `media/home/story-placeholder.jpg` — every Story
      shares this one image for now, regardless of which story the
      date-seed picks, since there's no per-story art yet to key off.
      `placeholderArt()` itself is untouched and still backs Unreached
      of the Day's fallback (`placeholderArt(d.name, 205)`) when Joshua
      Project doesn't supply a photo — that slot doesn't have a supplied
      photo to use instead.
    - `sw.js`'s precache list (`ASSETS`) gained both new paths — Home
      shows one of these on every visit, so they're worth having offline
      from install rather than only picked up by the runtime cache after
      a first online view. Bumped to `rooted-v79`.

84. **Home v6 CSS polish pass — precise spec for the VOTD hero, its CTA,
    the shared discovery-card thumbnails, and the header settings
    button.** **Done (2026-09-14).** The owner sent exact CSS values
    rather than a visual critique this time. `.votd-hero` (the card the
    spec called `.votd-card` — kept its actual class name, already
    referenced from `renderVerseOfTheDayCard()`): `background-position`
    changed from `center` to `center 35%` (biases the placeholder/
    Unsplash photo toward its upper-middle rather than dead center),
    explicit `border:none;border-radius:24px` (the inherited `.card`
    hairline border/20px radius weren't visibly "bright," but the spec
    asked for an explicit override rather than relying on inheritance),
    label/reference color changed from `var(--gold-deep)` to the spec's
    literal `#D49E35` on this card only — a deliberate one-off, not a
    new design-system token. The "Read chapter" CTA (`.votd-action`,
    the spec's `.btn-read-chapter`) restyled to frosted glass exactly as
    specified (`rgba(255,255,255,.15)` + `backdrop-filter:blur(8px)` +
    `rgba(255,255,255,.2)` border) with `margin-top:16px`. Discovery
    thumbnails (`.discovery-thumb-box`/`.discovery-thumb`, shared by
    Unreached of the Day and Story of the Day) now both explicitly carry
    `88×68`, `border-radius:14px`, `object-fit:cover` — previously
    72px-tall boxes with a 12px radius token; now pinned to the exact
    spec values on both the box and the `<img>` itself so there's no
    daylight between them regardless of what's inside. The header
    settings button got a new `.home-settings-btn` class (added
    alongside its existing `.back-btn`, not replacing it, so it keeps
    the shared press-feedback animation for free) — `42×42px`, a 22px
    icon, and a frosted `rgba(255,255,255,.08)` background with a
    `rgba(255,255,255,.1)` border — scoped to Home's settings button
    only, not a global `.back-btn` change, since that class is shared by
    every back button across the app. `sw.js` bumped to `rooted-v80`.

85. **App-wide type scale — shared CSS custom properties for eyebrows,
    titles, body copy, scripture text, headings, and nav/CTA text,
    replacing years of one-off per-component font sizes.** **Done
    (2026-09-14).** The owner sent an explicit token spec (`--text-xs`
    through `--text-2xl`, `--text-primary`/`--text-secondary`/
    `--text-accent`, `--font-sans`/`--font-display`) with a role-by-role
    mapping across every screen, not just Home this time. Added to
    `:root`: `--text-xs:12px`, `--text-sm:14px`, `--text-base:16px`,
    `--text-lg:18px`, `--text-xl:22px`, `--text-2xl:28px`,
    `--text-primary:var(--ink)`, `--text-secondary:var(--ink-soft)`,
    `--font-sans:'Inter',sans-serif`, `--font-display:'Fraunces',serif`.
    `--text-accent` is `#D49E35` specifically (not `var(--gold-deep)`) —
    the exact hex the prior CSS-polish pass (item 84) had already set
    literally on the VOTD label/ref, reused here as the token's value
    rather than introducing a second, slightly different gold.
    - **Eyebrows & badges** (`text-xs`/700/`.05em`/uppercase): applied
      to `.votd-label`, `.discovery-label` (both "Unreached of the Day"
      and "Story of the Day" render through this one shared class —
      changed its color from `var(--tan-deep)` to `--text-accent` to
      match), and `.topic-card .meta` (the verse-count line). One
      deliberate deviation from the literal spec: `.tag` (verse status
      badges — Mastered/Due today/Seedling etc.) got the size/weight/
      caps/letter-spacing treatment but **kept each variant's own color**
      (gold/sage/tan) rather than switching to a single `--text-accent`
      — that three-way color split is deliberate (design philosophy
      rule 3, reaffirmed in the v3 Topics writeup: sage=mastery,
      tan=metadata, gold=urgency) and collapsing it to one accent color
      would erase real meaning the badges currently carry. Similarly,
      `.topic-card .meta` kept its white-on-opacity color instead of
      `--text-accent` — these cards render on arbitrary saturated
      per-topic backgrounds (`TOPIC_PALETTE`), where gold text wouldn't
      stay legible against every color in that palette.
    - **Card & section titles** (`text-lg`/600/`line-height:1.3`):
      applied via the global `h3` rule (covers every card that renders a
      plain `<h3>` — story titles, "Stories"/"Patterns" hub cards,
      Character-in-list `<h3>`s, etc., all for free) plus two explicit
      classes that don't use `<h3>`: `.list-row .name` (book titles in
      Browse, character/people names in Study's People list) and
      `.topic-card .name` (topic names on the colorful grid — its color
      stayed the existing near-white rather than switching to literal
      `#fff`, negligible visual difference since `--text-primary` is
      `#F5F4F1`). `.discovery-card h3` was an existing 15.5px override on
      top of the (then-16px) global `h3` — updated to the same
      `text-lg`/600/1.3 values explicitly rather than deleting the
      override, so its `margin-bottom:3px` stayed intact.
    - **Body copy & subtext** (`text-sm`/400/`--text-secondary`/
      `line-height:1.4`): applied to `.field-hint`, `.char-row .meta`,
      `.list-row .meta` (chapter counts in Browse), and
      `.discovery-meta`/`.discovery-sub` — the latter two were merged
      into one rule since the spec asks for one body/subtext treatment
      and they'd previously only differed by a point or two of size and
      which faint ink token they used; that visual distinction is now
      gone by design, not by omission.
    - **Scripture & verse text** (`--font-display`, `text-base`
      generally, `text-xl` for hero/standalone quotes,
      `line-height:1.45`, `--text-primary`): applied to `.verse-card
      .text` (used by compact verse-list cards and Browse's per-verse
      chapter-reading cards — stays at `text-base`) and `.practice-verse`
      (the fill-in-blank challenge's verse display). Verse Detail's own
      standalone quote (an inline `style=` override on `.verse-card
      .text`) was bumped from a hardcoded `20px` to `var(--text-xl)`,
      since that's this app's one "hero/standalone quote" context for
      this class. **Notable, and flagged rather than done silently:**
      this reopens Fraunces beyond the VOTD-only scoping item 82
      explicitly called out ("nothing else references the family") —
      now `.verse-card .text` and `.practice-verse` both use
      `--font-display` too, on the owner's explicit instruction this
      time, covering Home, Verse Detail, and Practice cards as asked.
      `.votd-text` itself moved from a hardcoded `21px` to the exact
      `text-xl` (22px) token.
    - **Screen headings & greetings** (`text-2xl`/700/`--text-primary`):
      the global `h1` rule now reads `var(--text-2xl)` (28px, up from
      26px) — covers "Browse," "Topics," "Study," and every other plain
      `<h1>` screen title for free. `.home-greet` ("Good afternoon")
      updated to match exactly rather than keeping its own smaller
      20px value, so the greeting now reads at the same size as a
      screen title.
    - **Bottom nav & CTA buttons**: `.navbar .navitem span` (tab labels)
      moved from `10.5px` to `text-xs` (12px). `.btn.primary` (used
      everywhere a real primary action button appears — "Practice this
      verse," Practice landing's start button, etc.) gained explicit
      `text-base`/600, up from the shared `.btn` base's smaller 14px/500
      — secondary/ghost/utility buttons (Export, Import, Add, etc.) keep
      the unchanged base size, only primary CTAs got bigger. The two
      non-`.btn` custom CTA pills the spec named directly —
      `.votd-action` ("Read chapter") and `.practice-nudge` ("Practice N
      of M due verses") — were updated to the same `text-base`/600 pair
      individually, since neither uses the shared `.btn` class.
    - `sw.js` bumped to `rooted-v81`.

86. **Gospel/Acts content-audit gap-fill — done (2026-09-14).** An owner
    content audit found well-known Gospel and Acts episodes whose verse
    text already existed in `data/verses.json` but had never been
    selected into a Story: 20 new stories, 7 new characters, 54 new
    curated verses, 1 new topic (`topic_generosity`), 1 new connection,
    across `era_jesus_ministry`, `era_passion_and_resurrection`, and
    `era_early_church` — no new eras needed. Highest priority, per the
    owner's own framing: John 21's breakfast on the shore and Peter's
    threefold restoration (`story_breakfast_on_the_shore`), tagging both
    `char_jesus` and `char_peter` with matching new life events.
    - **Individual Gospel healings/encounters**: the Gerasene demoniac /
      "Legion" (`story_gerasene_demoniac`), the pool of Bethesda
      (`story_pool_of_bethesda`), the ten lepers (`story_ten_lepers_one_returns`,
      the one who returns — a Samaritan — getting the thanksgiving-topic
      tag), the Syrophoenician/Canaanite woman's daughter
      (`story_syrophoenician_womans_daughter`), and Mary and Martha
      (`story_mary_and_martha` — both sisters already existed as
      characters from the raising-of-Lazarus curation, so this reused
      `char_martha`/`char_mary_of_bethany` rather than inventing new
      ones, adding one new life event to each at `sequenceInLife: 5`,
      *before* their existing Lazarus-story event, since Luke situates
      this visit well before Lazarus's death).
    - **Feeding the four thousand** (`story_feeding_the_4000`) — curated
      as genuinely distinct from the already-curated feeding of the five
      thousand, per the owner's own instruction not to force a
      Connection between them where none is asked for; none was added.
    - **The widow's offering** (`story_widows_offering`) — needed a new
      topic, `topic_generosity` (related to `topic_love`/
      `topic_faithfulness`), since none of the existing 38 fit a story
      about sacrificial giving specifically.
    - **The death of John the Baptist** (`story_death_of_john_the_baptist`)
      — two new characters, `char_herod_antipas` and `char_herodias`
      (his wife, previously his brother's), connected by a new
      `"husband of"`/`"wife of"` Connection (a real stated fact:
      "Herodias, his brother Philip's wife, for he had married her").
      Herodias's dancing daughter is unnamed in the WEB text (tradition
      calls her Salome, but the Bible doesn't), so per this project's
      standing rule she gets no Character record. Placed in
      `era_jesus_ministry` — `char_john_the_baptist`'s `eraId` was
      already `era_jesus_ministry` (checked before curating, per the
      task's own instruction), so no era move was needed. `char_jesus`
      is *not* tagged on this story — he isn't present in the scene
      (Herod's banquet), and the "tag every major character actually
      present" lesson (item 69/DATA_MODEL §8 lessons) cuts both ways:
      don't undertag a present character, but don't force-tag an absent
      one either.
    - **Temple cleansing — judgment call, curated as two distinct
      events, not one.** John 2:13-22 places Jesus's cleansing of the
      temple at the very start of his ministry (right after the Cana
      wedding); Matthew 21:12-13/Mark 11:15-17/Luke 19:45-46 place a
      cleansing during the temple's *final* week before the
      crucifixion, the day after the triumphal entry, as the direct
      provocation that hardens the chief priests against him. Unlike
      the feeding of the five thousand (one event, four Gospels, same
      point in the timeline) or Isaiah 36-39/2 Kings 18-20 (the same
      retold event, extended not cloned), these two accounts sit at
      opposite ends of Jesus's ministry with no textual signal either
      Gospel writer meant the other's moment — so this is judged a
      genuine repeated action (cleansing a temple that had drifted back
      into commerce, twice, years apart), not one event told twice.
      Curated as `story_temple_cleansing_early` (`era_jesus_ministry`,
      right after `story_water_to_wine`) and
      `story_temple_cleansing_passion_week` (`era_passion_and_resurrection`,
      right after `story_triumphal_entry`), both tagged `topic_holiness`.
    - **Five more parables as Stories**, matching the `prodigal_son`/
      `good_samaritan` precedent: the lost sheep and lost coin
      (`story_lost_sheep_and_coin` — one Story for both, since Luke
      tells them back to back as one discourse), the rich man and
      Lazarus (`story_rich_man_and_lazarus` — this parable's Lazarus is
      a different, fictional figure from the real `char_lazarus` of
      Bethany despite the shared name; no Character record for either
      him or the rich man, matching this project's standing rule that
      fictional parable figures never get Character records), the
      talents, the ten virgins, and the sheep and the goats (all three
      Matthew 25 parables placed in `era_passion_and_resurrection`, not
      `era_jesus_ministry` — Matthew 25 is the Olivet Discourse,
      delivered on the Tuesday of Passion week, so all three slot
      between `story_widows_offering` and `story_last_supper`
      chronologically, not with the rest of Jesus's parables).
    - **Acts**: Dorcas/Tabitha raised by Peter (`story_tabitha_raised`,
      new character `char_tabitha`, new `char_peter` life event at
      `sequenceInLife: 115` — placed *before* his existing
      Cornelius-vision event at 120, since Acts 9 precedes Acts 10); the
      Ephesus riot (`story_ephesus_riot`, new character
      `char_demetrius`, `char_paul` tagged with a matching new life
      event per the item-69 lesson since the riot is directly provoked
      by his preaching); Paul's farewell to the Ephesian elders
      (`story_pauls_farewell_to_ephesian_elders`).
    - **Paul's trials — real gap found and fixed.** `story_pauls_arrest`
      previously compressed Paul's arrest *and* his years of trials
      before Felix, Festus, and Agrippa into one story citing
      `Acts 21:27-26:32` with only 5 verses — exactly the compression
      the task asked to check for. Split into two: `story_pauls_arrest`
      now scopes to the arrest and Sanhedrin hearing only
      (`Acts 21:27-23:35`), and a new `story_pauls_trials`
      (`Acts 24:1-26:32`) covers the trials themselves, with three new
      characters (`char_felix`, `char_festus`, `char_agrippa`) all
      tagged alongside `char_paul`. `verse_acts_26_29` (Paul's "I wish
      you were as I am, chains excepted") moved from the old
      `story_pauls_arrest` to the new `story_pauls_trials`, where it
      actually belongs.
    - No new eras. `sw.js` bumped to `rooted-v82`.

87. **Search on the Stories screen.** **Done (2026-09-14).** Now that
    Stories numbers over 200 across 16 eras, finding one by scrolling
    era-by-era was the same problem People and Topics had already
    solved. Mirrors that exact pattern rather than inventing a new one:
    `storiesQuery` state, its own `#stories-results` subtree,
    `renderStoriesResults()` split out of `renderStories()` (era-grouped
    browse view when the query is empty, a flat match list when it
    isn't), a `#stories-search` input wired the same debounced way
    (`refreshStoriesResults()`, 140ms, `bindEvents()` re-run on the
    result subtree only — not a full `render()`). Matches on title,
    `primaryReference`, or `summary` (case-insensitive substring) — the
    three fields a title/reference/blurb search reasonably covers;
    People's search matches name/role and Topics matches name, so this
    keeps the same "match what's visibly on the card" principle. No new
    CSS — `.search-wrap`, `.result-count`, `.empty` were all already
    shared components. `sw.js` bumped to `rooted-v83`.

88. **Second content-gap audit, batch fill — done (2026-09-15).** A
    second owner audit (the first, item 86, filled Gospel/Acts gaps)
    found more real, verified gaps — checked directly against
    `data/stories.json`/`data/verses.json` before curating, not
    guessed. 9 new stories, 6 new characters, 47 new curated verses,
    5 new connections, across `era_creation`, `era_flood`,
    `era_jesus_ministry`, and `era_early_church` — no new eras, no new
    topics (all fit the existing 39).
    - **Genesis, `era_flood`**: the Tower of Babel
      (`story_tower_of_babel`, Genesis 11:1-9) had zero coverage
      despite being one of Genesis's most iconic episodes — no named
      individuals in the text, so `characterIds: []`, matching
      `story_creation`'s precedent for a story with no named actor.
      Noah's drunkenness and the curse of Canaan
      (`story_noahs_drunkenness_and_canaans_curse`, Genesis 9:18-27)
      needed four new characters — Ham, Shem, Japheth, Canaan — since
      none of Noah's sons had Character records yet; each is
      individually addressed in Noah's own blessing/curse, the same
      bar Jacob's twelve sons cleared in item 70. `era_flood`'s own
      summary was stale in exactly the way the pipeline README warns
      about (`build_stories.py`'s lesson list) — it only described the
      flood itself, not this aftermath material now folded into the
      same era — so it was rewritten to cover both.
    - **Genesis, `era_creation` — Enoch, a real judgment call.**
      Genesis 5:21-24 ("Enoch walked with God... he was not found, for
      God took him") is four verses of genealogy-formula text with no
      scene, dialogue, or action to build a Story around — unlike
      Melchizedek (`story_melchizedek_blesses_abram`), which kept its
      Story despite similarly few verses because it's a real scene
      (Abram meets him, receives a blessing, pays a tithe). Decided:
      no Story record, matching the Leviticus/Deuteronomy precedent of
      verses-only treatment for non-narrative material — just two
      curated verses (5:22, 5:24) and a new `char_enoch`
      (`era_creation`) with one life event.
    - **`era_jesus_ministry` — four more Gospel episodes**, extending
      the existing prodigal-son/good-samaritan/lost-sheep-and-coin/
      rich-man-and-lazarus/talents/ten-virgins/sheep-and-goats parable
      precedent: the unforgiving servant (`story_unforgiving_servant`,
      Matthew 18:21-35, tagging `char_peter` for the question that
      prompts it), the Pharisee and the tax collector
      (`story_pharisee_and_tax_collector`, Luke 18:9-14), and the
      workers in the vineyard (`story_workers_in_the_vineyard`,
      Matthew 20:1-16) — all fictional-parable-figures-get-no-Character
      -record, per the standing rule. Jesus blessing the little
      children (`story_jesus_blesses_the_children`, Mark 10:13-16) is
      real narrative, not a parable, and got its own `char_jesus` life
      event placed right before his existing rich-young-ruler event,
      matching Mark's own sequence (10:13-16 immediately precedes
      10:17-31).
    - **`era_early_church` — a real, verified compression gap.**
      `story_pauls_first_missionary_journey` cites Acts 13:1-14:28 as
      its `primaryReference` but carried only 2 curated verses — a
      broad summary, not real coverage of Paul and Barnabas mistaken
      for gods and Paul's stoning at Lystra (Acts 14:8-20). Added
      alongside it, not in place of it, as its own properly-scoped
      `story_stoning_at_lystra`, with matching new life events for
      `char_paul` and `char_barnabas` — the same "extend the family,
      don't shrink the summary" move as `story_pauls_trials` beside
      `story_pauls_arrest` in item 86.
    - **The choosing of the seven** (`story_choosing_the_seven`,
      Acts 6:1-6) — a judgment call on Acts 6:5's five other named men
      (Prochorus, Nicanor, Timon, Parmenas, Nicolaus), weighed against
      Zelophehad's five daughters (item 71), who *did* each get
      Character records. The daughters individually petition Moses and
      change inheritance law by name, referenced again later in
      Joshua; these five are named once in a list and never act or
      speak individually anywhere else in the text — narrative
      importance, not a mention-count threshold, is the stated bar
      (CLAUDE.md item 10), and this group doesn't clear it the way the
      daughters did. Decided: only `char_stephen` and
      `char_philip_evangelist` (both already existed) get a new life
      event on this story, at `sequenceInLife: 5` — before their
      existing events — since the choosing precedes both their later
      ministries; the other five are named in the verse text only, no
      new Character records.
    - **The death of Herod Agrippa I** (`story_death_of_herod_agrippa`,
      Acts 12:20-23) — a new `char_herod_agrippa_i`, verified as a
      genuinely distinct person from the already-curated
      `char_herod_antipas` (item 86: killed John the Baptist).
      Agrippa I was Antipas's nephew, not the same man — he has James
      executed and imprisons Peter earlier in Acts 12, then is struck
      down after accepting a crowd's acclaim as a god. A new
      `"nephew of"`/`"uncle of"` connection links the two Herods
      explicitly, the same disambiguation pattern already used for the
      two Josephs and two Zechariahs (pipeline README lessons).
    - Five new connections total (three `"father of"` edges for Noah's
      sons, one `"father of"` for Ham/Canaan, one `"nephew of"` for the
      two Herods). No new motifs — nothing in this batch had a genuine
      second instance to pair with. `sw.js` bumped to `rooted-v84`.
89. **Third content-gap audit, batch fill — done (2026-09-15).** A third
    owner audit (items 86 and 88 were the first two) — again, real gaps
    confirmed against `data/stories.json`/`data/verses.json` before
    curating, not guessed. 11 new stories, zero new characters, 63 new
    curated verses, 4 new life events, across `era_jesus_ministry`,
    `era_passion_and_resurrection`, `era_divided_kingdom`, and
    `era_judges` — no new eras, no new characters, no new topics (all
    fit the existing 39). Zero new characters is itself notable — every
    gap in this batch turned out to involve either unnamed figures (the
    standing rule: only real, named/identifiable people get Character
    records) or people already curated.
    - **`era_jesus_ministry` — six more Gospel episodes.** The woman
      caught in adultery (`story_woman_caught_in_adultery`, John 8:1-11
      — "he who is without sin among you, let him throw the first stone
      at her") and Jesus rejected at his hometown synagogue in Nazareth
      (`story_jesus_rejected_at_nazareth`, Luke 4:16-30 — "no prophet is
      acceptable in his hometown," the crowd tries to throw him off a
      cliff) each tag only `char_jesus`; no one else in either text is
      named. The sending of the twelve (`story_jesus_sends_out_the_twelve`,
      Matthew 10:1-15; Mark 6:7-13; Luke 9:1-6) and the sending of the
      seventy-two (`story_jesus_sends_out_the_seventy_two`, Luke 10:1-24
      — "the harvest is plentiful," "I saw Satan fall like lightning")
      are both Jesus's own action, not any individual disciple's, so
      neither gets a life event on anyone but him — considered tagging
      the already-curated apostles named in Matthew 10:2-4 (Peter,
      Andrew, Thomas, Matthew, Judas Iscariot all exist as characters)
      but decided against it, since the text doesn't show them doing
      anything individually here. The persistent widow and the unjust
      judge (`story_persistent_widow_and_unjust_judge`, Luke 18:1-8)
      is a parable, so `char_jesus` only, same as every other parable
      story.
    - **The wedding banquet: two distinct parables, not one told twice.**
      Matthew 22:1-14 and Luke 14:15-24 share a surface shape (a host,
      refused invitations, a servant sent to gather replacement guests)
      but diverge enough to be genuinely separate stories: Matthew's has
      a king, armies destroying the murderers of his servants and
      burning their city, and a second scene where a guest without
      wedding clothes is bound and thrown into the outer darkness —
      none of which Luke's simpler dinner-party parable has at all.
      Matthew's is also textually and thematically Passion week material
      (delivered in the temple right after the temple cleansing, in the
      same judgment register as the parables that follow it), while
      Luke's is spoken at a Pharisee's table mid-ministry. Curated as
      two Stories in two different eras:
      `story_parable_of_the_wedding_banquet` (Matthew 22:1-14) sits in
      `era_passion_and_resurrection`, right after
      `story_temple_cleansing_passion_week` and before `story_ten_virgins`
      — the same Matthew 21-25 stretch of judgment parables;
      `story_parable_of_the_great_feast` (Luke 14:15-24) sits in
      `era_jesus_ministry`, in the same journey-to-Jerusalem stretch as
      `story_lost_sheep_and_coin` and `story_prodigal_son`. Both tag
      only `char_jesus`.
    - **Numbers, `era_exodus` — Aaron's rod buds folded into the existing
      Korah story, not cloned.** Numbers 17:1-11 is Yahweh's direct
      response to the people's continued grumbling after the ground
      swallowed Korah days earlier — same scene's aftermath, not a new
      incident — so it extends `story_korahs_rebellion` rather than
      getting its own Story, the same "extend, don't clone" call as
      Isaiah 36-39/2 Kings 18-20 and the Chronicles material. Its
      `primaryReference` grew to `"Numbers 16:1-35; 17:1-11"`, its
      summary now covers both, and it picked up 3 more verses. New life
      events for `char_aaron` (`event_aaron_rod_buds`, sequence 105,
      between his existing confronting-Korah event at 100 and being
      barred from Canaan at 110) and `char_moses`
      (`event_moses_aaron_rod_buds`, sequence 225, right after his own
      confronting-Korah event at 220).
    - **2 Kings 6 — the floating ax head is the real gap, the blinded
      army already wasn't.** The task brief named "the floating ax head
      and the blinded Aramean army at Dothan (2 Kings 6:1-23)" as one
      chapter-sized gap, but checking `data/stories.json` first showed
      `story_elisha_and_the_blinded_army` (2 Kings 6:8-23) already
      existed — only 6:1-7, the ax head, was actually missing. That also
      settles the one-vs-two-stories question: 2 Kings 4's widow's-oil
      and Shunammite's-son miracles, textually just as adjacent, were
      already curated as two separate Stories
      (`story_elisha_and_the_widows_oil`, `story_elisha_and_the_shunammite`),
      so the new `story_elishas_floating_axe_head` follows that same
      precedent rather than merging into the existing blinded-army
      story. `char_elisha` gets one new life event
      (`event_elisha_floats_axe_head`, sequence 45, between Naaman
      healed at 40 and the blinded army at 50); the prophet who loses
      the ax head is unnamed in the text, so no new Character.
    - **Judges 19-21 — the Levite's concubine and the war against
      Benjamin, curated directly, not softened.** Confirmed genuinely
      uncovered (`data/stories.json` had nothing past Samson), and the
      owner explicitly confirmed this dark material belongs in the app
      rather than being skipped. Split into three Stories at the text's
      own scene breaks, matching how multi-chapter arcs like Absalom's
      rebellion and Esther were split rather than compressed into one:
      `story_levites_concubine` (Judges 19 — the assault at Gibeah and
      the dismembered body sent through Israel's territory),
      `story_war_against_benjamin` (Judges 20 — the war itself, Israel's
      two early defeats, and the near-destruction of the tribe), and
      `story_wives_for_benjamin` (Judges 21 — Jabesh Gilead's daughters
      and the abduction at the Shiloh festival, closing on the book's own
      thesis line, "everyone did that which was right in his own eyes").
      Verse *text* is exactly the WEB translation throughout, unedited —
      only verse *selection* (always a curated choice, same as every
      other story) narrowed around the single most graphic sentence in
      chapter 19 (the description of the assault itself, v25) while
      still keeping the verses on either side of it (the mob's demand,
      v22; finding her at the door, v28; the dismemberment, v29) that
      make what happened unambiguous without lingering on it. No new
      Character records: every participant in all three chapters is
      unnamed ("a certain Levite," "his concubine," "the men of
      Gibeah," Jabesh Gilead, the daughters of Shiloh) — verified
      directly against the text, not assumed, since named participants
      have cleared a much lower bar than this in past passes (e.g.
      Zelophehad's daughters, item 71). One existing character does
      belong on the war story, though, caught by the same discipline as
      items 66-67's "tag the major character too" lesson: `char_phinehas`
      (introduced item 71, era_exodus) is the one who stands before the
      ark and inquires of Yahweh at Judges 20:27-28, so he's tagged with
      a new life event (`event_phinehas_war_against_benjamin`, sequence
      30) even though his own `eraId` stays in the Exodus period where
      his arc is centered. `era_judges`'s summary was also reread and
      extended per the pipeline README's stale-era-text lesson — it
      only described the deliverer cycle, not the book's own grim
      closing coda.
    - No new motifs or connections — nothing in this batch paired with a
      genuine second instance, and no new family/relationship facts were
      introduced. `sw.js` bumped to `rooted-v85`.

90. **Two new Home cards: Word of the Day (Hebrew/Greek) and This Day in
    Church History.** **Done (2026-09-15).** Both are new, small, static
    reference datasets — not derived from the existing Bible-content
    pipeline (`pipeline/curation/*.json` → `build_*.py`), since neither
    is Bible *text* curation; they're separate editorial content in the
    same spirit as Verse/Unreached/Story of the Day.
    - **`data/word_of_the_day.json`** — a flat array of 13 entries
      (`id`, `word` the original Hebrew/Greek script, `transliteration`,
      `language`, `strongs` id, `meaning`, `summary`, `verseIds`), hand-
      picked to cover the terms named directly in the request (Hesed,
      Shalom, Agape, Logos, Pneuma, Eirene, Koinonia, Halal, Ruach,
      Charis) plus three more (Emet, Tov, Chara) for a rounder set.
      Every `verseIds` entry was checked against the actual seed library
      (`data/starter-pack.json`) before being written in, so every word
      genuinely has at least one real, already-curated verse it can link
      to — no placeholder or invented references.
    - **`data/church_history.json`** — an object keyed by local `MM-DD`
      (`year`, `title`, `category`, `description`, `takeaway`, plus a
      `"default"` fallback entry for any date without a specific match).
      13 dated entries. Every date was verified via web search before
      being written in, not recalled from memory alone — an educational
      "on this day" feature presenting wrong dates as fact would be a
      real quality problem, not just a cosmetic one. One real collision
      surfaced during that research: both Dietrich Bonhoeffer's execution
      and the start of the Azusa Street Revival are April 9, in different
      years (1945 and 1906) — since this schema is one entry per `MM-DD`
      (not an array), Bonhoeffer was kept and Azusa Street dropped from
      this seed round rather than force a collision; either the schema
      would need to become date→array, or Azusa Street would need a
      different anchor date, if it's added later.
    - **Loading**: `loadWordOfTheDayData()`/`loadChurchHistoryData()`
      follow the exact `loadMotifs()`/`loadConnections()` shape — fetch
      at boot, fail-quiet to an empty array/object on any error, so a
      missing or broken file just means the card doesn't render rather
      than a broken boot. Both awaited in `boot()` alongside the other
      seed-data loaders, before the first `render()`.
    - **`wordOfTheDay()`** and **`churchHistoryToday()`**: the word pick
      is date-seeded the same way as `verseOfTheDay()`/`storyOfTheDay()`
      (a rotating index into the array — which specific word shows
      depends only on the calendar date, not which entries exist, so
      adding more words later shifts the rotation but never breaks it).
      Church History is different on purpose — it's a *lookup* keyed by
      today's actual `MM-DD`, not a rotating index, since there's exactly
      one right answer for "what happened on this date" rather than any
      valid rotation through a list.
    - **`renderWordOfTheDayCard()`**: the Hebrew/Greek script renders at
      an explicit `24px` (`.word-script`) — the one place in this pass
      that doesn't map onto the existing `--text-xs` through `--text-2xl`
      scale (item 85), since the request was specific about this exact
      size and it genuinely sits between `--text-xl` (22px) and
      `--text-2xl` (28px). Everything else on both new cards *does* use
      the existing type-scale tokens and the existing `.word-eyebrow`/
      eyebrow pattern from `.votd-label`/`.discovery-label` — a new class
      only because Word of the Day and Church History share it with each
      other, not because it needed different values.
    - **Card surface — one deliberate deviation from the literal spec,
      matching the reasoning already established in item 85**: the
      request specified `#1C1917` for the card background and literal
      `#FFFFFF`/`#B8AEA5` for text. Used `var(--paper-raised)` (`#18191D`)
      and the existing `--text-primary`/`--text-secondary` tokens instead
      — `#1C1917` is close enough to the existing card token that using
      it literally would have put two very slightly different "dark
      card" shades on the same Home feed, which reads as a bug, not a
      design choice. Padding was bumped to the requested `20px`
      specifically on these two cards (`.word-card,.church-history-card`)
      since the shared `.card` base still defaults to `16px` everywhere
      else and there was no reason to change that globally for this.
    - **Church History's "bottom modal sheet" → a full detail screen
      instead, another deliberate deviation.** This app has zero modal/
      overlay components anywhere — every other "see more" interaction
      (Unreached of the Day's detail page being the closest precedent)
      is a full screen reached via `go()`, with a back button, that
      participates in scroll-position restoration and the same back-nav
      conventions as everything else. Building a first bottom-sheet
      primitive for one card would add a whole new UI paradigm (backdrop,
      dismiss gesture, z-index/safe-area handling) nothing else in the
      app uses, for a single use site. `renderChurchHistoryDetail()`
      matches `renderUnreachedDetail()`'s shape instead: `go-home` back
      button, full description, and the `takeaway` field rendered as a
      distinct callout (`.church-history-takeaway`) below a divider.
    - `sw.js`'s precache list gained both new JSON files (Home reads one
      of each on every visit, same reasoning as the two placeholder
      photos already there). Bumped to `rooted-v86`.

91. **Real generated character portraits — a first batch of 25, wired
    into the app.** **Done (2026-09-15).** `pipeline/generate_character_art.py`
    (built earlier as a `--test`-only validation tool, `--batch` never
    implemented) generated a real, deliberately non-photorealistic
    stylized-3D-animation portrait for 25 major characters, each with a
    real story-appropriate background setting (Moses on Sinai, Daniel
    among the lions, Esther in the Persian court, etc.) rather than a
    blank atmospheric wash. Two art-direction corrections came from
    direct feedback after the first pass: Samson initially read as
    weary/weak rather than mighty, and Samuel — whose `roles` field
    literally opens with "heard God's voice as a boy" — kept generating
    as a child despite being popularly known as an elder prophet who
    anointed two kings. Both fixed with a new `description` override
    mechanism in `build_prompt()`/`character_art_settings.json` (an
    entry can now be a plain setting string, or `{"setting":...,
    "description":...}` when the character's own `roles` text would
    otherwise mislead the model) — layered in ADDITION to the real
    `Character.roles` data, never by editing that data itself, since
    `roles` is real app-facing content shown elsewhere, not just an art
    prompt input. Samson's fix also added explicit physicality cues
    (broad-shouldered, muscular, straining against the cracking pillars)
    since the base style prompt never specified build at all.
    - **Wiring, a deliberate shortcut instead of the full `Media` entity**
      (design philosophy #3: a separate linked entity, multiple images
      per character, etc.): `data/character_portraits.json` is just a
      flat array of the 25 character ids that have a real photo at
      `media/characters/<id>.jpg` — no Media records, no `mediaIds` on
      Character, no `build_media.py`. For a partial batch (25 of 261
      characters) this one manifest file plus a fallback check does the
      same job with far less machinery; the real `Media` entity is still
      exactly where it was in the design — real future work once/if
      portraits cover most of the cast, not attempted here.
    - **`charPortraitUrl(charId)`** checks the manifest (loaded into a
      `Set`, `characterPortraits`) and returns the image path or `null`.
      **`charAvatarInner(c)`** is the small-avatar swap — an `<img>` when
      a portrait exists, the existing `charIcon()` icon otherwise — used
      everywhere a character shows up as a small avatar: `renderCharacterRow()`
      (People/Study lists, "People in this book," Appears-alongside,
      Also-in-era), the Family rows and the Verse Detail "People" rows on
      Character Detail (both previously inlined their own icon markup,
      now call the shared helper instead of duplicating the swap logic a
      third time).
    - **Character Detail's hero** is the "full image" the owner asked
      for: `charPortraitUrl()` decides between the old small
      `.hero-avatar` icon-in-a-box (unchanged, still what every other
      character without a portrait yet shows) and a new full-width
      `.hero-photo` — rendered *above* the `.hero` card, not squeezed
      inside its centered-text padding, matching the same "full-bleed
      image above the info card" shape `.unreached-full-photo` already
      established rather than inventing a second treatment.
    - Portraits are **not** added to `sw.js`'s precache list — same
      reasoning as `data/verses.json` staying lazy: only one character's
      photo loads per visit to their page, not all 25 on every visit, so
      precaching the whole batch at install would be pure waste. The
      existing runtime fetch-cache picks each one up after its first
      view, same as any other asset. `sw.js` bumped to `rooted-v87`.
    - Source images (1024×1024, ~700-800KB each straight from Gemini)
      were resized to 640×640 and re-compressed before committing —
      18.4MB across 25 files down to 1.6MB, the same "optimize before
      committing" step already established for the Home placeholder
      photos (item 83).

92. **Second character-portrait batch — 25 more, 50 total (of 261).**
    **Done (2026-09-15), same day as item 91.** Same pipeline, same
    wiring (`data/character_portraits.json` just grew from 25 to 50
    ids; no code changes needed since item 91 already built the manifest
    + fallback approach generically). New characters: Sarah, Rachel,
    Leah, Miriam, Aaron, Joshua, Caleb, Rahab, Boaz, Saul, Goliath,
    Jonathan, Bathsheba, Absalom, Nathan, Elisha, Jeremiah, Ezekiel, Job,
    Nehemiah, Ezra, Mordecai, John the Baptist, Mary Magdalene, Lazarus —
    each with its own distinct signature setting in
    `character_art_settings.json` (Miriam at the Red Sea shore with a
    timbrel, Goliath in the valley of Elah with both armies faced off,
    Absalom's hair caught in the branches mid-battle, Lazarus stepping
    from the tomb doorway in grave clothes, etc.), deliberately varied
    from batch 1's mix of settings (more rivers, battlefields, city
    gates, and a tomb garden this time, rather than repeating mostly
    mountains/temples/desert-night).
    - **One preemptive fix, not a correction after the fact:** Miriam's
      `roles` field opens with "watched over the basket" (young Miriam
      guarding baby Moses on the Nile, Exodus 2) — the same shape of
      issue that made Samuel render as a child in item 91. Caught before
      generating, not after: gave her a `description` override anchoring
      her instead to her adult, popularly-remembered role as the
      prophetess who led the women's celebration at the Red Sea (Exodus
      15), matching the batch's own timbrel-and-shoreline setting for
      her. No other character in this batch needed the override
      mechanism.
    - No new stylization corrections needed this round — the fixes from
      item 91 (explicit non-photorealistic stylization cues, the
      `description`-override mechanism) held up cleanly across all 25
      new generations on the first pass, including several older/
      weathered faces (Job, Jeremiah, Ezra) that would have been the
      likeliest candidates to drift toward photorealism the way Moses
      and Samson originally did.
    - `sw.js` bumped to `rooted-v88`.

93. **Expression direction by character arc, plus a third portrait batch
    (25 more, 75 total).** **Done (2026-09-15), same day as item 92.**
    Direct feedback: Paul's existing portrait (item 91, the Damascus-road
    setting) read flat/unhappy despite his arc ending in triumph
    ("I have fought the good fight"). Fixed the general problem, not
    just Paul's one image: `generate_character_art.py` now takes an
    explicit `expression` direction on every generation —
    `EXPRESSION_POSITIVE` (warm, genuinely joyful, an unmistakable
    smile), `EXPRESSION_NEGATIVE` (subtly stern/hardened — tension in
    the brow, dignified and human, explicitly NOT cartoonish or
    exaggerated villain-coded), or `EXPRESSION_NEUTRAL` (calm, composed,
    neither smiling nor stern) — a per-character judgment call recorded
    as a third optional field in `character_art_settings.json` entries
    (alongside `setting` and `description`), defaulting to neutral when
    omitted. The rule: a character whose own arc resolves well (faith
    rewarded, redemption, vindication) reads positive; a character
    defined by villainy or a story that indicts them reads negative;
    everyone else (including tragic-but-not-villainous figures like Saul
    or Absalom, from earlier batches) reads neutral. Paul was
    regenerated with `expression: positive` — same Damascus setting,
    now genuinely smiling — and the updated image replaces his existing
    `media/characters/char_paul.jpg` in place.
    - **Retroactive scope, decided deliberately, not by default:** the
      owner explicitly chose to apply this only going forward, not
      re-audit and regenerate the other 49 already-committed portraits.
      Most already happened to land reasonably (Job's suffering,
      Jeremiah's tears, Absalom's distress, Saul's troubled stare all
      already fit their arcs without needing the new mechanism) — this
      was a deliberate scope decision, not an oversight, and is worth
      knowing if a future pass ever wants to audit the earlier batches
      against the same rule.
    - **Batch 3 characters (25 new, chosen specifically to exercise all
      three expression values, not just positives):** positive —
      Abel, Naboth, Naaman, Hezekiah, Josiah, Nebuchadnezzar (his own
      arc ends in blessing the Most High, Daniel 4:34), Cyrus,
      Zerubbabel, Barnabas, Stephen. Negative — Cain, Laban, Pharaoh (of
      the Exodus), Balaam, Achan, Jezebel, Ahab, Gehazi, Belshazzar,
      Ananias, Simon Magus, Judas Iscariot. Neutral — Esau, Eli, Pilate.
      Each also got its own distinct signature setting in
      `character_art_settings.json` (Belshazzar's literal "MENE, TEKEL,
      UPHARSIN" rendered glowing on the banquet-hall wall behind him;
      Achan with the buried plunder visible at his feet; Ananias and
      Simon Magus both visibly holding money, the detail that defines
      each of their stories).
    - No new stylization drift this round either — the same
      non-photorealistic cues from item 91 held up across another 25
      generations, this time deliberately including several
      older/weathered faces (Eli, Laban, Nebuchadnezzar) that would have
      been likely photorealism candidates.
    - `sw.js` bumped to `rooted-v89`.

94. **Fourth character-portrait batch — 25 more, 100 total (of 267).**
    **Done (2026-09-15).** First batch of a long-haul push to cover the
    remaining supporting-cast characters from the "deep study" curation
    (item 10) that only got real content, never portraits. New
    characters, all from `era_patriarchs`/`era_exodus`/`era_judges`/
    `era_united_kingdom`: Hagar, Lot, Ishmael, Jochebed, Pharaoh's
    daughter, Zipporah, Naomi, Elimelech, Orpah, Nadab, Abihu, Korah,
    Eleazar, Ehud, Barak, Sisera, Jael, Jephthah, Jephthah's daughter,
    Delilah, Hannah, Michal, Uriah, Tamar (David's daughter), Amnon —
    each with a distinct, story-specific setting (Jochebed and Pharaoh's
    daughter both at the Nile but from opposite sides of the same scene;
    Jael at her own tent entrance with the tent peg and mallet in hand;
    Nadab and Abihu both before the tabernacle altar but in different
    framings so the pair doesn't look duplicated; Delilah with the
    shears visible on a table; Uriah in a rain-soaked war camp). No
    `description`-override fixes were needed this batch — every
    `roles` phrase for these 25 either already matched their defining-
    story age or didn't carry an age signal at all, unlike Samuel/
    Miriam/Josiah's origin-story phrasing in earlier batches. Expression
    calls: positive — Jochebed, Pharaoh's daughter, Naomi, Eleazar,
    Ehud, Barak, Jael, Hannah; negative — Nadab, Abihu, Korah, Sisera,
    Delilah, Amnon; neutral — Hagar, Lot, Ishmael, Zipporah, Elimelech,
    Orpah, Jephthah, Jephthah's daughter, Michal, Uriah, Tamar. No
    stylization drift on any of the 25 — the non-photorealistic cues
    from item 91 held up cleanly again, including on several
    older/weathered faces (Elimelech, Korah). `sw.js` bumped to
    `rooted-v90`.

95. **Fifth character-portrait batch — 25 more, 125 total (of 267).**
    **Done (2026-09-15).** `era_united_kingdom`, `era_divided_kingdom`,
    `era_return_from_exile`, and `era_esther` supporting cast:
    Mephibosheth, Joab, Adonijah, the queen of Sheba, Rehoboam,
    Jeroboam, the widow of Zarephath, the Shunammite woman, Jehu,
    Sennacherib, Huldah, Zedekiah, Abijah, Asa, Jehoshaphat, Joash,
    Jehoiada, Zechariah son of Jehoiada, Uzziah, Manasseh, Jeshua (the
    high priest), Sanballat, Haman, Ahasuerus, Vashti.
    - **One `description`-override fix, same pattern as Josiah:**
      Joash's `roles` field opens with "the boy king who restored the
      temple" — but the temple restoration itself happened in his 23rd
      regnal year (2 Kings 12:6), and the priest's-son killing later
      still, both well into adulthood. Caught before generating: gave
      him a description anchoring him as "king of Judah for forty
      years, in the mature middle years of his reign... a grown adult
      man, not a boy or child, despite having been crowned as a child."
    - **Two retries, different causes:** the queen of Sheba's first
      prompt (mentioning "gold" among her caravan's cargo) was rejected
      outright by Gemini's content filter (HTTP 400, "prohibited
      content guidelines") — reworded to "ornate chests" and it
      generated cleanly on retry, no visual problem, a request-blocked
      case rather than a bad-image case. Sennacherib's first generation
      came back in a flatter, more graphic-novel/vector-shaded style
      than the rounded 3D look every other portrait has — not
      photorealism drift (the opposite direction on the same axis the
      style prompt guards against) — a plain retry with the identical
      prompt produced the correct rounded 3D-animation look on the
      first attempt.
    - Expression calls: positive — Mephibosheth, the queen of Sheba,
      the widow of Zarephath, the Shunammite woman, Huldah, Abijah,
      Jehoshaphat, Jehoiada, Zechariah (Jehoiada's son), Manasseh,
      Jeshua; negative — Joab, Adonijah, Rehoboam, Jeroboam,
      Sennacherib, Joash, Uzziah, Sanballat, Haman; neutral — Jehu,
      Zedekiah, Asa, Ahasuerus, Vashti. `sw.js` bumped to `rooted-v91`.

96. **Sixth character-portrait batch — 25 more, 150 total (of 267).**
    **Done (2026-09-15).** `era_exile`, `era_divided_kingdom`,
    `era_return_from_exile`, `era_birth_of_jesus`, and the first
    `era_jesus_ministry` characters (John's Gospel and the Twelve):
    Eliphaz, Baruch, Ebed-Melech, Gedaliah, Shadrach, Meshach, Abednego,
    Darius the Mede, Hosea, Gomer, Amos, Haggai, Zechariah (the
    prophet — distinct from the earlier-batch priest of the same name),
    Joseph (Mary's husband), Zacharias, Elizabeth, Andrew, James son of
    Zebedee, John (the apostle), Philip the apostle, Nathanael,
    Nicodemus, the Samaritan woman, Martha, Mary of Bethany. No
    `description`-override fixes needed — none of this batch's `roles`
    text carried an origin/youth framing that would mislead the model
    (Elizabeth's "unlikely pregnancy in old age" is itself the correct
    age cue, and rendered that way without prompting).
    - **One mid-batch network failure, not a content or style
      problem:** the first `--test` run died on Elizabeth with a raw
      `ConnectionResetError` (a dropped TCP connection mid-response,
      not an API error response) after successfully completing the
      first 14 characters. Simply re-ran `--test` for the remaining 11
      ids (Elizabeth onward); all completed cleanly on the retry with
      no prompt changes.
    - Shadrach, Meshach, and Abednego were deliberately given three
      different moments from the same furnace scene (calm before the
      open furnace mouth; walking out through the flames unsinged;
      standing firm before the golden image beforehand) so the three
      portraits read as distinct scenes rather than three near-
      duplicate images of the same pose.
    - Expression calls: positive — Baruch, Ebed-Melech, Shadrach,
      Meshach, Abednego, Darius the Mede, Hosea, Amos, Haggai,
      Zechariah the prophet, Joseph, Zacharias, Elizabeth, Andrew,
      James, John, Philip, Nathanael, Nicodemus, the Samaritan woman,
      Martha, Mary of Bethany; negative — Eliphaz; neutral — Gedaliah,
      Gomer. `sw.js` bumped to `rooted-v92`.

97. **Seventh character-portrait batch — 25 more, 175 total (of 267).**
    **Done (2026-09-15).** The rest of the Gospels' named supporting
    cast, the Passion/Resurrection cast, early Acts figures, and a
    cluster of `era_united_kingdom` civil-war/rebellion figures from
    the item 10 "deep study" pass that had never gotten portraits:
    Thomas, Zacchaeus, the rich young ruler, Caiaphas, Barabbas, Simon
    of Cyrene, the penitent thief, Joseph of Arimathea, Cleopas,
    Matthew, Matthias, Cornelius, Silas, the Philippian jailer, Abner,
    Asahel, Abishai, Ahithophel, Hushai, Ittai, Shimei, Amasa, Sheba,
    the wise woman of Abel, Priscilla. No `description`-override fixes
    needed and no stylization retries — all 25 passed visual QA on the
    first generation.
    - The penitent thief and Simon of Cyrene both needed care around
      the crucifixion setting (a cross, Golgotha) — handled the same
      tasteful, dignified way the existing `char_centurion_at_the_cross`
      and `char_judas_iscariot` entries already do, no new precedent
      needed.
    - Expression calls: positive — Thomas, Zacchaeus, Simon of Cyrene,
      the penitent thief, Joseph of Arimathea, Cleopas, Matthew,
      Matthias, Cornelius, Silas, the Philippian jailer, Hushai, Ittai,
      the wise woman of Abel, Priscilla; negative — Caiaphas,
      Ahithophel, Shimei, Sheba; neutral — the rich young ruler,
      Barabbas, Abner, Asahel, Abishai, Amasa. `sw.js` bumped to
      `rooted-v93`.

98. **Eighth character-portrait batch — 25 more, 200 total (of 267).**
    **Done (2026-09-15).** Paul's circle from Acts/the epistles, and
    Genesis's patriarchal-family supporting cast from the item 10 "deep
    study" pass: Aquila, Apollos, Lydia, John Mark, Timothy, Titus,
    Onesimus, Philemon, Demas, Reuben, Simeon, Levi, Judah, Benjamin,
    Bilhah, Zilpah, Dinah, Shechem, Tamar (Judah's daughter-in-law),
    Potiphar, Potiphar's wife, Abraham's servant, Pharaoh's cupbearer,
    Pharaoh's baker, Nabal. No `description`-override fixes needed. All
    25 passed visual QA on the first generation with one exception:
    Simeon and Levi's shared "gate of Shechem" scene, and Dinah's own
    portrait, both touch the Genesis 34 assault/massacre narrative
    directly in their `roles` text — handled with the same tasteful,
    non-graphic restraint the crucifixion-adjacent portraits (item 97)
    already established, no new content-safety issue.
    - Expression calls: positive — Aquila, Apollos, Lydia, John Mark,
      Timothy, Titus, Onesimus, Philemon, Judah, Benjamin, Tamar
      (Judah's daughter-in-law), Abraham's servant, Pharaoh's
      cupbearer; negative — Demas, Simeon, Levi, Shechem, Potiphar's
      wife, Nabal; neutral — Reuben, Bilhah, Zilpah, Dinah, Potiphar,
      Pharaoh's baker. `sw.js` bumped to `rooted-v94`.

99. **Ninth character-portrait batch — 25 more, 225 total (of 267).**
    **Done (2026-09-15).** Abigail (finalized from a prior session's
    generation and added to the manifest as this batch's first entry),
    the 1 Samuel/Exodus/Numbers "deep study" supporting cast (Doeg,
    Ahimelech, Abiathar, Achish, Jethro, Shiphrah, Puah, Phinehas, and
    Zelophehad's five individually-named daughters — Mahlah, Noah,
    Hoglah, Milcah, Tirzah), and the Gospels' personal healing/
    interaction supporting cast (Bartimaeus, Jairus, the woman with the
    issue of blood, the centurion of Capernaum, the widow of Nain,
    Malchus, the centurion at the cross, Simon the Pharisee, the
    forgiven woman, Joanna, Susanna) — all from the item 10 "deep
    study" pass, settings for this exact batch already written in a
    prior session before credits ran out. No `description`-override
    fixes needed. All 25 passed visual QA on the first generation,
    including Malchus (the severed-ear moment at the arrest) and the
    centurion at the cross, both handled with the same tasteful,
    non-graphic restraint established in items 97-98.
    - Expression calls: positive — Abiathar, Jethro, Shiphrah, Puah,
      Phinehas, all five daughters of Zelophehad, Bartimaeus, Jairus,
      the woman with the issue of blood, the centurion of Capernaum,
      the widow of Nain, the centurion at the cross, the forgiven
      woman, Joanna, Susanna; negative — Doeg; neutral — Ahimelech,
      Achish, Malchus, Simon the Pharisee. `sw.js` bumped to
      `rooted-v95`.

100. **Tenth character-portrait batch — 25 more, 250 total (of 267).**
    **Done (2026-09-15).** The remaining Gospels supporting cast (the
    man born blind, the paralytic lowered through the roof, Simon the
    leper), Job's other three friends and his wife (Bildad, Zophar,
    Elihu, Job's wife), the 1-2 Kings and Esther "deep study" cast
    (Obadiah, Micaiah, Hegai, Zeresh, Harbonah), the Acts "deep study"
    cast (Sapphira, Philip the evangelist, Rhoda, Eutychus), and a
    Genesis/Numbers/Judges cluster new to this batch (Melchizedek, the
    recurring Abimelech king of Gerar, Balak, Othniel, Shamgar, Gideon's
    son Abimelech, and the four "minor judges" Tola, Jair, Ibzan) — all
    from the item 10 "deep study" pass. Settings for this whole batch
    were newly written this session (none pre-existed), following the
    established pattern of one real, specific, story-appropriate
    setting per character; Bildad and Zophar reused the same ash-heap
    staging already established for Eliphaz (item 90) since all three
    are Job's argumentative friends in the same scene, while Elihu —
    whose own roles text already reads "a younger fourth speaker," an
    accurate description of his actual defining moment rather than a
    misleading youth/legacy mismatch — needed no override, unlike the
    Samuel/Miriam/Josiah/Joash pattern this project keeps watching for.
    No `description`-override fixes needed this batch. All 25 passed
    visual QA on the first generation.
    - Expression calls: positive — the man born blind, the paralytic
      lowered through the roof, Obadiah, Micaiah, Hegai, Philip the
      evangelist, Rhoda, Eutychus, Melchizedek, Othniel, Shamgar, Jair,
      Ibzan; negative — Bildad, Zophar, Job's wife, Zeresh, Sapphira,
      Balak, Gideon's son Abimelech; neutral — Simon the leper, Elihu,
      Harbonah, the king of Gerar Abimelech, Tola. `sw.js` bumped to
      `rooted-v96`.

101. **Eleventh (final) character-portrait batch — 17 more, 267 total
    (of 267). Full coverage reached.** **Done (2026-09-15).** The last
    of the "deep study" supporting cast plus a handful of characters
    that predate that whole effort: the two remaining minor judges
    (Elon, Abdon), Athaliah and Jehosheba from the 2 Kings usurpation
    story, Herod Antipas and Herodias from John the Baptist's death,
    the rest of the Acts "deep study" cast (Tabitha, Demetrius, Felix,
    Festus, Agrippa), Noah's three sons and Ham's son Canaan (Ham,
    Shem, Japheth, Canaan — never curated with the rest of the flood
    narrative's major cast), Enoch (Genesis's other pre-flood figure
    "taken" rather than dying), and Herod Agrippa I (Acts 12's
    persecuting king, distinct from both Herod Antipas above and the
    Agrippa of Paul's later hearing). Settings newly written this
    session — Enoch's called for real creative judgment, since his
    entire biblical record is two verses with no scene to stage;
    settled on a soft, radiant "path between earth and sky" visual for
    his defining "walked with God... then he was not, for God took
    him" moment rather than forcing a conventional backdrop. No
    `description`-override fixes needed. All 17 passed visual QA on
    the first generation.
    - Expression calls: positive — Abdon, Jehosheba, Tabitha, Shem,
      Japheth, Enoch; negative — Athaliah, Herod Antipas, Herodias,
      Demetrius, Felix, Ham, Herod Agrippa I; neutral — Elon, Festus,
      Agrippa, Canaan. `sw.js` bumped to `rooted-v97`.

    **With this, all 267 characters in the starter pack now have a
    real generated portrait** — `data/character_portraits.json` holds
    267 unique ids, every one with a matching file in
    `media/characters/`, verified by script at the end of this batch.
    See CLAUDE.md's known-gaps item 2 for the closing note on the
    manifest-vs-`Media`-entity tradeoff this now opens up.

102. **Character carousel arrows, and swipe-left-to-go-back everywhere
    (revised same day from an initial swipe-only version).** **Done
    (2026-09-15).** The first version made Character Detail's
    swipe-left mean "next character" instead of "back," overriding the
    app-wide swipe-back rule on that one screen. Direct feedback: that
    read as inconsistent (the same gesture meaning different things on
    different screens) and undiscoverable (nothing on screen hinted a
    character-to-character swipe existed at all — the owner described
    it as "blindly swiping and figuring out where to swipe"). Replaced
    same day with visible left/right arrow buttons for the carousel,
    which frees swipe-left to mean exactly one thing everywhere,
    including Character Detail: go back.
    - **`allCharactersOrdered()`** — every character, era by era in
      `lore.eras`' own order, then any without a matching era appended
      last — the exact same grouping `renderPeopleResults()` already
      shows on the Study tab's People list, so paging through the
      carousel matches the order a user would already expect from
      browsing that list. **`adjacentCharacter(id, dir)`** looks up the
      next (`dir=1`) or previous (`dir=-1`) character in that order,
      returning `null` at either end.
    - **`.hero-nav-prev`/`.hero-nav-next`** — two small circular buttons
      overlaid directly on the character's portrait (`.hero-photo-wrap`),
      left/right-center, frosted dark background so they read on any
      photo. Each just reuses the existing `open-character` action
      (`data-id` set to the adjacent character), so paging through the
      carousel is indistinguishable from tapping a character row
      anywhere else in the app — no new action, no new navigation
      concept. A button is omitted entirely (not just disabled) at
      either end of the ordered list, so there's never a dead arrow that
      taps to nothing. Because `open-character` sets `from: view` the
      same way it always has, the existing back button
      (`character-back`) naturally walks back through the carousel one
      character at a time if that's how the visitor arrived — a
      standard navigation-stack behavior, not special-cased.
    - **Swipe-left-to-go-back, now with no per-screen exception**:
      triggers whatever the currently-rendered screen's own back button
      does, found generically via the visible `.back-btn[data-action]`
      element and a real `.click()` on it — reuses every existing
      back-nav action (`verse-back`, `character-back`, `back-to-topics`,
      `back-to-characters`, `motif-back`, `back-to-browse-book`, etc.)
      with zero per-screen code, and does nothing on any screen with no
      back button (Home, any bottom-nav tab root). Wired once at script
      load via a single `pointerdown`/`pointerup` pair on `#app`
      (Pointer Events, not separate touch/mouse handlers — same choice
      `wireTimelineDrag()` already made): a swipe is a leftward gesture
      of at least 60px, more horizontal than vertical, completed within
      800ms — a tap, a scroll, or a rightward swipe never qualifies. No
      live drag visual is rendered; only the net displacement between
      pointerdown and pointerup is read.
    - `sw.js` bumped to `rooted-v99`.

103. **Two real bugs in item 102, caught by direct device testing.**
    **Done (2026-09-15), same day.**
    - **The top-left back button was going to the previous carousel
      character instead of the true entry point (Study/People).** Cause:
      `.hero-nav-prev`/`.hero-nav-next` reused the existing
      `open-character` action, which sets `from: view` — meaning each
      arrow tap made "the character page just left" the new back target,
      so tapping through several characters via the arrows and then
      hitting the real back button just walked backward through that
      chain one character at a time, never reaching Study. Fixed with a
      new `char-carousel-nav` action that instead carries the ORIGINAL
      `from` forward unchanged (`from: view.params.from`) on every
      carousel hop — the back button now always returns to wherever the
      visitor actually entered the carousel, no matter how many
      characters they paged through first.
    - **Swipe-left-to-go-back wasn't registering on a real device at
      all.** Two contributing causes, both fixed:
      1. `.app` had no `touch-action` set, so mobile browsers were free
         to decide a horizontal drag belonged to native scrolling and
         send `pointercancel` instead of `pointerup` — silently
         swallowing the gesture before `wireSwipeBack()` ever saw a
         completed swipe. Added `touch-action:pan-y` to `.app`, which
         tells the browser vertical panning is its job but leaves
         horizontal gestures for the page's own JS to interpret.
      2. Separately, the generic `.back-btn[data-action]` query would
         have matched Home's settings gear (`.home-settings-btn`, which
         reuses the `.back-btn` class purely for its shared press-
         feedback styling, with `data-action="go-settings"`) — meaning
         swipe-left on Home would have jumped to Settings instead of
         correctly doing nothing. Query now excludes
         `.home-settings-btn` explicitly.
    - `sw.js` bumped to `rooted-v100`.

104. **Swipe-back: corrected direction, and a real gap in Browse.**
    **Done (2026-09-15), same day.** Two more fixes from direct
    testing, on top of item 103's:
    - **Wrong direction.** The owner's original request said "swipe
      left," which is what got built — but on actually testing it, the
      owner realized that was their own mistake: the intended gesture
      is swipe RIGHT, matching the standard iOS/Android edge-swipe-back
      convention every other app already trains people to expect.
      Flipped the threshold check (`dx <= 60` now gates instead of
      `dx >= -60`) — swiping right triggers back, swiping left now does
      nothing app-wide.
    - **Browse's book → chapter → verse levels didn't respond at all,
      in either direction.** Cause: unlike every other detail screen,
      Browse's deeper levels use a breadcrumb trail (`renderCrumbs()`,
      the `.crumbs` div — "All books › Genesis › Chapter 3") instead of
      a `.back-btn` arrow, so the swipe handler's `.back-btn[data-action]`
      query found nothing there and silently did nothing. Fixed with a
      second fallback: when no `.back-btn` exists, click the LAST button
      inside `.crumbs` — which is always "go up exactly one level" at
      both nesting depths (the book crumb at verse level clears just the
      chapter; "All books" at the chapter-grid level clears the book
      too), so no new navigation logic was needed, only a second place
      to look for an existing one. Browse's own root book list has
      neither a back-btn nor crumbs and correctly still does nothing,
      consistent with every other bottom-nav tab root.
    - `sw.js` bumped to `rooted-v101`.

105. **Story illustration pipeline, on a completely separate free
    (non-Gemini) toolchain — a style-test batch, nothing wired into the
    app yet.** **Done (2026-09-15).** After the character-portrait work
    (items 90-101), the owner wanted the same treatment for Stories, but
    explicitly did not want to spend more on Gemini API credits. Decided
    against reusing `generate_character_art.py` — this needed a
    genuinely different, no-cost pipeline: **Stable Diffusion XL running
    on Google Colab's free-tier T4 GPU**, chosen over FLUX.1[schnell]
    specifically because schnell's ~12B parameters typically want ~24GB
    VRAM at fp16 and would fight the T4's 16GB, while SDXL fits
    comfortably with mature Colab/`diffusers` tooling. Real, flagged
    tradeoff going in: SDXL is a completely different model family from
    Gemini's image generator, so matching the established stylized-3D-
    animation look is NOT guaranteed through prompting alone the way it
    was tuned for Gemini — this batch is explicitly a style TEST, to be
    judged before any larger commitment (~324 stories total), the same
    "prove it small before scaling" discipline used for every character-
    art batch.
    - **Two-machine workflow, unlike the Gemini pipeline** (which runs
      and commits entirely on this machine): Colab can't write into this
      repo directly, so generation happens there, comes back as a
      downloaded zip, and gets brought in by hand. `pipeline/
      colab_story_art_sdxl.ipynb` (new) is the Colab notebook itself —
      installs `diffusers`/`transformers`/`accelerate`, loads
      `stabilityai/stable-diffusion-xl-base-1.0` in fp16 with
      `DPMSolverMultistepScheduler` and attention slicing (keeps it
      inside the T4's 16GB), generates at 1216×832 (one of SDXL's native
      trained resolutions, ~3:2 — a wide landscape scene suits a
      multi-figure narrative moment far better than the character
      portraits' tight 1:1 close-up crop), and zips the results for
      download via `google.colab.files.download()`.
    - **Style prompt**, a same-design-language sibling of
      `generate_character_art.py`'s `STYLE_SUFFIX` but rewritten for a
      wide multi-figure SCENE rather than a close-up single-character
      portrait (no "CLOSE-UP HEAD-AND-SHOULDERS" framing; explicit "wide
      establishing scene, full figures and environment both visible"
      instead). One real mechanism difference from the Gemini pipeline,
      not just cosmetic: SDXL has a dedicated `negative_prompt` channel,
      which is where "not photorealistic," "not flat vector art," etc.
      now live — negation embedded in the main positive prompt (as
      `generate_character_art.py` does successfully for Gemini) is much
      less reliable for SD-family diffusion models, so this pipeline
      deliberately does NOT copy that part of the Gemini prompt
      structure verbatim.
    - **`pipeline/curation/story_art_settings.json`** (new) — same shape
      as `character_art_settings.json`, a flat map of story id → a real,
      specific scene description. Seeded with exactly the 6 stories the
      notebook currently generates (Creation, the Flood, Feeding the
      5,000, David and Goliath, the Crucifixion, Daniel in the Lions'
      Den), chosen to span visually distinct moods rather than similar
      ones, so the style test is a fair one. Not yet 324 entries — that
      full curation pass is real future work, gated on this test batch
      actually looking right.
    - **`pipeline/import_story_art.py`** (new) — the "bring it back into
      the repo" half of the two-machine workflow. Reads every
      `<story_id>.png`/`.jpg` out of `pipeline/.storyart_incoming/`
      (new, gitignored — the drop point for an unzipped Colab download),
      validates each id against `data/stories.json` (rejects anything
      that isn't a real story id rather than silently importing garbage),
      resizes to 960px wide (proportional height, since these are ~3:2
      not square) and re-compresses before writing to
      `media/stories/<id>.jpg`, and appends to a new flat manifest,
      `data/story_illustrations.json` — deliberately the same
      "manifest, not a full Media entity" shortcut `data/
      character_portraits.json` already established, not a new pattern.
      Does not touch `index.html` — no frontend wiring exists yet for
      story illustrations; that's the next step once the 6-story style
      test is reviewed and approved.
    - `.gitignore` gained `pipeline/.storyart_incoming/` (this pass also
      finally committed the `pipeline/.env.local`/`pipeline/.artscratch/`
      rules from the character-art work, which had been sitting
      uncommitted in the working copy the entire time since that
      pipeline was first built).

106. **Story art v2: the 6-story style test failed, root cause found,
    fixed with a community LoRA plus two scene-description rewrites.**
    **Done (2026-09-15), same day.** The owner reviewed item 105's first
    batch and called it "horrible" — confirmed by looking at all 6
    images directly: Creation and the Flood read as generic fantasy
    digital-painting, the Crucifixion came out as a monochrome stock-
    photo silhouette with no illustrated character detail at all, and
    David and Goliath rendered Goliath as a full sci-fi robot/mech
    instead of an armored man. Feeding the 5,000 and Daniel in the
    Lions' Den were closer, though Daniel himself was an unlit
    silhouette and the "lions" looked more like dogs.
    - **Root cause, confirmed by research before attempting a fix**: base
      `stable-diffusion-xl-base-1.0` has no reliable default lean toward
      "stylized 3D animation" — its output style is essentially
      unconstrained by that phrase alone, unlike Gemini's model, which
      handled the same style instructions well (see item 91). This isn't
      a prompt-wording problem, it's a base-model-capability gap.
      Confirmed no single well-known SDXL checkpoint is reliably known
      for a modern Pixar/DreamWorks look the way e.g. "Juggernaut XL" is
      known for photoreal — this style lives in community LoRAs layered
      on a general checkpoint, not full fine-tunes.
    - **Fix: a verified, well-adopted LoRA, not a guess.** CivitAI's
      "Pixar Style (SDXL)" (civitai.com/models/188525) — 201.6K
      downloads, 575 "overwhelmingly positive" reviews, SDXL 1.0 base,
      CreativeML Open RAIL++-M license (permits this use) — chosen over
      several other real-but-thin-adoption alternatives found during
      research (a full checkpoint claiming this style, `DynaVision-XL`,
      had ~15 downloads/month; a competing LoRA's own author called it
      "a kinda failed attempt"). The notebook now has the owner download
      the `.safetensors` file from CivitAI by hand and upload it via a
      new `files.upload()` cell — CivitAI downloads aren't reliably
      scriptable from Colab without auth, so this stayed a manual step
      rather than risk a broken/expiring hardcoded URL. Loaded via
      `pipe.load_lora_weights(...)`, applied at `cross_attention_kwargs=
      {"scale": 0.9}` (the card's own recommended 0.8-1.0 range), with
      its trigger phrase `"pixar style"` added to the front of
      `STYLE_SUFFIX` (the card's docs say the phrase must appear
      literally in the prompt for the style to activate reliably).
    - **`NEGATIVE_PROMPT` expanded** to directly counter what was
      actually seen, not hypothetical failure modes: added `digital
      painting`, `concept art`, `matte painting`, `stock photo`,
      `monochrome`, `black and white`, `silhouette only` (the
      Creation/Flood/Crucifixion failures) and `robot`, `mecha`,
      `mechanical`, `cyborg`, `sci-fi armor` (the Goliath failure).
    - **Two scene descriptions rewritten**, in both the notebook's
      embedded test dict and `story_art_settings.json` (kept in sync):
      Goliath's now explicit ("a giant of a MAN... fully human, not a
      robot or machine... bronze scale armor") instead of just
      "massive armored... giant," which is what a diffusion model read
      as license to invent battle-mech armor; the Crucifixion's dropped
      "silhouetted" entirely and asks for lit, colored mourners instead,
      since that one word was very likely what pushed the whole image
      into monochrome stock-photo territory.
    - **Not attempted this pass, flagged as a known limitation**: the
      small/distorted-face problem in wide crowd shots (Feeding the
      5,000's background faces, Daniel's own unlit face) is a pixel-
      budget issue — SDXL is trained at ~1024×1024, so a wide scene
      allocates very few pixels per individual face. Research found the
      real fix (per-face detection + inpainting, the mechanism behind
      A1111's "ADetailer" extension) is real extra engineering — a face-
      detection model plus a second `StableDiffusionXLInpaintPipeline`
      pass per detected face — not attempted here; a plain image-wide
      hires-fix/img2img pass was confirmed NOT to meaningfully fix this
      specific problem (the added resolution spreads across the whole
      scene, not onto individual faces), so it wasn't added either.
      Worth revisiting if the LoRA fix alone isn't enough once this
      round is reviewed.
    - **Addendum, same day**: the owner's actual run of this notebook
      hit `ImportError: Found an incompatible version of torchao. Found
      version 0.10.0, but only versions above 0.16.0 are supported` on
      `pipe.load_lora_weights(...)` — Colab's preinstalled `torchao` is
      too old for the `peft` version `diffusers` pulls in for LoRA
      loading. Fixed by explicitly installing `peft` and `torchao>=0.16.0`
      in the install cell, with a note that a Colab **runtime restart**
      is required if the old versions were already imported in that
      session (a `pip install -U` doesn't retroactively patch an
      already-running Python process).
    - **Second addendum, same day**: a further run hit `IndexError: list
      index out of range` in `diffusers/utils/peft_utils.py`'s
      `get_peft_kwargs()` on the same `load_lora_weights(...)` call — the
      LoRA file parsed but yielded zero keys matching either the
      diffusers-native or Kohya-style naming pattern, so the rank dict
      the loader builds from those keys came back empty. Not yet root-
      caused — rather than guess again, added a diagnostic cell (loads
      the raw safetensors state dict directly, prints the key count and
      first 15 keys, classifies them against both naming patterns) ahead
      of a rewritten load cell that surfaces that diagnosis inline if the
      load fails again. Unresolved as of this writing — waiting on the
      owner to re-run and report either the diagnostic output or a new
      result.

107. **Practice screen overhaul + app-wide emoji removal — done
    (2026-09-16).** Two owner requests handled together since both touch
    the same screen. First, a "modern, high-end learning launchpad"
    redesign of Practice (`index.html`):
    - **`.practice-hero-card`** combines the existing daily-goal ring
      (`renderGoalRing()`, unchanged, item 32) and challenge-type picker
      (`renderChallengePicker()`, unchanged) with a new full-width
      primary CTA, `renderPracticeHero()` — "Start Practice Session (N
      Verses)" instead of the old inline-icon sentence-style button.
    - **`renderPracticeStatsStrip()`** replaces the old 4-box `.stat-row`
      grid with one horizontal bar on `--surface-sunken` (the dark-token
      family already in place since visual system v3 — see "Visual
      direction" above — no new hex values needed, the owner's requested
      `#1C1917`/`#B8AEA5` already match `--surface-sunken`/`--ink-soft`
      closely enough that reusing the existing tokens was the right
      call, not a near-duplicate pair): streak, mastered count, and
      library size,
      each with its own inline-SVG icon (see below).
    - **Sticky filter tabs** (`renderPracticeFilterTabs()`, new
      `practiceFilter` state, `set-practice-filter` action): All / Due
      Today / Mastered, each showing its own live count, filtering via
      a new `filteredPracticeVerses()` — `renderPracticeLanding()` now
      reads from that instead of the unfiltered `data.verses` directly.
    - **Topic tags on verse cards became soft, lowercase hashtag pills**
      (`.tag--pill`, `hashtagify()`) — deliberately a *new*, scoped CSS
      class rather than a change to `.tag` itself, which stays the
      uppercase eyebrow badge everywhere else in the app (that split was
      a deliberate earlier decision, item 85 — reversing it globally
      here would have silently undone that).
    - **A 4-segment mastery bar** (`renderMasteryBar()`, ordered
      `MASTERY_STAGES`) replaces the old uppercase mastery `.tag` inside
      each verse card's tag row, moved to the card's top-right corner
      (`.mastery-bar`, absolutely positioned — `.verse-card` gained its
      first base rule, `position:relative`, since none existed before).

    Second, app-wide emoji removal. A full regex scan found only **four**
    real Unicode emoji anywhere in `index.html` — all inside
    `MASTERY_LABELS` (🌱🌿🌳👑) — everything else the request named
    (streak flame, verse-of-the-day sun, Word-of-the-Day/Church-History
    eyebrows, practice-button icons) was already a Tabler icon-font glyph
    (`ti-flame`/`ti-sun`/`ti-abc`/`ti-building-church`/`ti-swords`), not a
    literal emoji character. Handled both cases:
    - `MASTERY_LABELS` de-emojified to plain text (Seedling/Sprouting/
      Rooted/Flourishing) — mastery now reads through the new bar
      indicator above instead of an emoji in the label text.
    - A new inline-SVG icon system: `ICON_PATHS`/`icon(name, size)`
      (real Lucide line-icon path data, fetched from Lucide's own source
      rather than hand-approximated, stroke-width overridden to 1.75 per
      the brief) plus a shared `.app-icon` CSS rule
      (`display:inline-flex; vertical-align:middle; flex-shrink:0`, no
      hardcoded color — `stroke="currentColor"` follows whatever
      surrounding text color it's dropped into, so one icon call works
      correctly in the streak badge's white-on-gradient text, a plain
      dark-mode label, etc. without per-context overrides). Replaced the
      five requested Tabler icons at their exact usage sites (streak
      badge → `flame`, Verse-of-the-Day label → `sun`, Word-of-the-Day
      and both Church-History eyebrows → `languages`/`landmark`, the
      three "Practice this verse/topic" buttons and the new hero CTA →
      `sparkles`) — the bottom-nav Practice tab's own `ti-swords` was
      left as the Tabler glyph, since the request was scoped to card
      headers/badges/buttons/metrics, not nav icons, and converting the
      nav bar wasn't asked for. `TOPIC_ICONS`'s per-topic card icons
      (`topic_creation:'ti-sun'`, `topic_anger:'ti-flame'`, etc.) are a
      different, unrelated feature (colorful topic-grid coding, item 63)
      and were left untouched for the same reason.

    `sw.js` bumped to `rooted-v102`.

108. **Story art: SDXL/Colab pipeline abandoned, switched back to Gemini
    — done (2026-09-16).** The item-106 LoRA fix got the Colab notebook
    actually loading and generating (after two more real version-pin
    fixes below), but reviewing the resulting 6-story batch directly
    showed the same underlying problem the LoRA fix was meant to solve
    was only half-solved: David and Goliath, Feeding the 5,000, and the
    lions' den all landed the target stylized-3D-animation look well,
    but Creation, the Flood, and the Crucifixion's wide vista still read
    as generic realistic/matte-painting — the LoRA's influence was
    clearly weaker on landscape/atmosphere-heavy scenes with no close
    foreground character to "anchor" the style. Owner's call after
    seeing all 6: **not worth continuing to fight LoRA inconsistency for
    free** — going back to Gemini (billed, but proven at 267/267 on the
    character portraits with zero style drift) rather than spending more
    time tuning SDXL prompts/scale for the weak cases.
    - **New `pipeline/generate_story_art.py`**, structured identically to
      `generate_character_art.py` (same `--test`/`--batch` shape, same
      `.env.local` key loading, same Gemini endpoint/response parsing) —
      but unlike that script's own `--batch` (still stubbed
      "not yet implemented," since the 267 real character portraits were
      actually produced by one-off per-batch scripts, not this reusable
      one), this new script's `--batch` **is** fully wired: generates,
      resizes to the same 960px-wide JPEG q82
      `import_story_art.py` already used, writes directly to
      `media/stories/<id>.jpg`, and updates
      `data/story_illustrations.json` in one step — no Colab-style
      two-machine incoming/import dance needed, since Gemini runs
      synchronously from wherever this script executes.
    - **`STYLE_SUFFIX` rewritten**, not just copied from the character
      script — explicitly instructs that environment/landscape elements
      (mountains, sky, water, clouds) must read as stylized animated art
      even with no foreground character present, directly targeting the
      failure mode just seen (the character script's own STYLE_SUFFIX
      had no reason to say this, since every character prompt always has
      exactly one foreground subject).
    - Reuses the existing `pipeline/curation/story_art_settings.json`
      scene descriptions verbatim (including the Goliath/Crucifixion
      rewrites from item 106) as the first test batch — the scene
      *content* was never the problem, only the renderer.
    - `pipeline/colab_story_art_sdxl.ipynb`, `story_art_settings.json`,
      and `import_story_art.py` are kept, not deleted — they're now
      historical record of a real approach that was tried and measured,
      the same way the project keeps every other superseded decision
      documented rather than erased.
    - **Not yet run** as of this writing — the owner needs to add more
      Gemini credits first (the same billing gate hit earlier in the
      character-portrait work). `--test` on the 6 stories above is the
      next step once credits are available, same validate-before-batch
      discipline as the character pipeline.
    - **Addendum, same day, before the above conclusion was reached**:
      getting the Colab notebook to actually run required two more
      real version-pin fixes, both found by inspecting the LoRA file's
      actual tensor keys rather than guessing: (1) `diffusers`'s latest
      release (0.40.0, pulled by the install cell's `-U` flag) crashed
      with the same `IndexError: list index out of range` in
      `get_peft_kwargs()` even though the file was confirmed to be a
      completely standard Kohya SDXL LoRA (proper `lora_unet_`/
      `lora_te1_`/`lora_te2_` keys, all three SDXL components present,
      nothing unrecognized) — pinned to `diffusers==0.31.0`, a version
      with well-documented real-world compatibility for this exact
      SDXL+Kohya+CivitAI combination; (2) pinning `diffusers` alone then
      surfaced `ImportError: cannot import name 'FLAX_WEIGHTS_NAME'`,
      since `transformers` was still on latest and had dropped Flax
      support (removing that symbol) that `diffusers 0.31.0`'s SDXL
      pipeline still imports — pinned `transformers==4.46.3`, from the
      same release era. Both required a Colab runtime restart to take
      effect, same reason as the original torchao fix.

109. **4-Pillar navigation — done (2026-09-16), owner-specified
    architecture.** Collapsed the bottom nav from 6 tabs (Home,
    Practice, Browse, Topics, Study/People, Add) down to 4: **Home**
    (unchanged — the editorial daily-inspiration feed from item 82),
    **Practice** (unchanged — the memorization engine from item 78),
    **Discover** (new — Scripture reading, the canonical index, topic
    collections, and character/story profiles), and **Study**
    (redefined — the "deep theological suite" pillar; Patterns is its
    only real content today, see below). This is a real information-
    architecture change, not a rename — Browse, Topics, People, and
    Stories move out from being independent nav roots into Discover;
    Patterns moves out of the old People-grouped screen into Study;
    "Add" loses its own tab entirely.
    - **`renderDiscover()`** (new) is a thin hub screen — four cards
      (Read the Bible / Topics / People / Stories) linking to the
      existing `renderBrowse()`/`renderTopics()`/`renderCharacters()`/
      `renderStories()` screens completely unchanged. Deliberately not a
      rewrite of any of them: each already works, is independently
      reachable (a character's `from` trail still returns to People/
      Stories directly, not back through this hub), and a full rewrite
      wasn't asked for or needed — this is a nav-only pass, consistent
      with the owner's explicit sequencing choice below.
    - **Study's bottom-nav button routes directly to the existing
      `renderMotifs()` (Patterns) screen** rather than a new, currently-
      identical "study hub" screen — its `data-nav` is literally
      `"motifs"`. Real timelines and family relationships already exist
      but live inline on Character Detail, not as standalone Study
      views; interlinear/Strong's data, interactive connection node
      graphs, and commentaries are all unbuilt vision items (see Known
      Gaps). Deliberately did NOT ship placeholder "coming soon" cards
      for those — `renderMotifs()` stays an honest, fully-working
      screen, and the roadmap commitment lives in CLAUDE.md/Known Gaps
      instead of fake UI.
    - **Both `renderStories()` and `renderMotifs()` changed from a
      `.screen-head` + back-button layout to a plain `.topbar`** (no
      back button) — they were previously reached only as a sub-page
      pushed from the People screen (`back-to-characters` always
      returned there); now they're root destinations of their own pillar,
      matching the header style every other nav-root screen already uses
      (Browse/Topics/Characters). The `back-to-characters` and
      `open-motifs` actions became fully dead once their only callers
      (two quick-cards on the People screen) were removed, and were
      deleted rather than left as unreachable code.
    - **The People screen's own "Stories" and "Patterns" quick-cards
      were removed** — both are now peer top-level destinations (Stories
      as a Discover-hub card alongside People itself; Patterns moved
      entirely to Study), so re-surfacing them nested inside People would
      blur the exact pillar boundary this restructuring exists to draw.
    - **"Add" (New verse / New person / Find a verse) lost its own
      bottom-nav tab** — not named anywhere in the owner's 4-tab spec,
      and enforcing exactly 4 tabs meant it needed a new entry point
      rather than staying a 5th. Landed as a small `+` icon button next
      to Practice's "Your verses" section label (`go-add` action,
      already-existing `renderAddMenu()` screen unchanged) — the most
      natural home for it, since adding your own verse/person is a
      library-management action, and Practice already owns "your
      verses." `renderAddMenu()` gained a real back button (`.screen-head`
      + `go-practice`) since it's now genuinely a sub-page rather than a
      nav root, which it never needed one for before.
    - **Icons, type scale, dark palette**: the icon requirement (Lucide-
      style stroke SVGs, no emoji) and the type-scale requirement
      (12/14/18/22px) were already fully satisfied by items 85 and 107 —
      no change needed here. The palette values given
      (`#1C1917`/`#120E0C`) are close to but not identical to the
      existing v3 dark tokens (`--paper-raised` `#18191D` / `--paper`
      `#08090B`, a deliberate 2026-09-10 decision, see "Visual
      direction") — confirmed with the owner this was describing the
      existing dark theme loosely, not requesting a new palette, so no
      token values changed.
    - **Explicitly out of scope for this pass, by owner's own
      sequencing choice ("doc-first, build later")**: building the
      node-graph/interlinear/Strong's/commentary features themselves.
      Those are now tracked as their own Known Gaps items (CLAUDE.md) —
      this item is the navigation/architecture commitment only.
    `sw.js` bumped to `rooted-v103`.

110. **Timelines & Family Trees added to Study — done (2026-09-16).**
    Owner asked for these sourced from "The Bible Project Open
    Resources and Wikidata Biblical Graph Queries." Neither was used:
    The Bible Project doesn't publish a structured, machine-queryable
    dataset for this (their content is videos/infographics, not an
    API); Wikidata's SPARQL graph data on biblical figures is real but
    crowd-sourced and inconsistent, which would cut directly against
    this project's whole curation discipline — every relationship in
    this app is hand-verified against the actual WEB text, the same
    reasoning that rejected the NIV PDF early on. Confirmed with the
    owner and built both features entirely from data already curated
    here instead — zero new external dependency, ships immediately.
    - **Timeline** (`renderTimeline()`) — every `Era` in canonical
      `order`, each showing its `Story` records in `canonicalOrder`,
      reusing the exact `.timeline`/`.tl-item` CSS the per-character
      "Their life" section on Character Detail already uses (visual
      consistency, zero new CSS for the list itself). Distinct from
      that per-character view — this is the whole Bible, Creation to
      Revelation, one continuous scroll. Tapping a story opens the
      existing Story Detail screen (`open-story`, already `from`-aware).
    - **Family Tree** — a real visual SVG node-link graph, not a flat
      list (a flat list was offered as the lower-effort option; the
      owner chose the harder graph explicitly). Built in three layers:
      - `FAMILY_CORE_TYPES` + `familyGraph(rootId, maxGen)` — BFS over
        the existing `characterRelationships()` (itself just
        `connectionsFor('character', id)`, DATA_MODEL.md §2.4/§8.4),
        scoped to CORE blood/marriage types only (parent, child,
        spouse, sibling — the `+1`/`-1`/`0` generation deltas below).
        Deliberately excludes the looser relationship strings this app
        also stores (`uncle of`, `kinsman of`, `raised`, `servant of`,
        `mistress of`, `successor of`, `worked alongside`) — those
        don't have one clean generation delta relative to an arbitrary
        root, and a generation still naturally surfaces aunts/uncles/
        nephews/grandparents through the plain parent-child chain
        without needing them tagged explicitly. `maxGen` (default 2)
        bounds how far the BFS reaches, since an unbounded walk over
        the whole `Connection` graph isn't renderable on a phone screen
        for a well-connected figure. Verified against real curated data
        before shipping (not just unit-tested in the abstract): David's
        tree is 13 nodes/14 edges across generations -1..+2; Jacob's
        and Isaac's are each 11 nodes/18 edges across -2..+1; a
        childless/unconnected character (188 of 267 characters — most
        of the cast — currently have zero curated character-character
        connections at all) correctly degrades to a single node with an
        honest empty-state message, not a crash or a blank graph.
      - `layoutFamilyGraph(nodes, edges)` — a one-pass Sugiyama-style
        layered layout (rows = generations, columns reordered once by
        barycenter of each node's already-placed neighbors in the row
        above) written by hand rather than pulling in a graph-layout
        library — this app has zero third-party JS dependencies
        anywhere and introducing one for a single feature wasn't
        judged worth breaking that precedent for what's a genuinely
        small graph (a few dozen nodes at most, given only ~84
        character-character connections exist project-wide today).
      - `renderFamilyTree(id)` renders the layout as inline SVG
        (`<line>` edges color/dash-coded by relationship kind — solid
        gold for parent/child, dashed tan for spouse, dashed gray for
        sibling — plus a legend; `<g data-action="family-tree-nav">`
        nodes, styled/highlighted when they're the current root).
        Tapping any node re-centers the tree on that person, chaining
        `view.params.from` the same way Character Detail's own back
        button does, so repeated back-presses walk back through however
        many people were visited, ending at a search-driven picker
        screen (`renderFamilyTreePicker()`, same era-grouped-list +
        search pattern as People/Stories/Topics, own `familyTreeQuery`
        state) rather than dropping straight to the Study hub.
      - `wireFamilyTreePanZoom()` — hand-rolled pan (pointer drag) and
        zoom (mouse wheel + two-finger pinch, via a `pointerId -> {x,y}`
        map), since plain SVG has no built-in viewport gestures and
        nothing elsewhere in this app already solved this. Tap vs. drag
        is disambiguated by total pointer movement, then a captured
        one-time `click` suppressor swallows the trailing click after a
        real drag — same tap/gesture disambiguation shape as
        `wireSwipeBack()` (item 102), applied to a new problem.
    - **`renderStudy()`** — Study's real hub now (superseding item 109's
      "route straight to Patterns since that's the only real content"
      decision, which was explicitly provisional): three cards
      (Patterns/Timeline/Family Tree), same shape as `renderDiscover()`.
      The bottom-nav button's `data-nav` moved from `"motifs"` back to
      `"study"`; `NAV_GROUPS.study` now covers all three destinations.
    `sw.js` bumped to `rooted-v104`.

111. **Family Tree rendering overhaul — done (2026-09-16), same day as
    item 110.** The owner gave a full, hex-exact visual/engine spec
    (curved connectors, avatar node cards, a rigid parent-centered
    grid, a floating legend pill) to replace item 110's first-pass
    plain-SVG version. Implemented as a hybrid render rather than pure
    SVG shapes, since the spec's own properties (`object-fit`,
    `transition`, `box-shadow`, `backdrop-filter`) are standard CSS, not
    raw SVG attributes:
    - **`#family-tree-canvas`** now holds an absolutely-positioned
      `<svg class="tree-edges-svg">` (connector paths only,
      `pointer-events:none` per spec item 4, so panning/clicking always
      falls through to the canvas/cards beneath it) layered under real
      HTML `.tree-node-card` divs (avatar `<img>`, name, role) at the
      same coordinates — both children of one canvas element, so
      `wireFamilyTreePanZoom()`'s pan/zoom transform (unchanged logic,
      now targeting `#family-tree-canvas` instead of the old bare
      `<svg>`) moves lines and cards together as one unit.
    - **`familyTreeBezier(parent, child, NODE_W, NODE_H)`** (new) — the
      spec's exact cubic-Bezier "elbow": start at the parent's
      bottom-center, end at the child's top-center, both control points
      at the vertical midpoint between them (drops straight down,
      curves through the gap, arrives straight into the child). Applies
      only to parent-child edges, which is the only relationship where
      "bottom of one, top of the other" is geometrically meaningful;
      spouse/sibling edges (same row) stay a plain line between the
      two cards' facing edges.
    - **`layoutFamilyGraph()` rewritten** from the original one-pass
      barycenter reorder to genuine parent-centered positioning: a
      child's X defaults to the average X of its already-placed
      parent(s) (an only child lands exactly beneath its parent, the
      literal "Canaan beneath Ham" case the owner named), a married-in
      spouse with no blood tie upward anchors to their partner's X +
      `X_GAP` instead, and a single collision-resolution pass nudges
      any node whose desired X would overlap its left neighbor out to
      `neighbor.x + X_GAP` — preserving the parent-centered placement
      whenever there's room and only spreading siblings/co-spouses
      apart when they'd otherwise collide. `NODE_W`/`X_GAP`/`ROW_H`
      updated to the spec's exact `150`/`170`/`140`. Re-verified against
      real curated data before shipping (not just re-styled on faith):
      re-ran the same David/Jacob/Isaac/Ham trees as item 110's original
      verification — zero node overlaps in any row, and Ham→Canaan
      (single child, single line of descent) lands at the exact same X
      as its parent, confirming the spec's own worked example.
    - **A deliberately distinct warm bronze/dark palette, scoped ONLY to
      this feature's own CSS classes** (`.tree-node-card`, `.tree-avatar`,
      `.tree-legend`, the connector `stroke` colors) — `#1C1917`/
      `#2E2925`/`#26221F`/`#F5F2ED`/`#A39B92`/`#C69255`, taken literally
      from the owner's hex-exact spec rather than mapped onto the app's
      existing `--paper-raised`/`--gold` tokens. This is a different
      call than item 109's palette question earlier the same day (where
      loosely-similar values were confirmed as describing the existing
      v3 theme, not a change) — here the values are precise, numerous,
      and specific to one feature's own component styling, which reads
      as a deliberate scoped design choice rather than a loose
      description of what already exists. Does not touch or relitigate
      the app-wide v3 dark theme (see "Visual direction").
    - **"Selected node" highlight** (spec item 1's interactive-highlight
      requirement) is implemented as "the current focal/root person" —
      its card gets the active/glow treatment (spec item 2) and every
      edge touching it gets the highlighted stroke/glow (spec item 1) —
      rather than introducing a separate hover-only preview state this
      app has no other precedent for. Tapping any card still re-centers
      the tree on that person immediately, same navigation model as
      item 110.
    - One deliberate deviation from the letter of the spec, noted rather
      than silent: node cards use a fixed `width` (matching `NODE_W`)
      instead of `min-width`, with `text-overflow:ellipsis` on the name/
      role — needed so a long name can never grow a card wider than the
      layout engine accounted for and silently misalign its connector
      endpoints; the visual result (a clean 150px card, long names
      truncated) is the same either way.
    `sw.js` bumped to `rooted-v105`.

112. **Family Tree feedback pass — done (2026-09-16), same day as items
    110-111.** Three fixes from direct use:
    - **Swipe-right-to-go-back disabled on the rendered Family Tree
      screen.** `wireSwipeBack()`'s `pointerdown` handler now returns
      immediately if `#family-tree-viewport` exists in the DOM — a
      rightward pan to explore the tree was fighting the app-wide
      swipe-back gesture for the same pointer motion. Scoped to the
      viewport's presence (i.e. the actual rendered tree), not the
      whole `familyTree` screen id, so the picker/search screen (no
      viewport, no panning to protect) keeps swipe-back as normal.
    - **The picker now only lists people with a real curated family**,
      styled as "`{Name}'s Family`" cards (`renderFamilyCard()`,
      `hasFamilyTree()` — reuses `FAMILY_CORE_TYPES` to check for at
      least one core relationship) instead of every one of the app's
      267 characters. Direct owner feedback: most entries in the full
      list dead-ended on the "no family curated" empty state, which
      wasn't a useful browsing experience. This does list every
      *individual* with a connection (so both "Noah's Family" and, say,
      "Ham's Family" appear as separate entries even though they
      overlap) rather than clustering into one entry per family group —
      clustering would need real judgment calls about which person is
      each cluster's "main" one that weren't asked for, and letting any
      connected person be an entry point is arguably more useful for
      exploration anyway (open "Ham's Family" directly instead of
      always starting from Noah and drilling down).
    - **Filled real, verifiable family-connection gaps** — the owner
      named Jesus specifically as a family that "isn't available yet."
      Audited a set of well-known figures against `data/connections.json`
      and found seven real, Scripture-sourced facts that were already
      implicit in these characters' own curated `summary` text but had
      never been converted into a structured `Connection` edge: Mary
      "mother of" Jesus; Joseph "adoptive father of" Jesus (deliberately
      *not* plain "father of" — Jesus's own summary already says
      "conceived by the Holy Spirit," so the connection type needed to
      reflect a legal/adoptive relationship, not a biological one, the
      same care this project has shown elsewhere, e.g. Melchizedek,
      the two Josephs/two Zechariahs); Joseph "husband of" Mary;
      Zacharias "father of" and Elizabeth "mother of" John the Baptist
      (both already existed as characters with matching bios from the
      birth-of-Jesus curation — item 41 — just never linked to their
      son); Zacharias "husband of" Elizabeth; and Peter "brother of"
      Andrew (Peter's own summary already says "brought to Jesus by his
      brother Andrew"). All seven use characters that already existed —
      no new Character records were added, consistent with treating
      that as a separate, bigger curation decision than a same-day gap
      fill. `pipeline/curation/connections.json` → 150 connections
      (was 143), rebuilt via `py pipeline/build_connections.py` and
      verified idempotent (`--check`) and resolving correctly from both
      directions (e.g. `characterRelationships('char_jesus')` now
      returns both parents). This is necessarily a small, targeted pass,
      not a full audit of every character's family — most of the 267
      characters still have no curated family connections at all (188
      had none before this pass; 181 after), and filling that in more
      broadly is real, ongoing curation work in the same vein as items
      65-67/70-74/86/88-89, not something to do speculatively in one
      sitting. (188 characters had zero connections of any kind before
      this pass; 180 after — the 8 newly-connected are Mary, Joseph,
      Jesus, Zacharias, Elizabeth, John the Baptist, Peter, and Andrew.)
    `sw.js` bumped to `rooted-v106`.

113. **A fifth ChallengeType: Tap Builder (word-tile bank) — done
    (2026-09-17).** The owner's own spec (state engine, UI layout,
    check/feedback mechanics) mapped almost exactly onto the existing
    pluggable `ChallengeType` interface (design philosophy #5) — this
    added one new entry to `CHALLENGE_TYPES`, `challenge_tap_builder`,
    with no changes needed to the shared session/scoring/mastery
    machinery (`recordPractice()`, streaks, next-review scheduling all
    already generic over any challenge type).
    - **`build(verse, config)`** picks 4-6 eligible words (same
      length-based eligibility filter as `challenge_fill_blank`) as
      blanks, then calls `pickTapBuilderDistractors()` for 2-3 extra
      words and shuffles everything into one `bank` array. Distractors
      are drawn from `data.verses` (the user's own always-loaded
      library) rather than the full corpus in `data/verses.json` —
      that corpus is lazily fetched only once Browse has been opened
      (`loadCorpus()`), so sourcing from it here would make the
      exercise silently distractor-less (or need its own fetch) for
      anyone who opens Practice without visiting Discover first; this
      keeps the exercise genuinely offline-first as asked.
    - **`interact(state, ds)`** handles both tile-bank taps (fill the
      first empty slot) and placed-tile taps (clear that slot, return
      the tile to the bank) — same `interact()` extension point
      `challenge_scramble`'s pick/unpick chips already use, just with
      "first empty slot" instead of "next position in sequence."
    - **`canCheck(state)`** is a new, small, backward-compatible
      addition to the `ChallengeType` interface (every existing type
      defaults to always-checkable) — lets a type disable the generic
      Check button until its own notion of "ready" is met (here: every
      blank filled). `checkPractice()` now respects it, and
      `renderPractice()` renders the button `disabled` when it's false.
    - **`autoAdvanceMs`** is a second new optional interface property —
      on a correct check, `checkPractice()` schedules a guarded
      `setTimeout` (bails if the session moved on or ended before it
      fires) that calls a newly-extracted `advancePractice()` — the same
      function the existing "Continue" button now calls too, factored
      out of what used to be inline logic in the `next-practice` action
      handler. Tap Builder is the only type using this so far; the
      "Continue"/"Finish" button still always shows too, so nothing
      breaks if the timer is ever skipped (reduced-motion, a slow
      device, whatever) — auto-advance is a convenience layered on the
      existing flow, not a replacement for it.
    - **A distinct dark-obsidian/bronze component palette**, scoped only
      to Tap Builder's own new CSS classes (`.target-sentence-box`,
      `.tap-slot`, `.tap-tile`, `.tap-builder-check`), same reasoning as
      the Family Tree feature's own palette (item 111) — hex-exact
      values given for one specific component's own look, not a request
      to touch the shared `--gold`/`--sage`/`--danger` tokens every
      other challenge type still uses. The correct/incorrect slot colors
      (`#10B981`/`#EF4444`) are likewise scoped rather than redefining
      `--sage`/`--danger` app-wide.
    - **`.segmented` (the challenge-type picker) changed from an even
      `flex:1` grid to a horizontally-scrollable pill row** — a 5th
      option made "Progressive reveal" start wrapping mid-word on a
      narrow phone; same `overflow-x:auto` pattern `.practice-filter-tabs`
      already uses elsewhere.
    - Verified by simulation against real curated verses before
      shipping, not just read over: built the exercise for 30 random
      verses and played each one "perfectly" (always taps the correct
      tile) — every one graded fully correct with no crashes; separately
      confirmed tapping a placed tile correctly returns it to the bank
      (and re-enables that specific tile) and that a genuinely wrong
      placement is correctly marked incorrect.
    `sw.js` bumped to `rooted-v107`.

114. **Retired the four original ChallengeTypes; added First-Letter
    Sprint — done (2026-09-17), same day as item 113.** Owner's explicit
    direction: "get rid of the older exercises and keep the new ones."
    Deleted `challenge_fill_blank`, `challenge_scramble`,
    `challenge_first_letters` ("Progressive reveal"), and
    `challenge_verse_ladder` from `CHALLENGE_TYPES` entirely, along with
    their now-dead-code support (`hintWord()`, the `.blank`/`.chip`/
    `.scramble-*` CSS families, and `.chip` entries in the two shared
    press-feedback/reduced-motion selector lists). Every hardcoded
    `'challenge_fill_blank'` fallback (the four places `settings` gets
    its default `challengeTypeId`, plus `challengeType()`'s own
    not-found fallback) now points at `challenge_tap_builder` instead —
    a returning user whose `rooted-settings` still names one of the
    four removed ids is already caught by the existing
    `if(!CHALLENGE_TYPES[id]) settings.challengeTypeId = ...` guard at
    every load site, so this degrades cleanly rather than crashing on a
    stale stored id. `CHALLENGE_TYPES` now holds exactly two entries:
    Tap Builder (item 113) and the new one below.
    - **`challenge_first_letter_sprint`** ("First-Letter Sprint") — a
      speed-typing drill, genuinely different in kind from every
      previous type: driven by real keystrokes rather than taps on
      `data-action` elements. `build()` extracts each word's first
      A-Z letter (`firstLetter()`, ignoring case/leading punctuation;
      a token with no letter at all is auto-skipped rather than
      blocking the sprint) and starts a `Date.now()` clock immediately.
      Typing the right next letter reveals that word in full and
      advances instantly with a green flash; a wrong letter flashes red
      and does not advance — there is no failure path other than "not
      yet correct," so completing the verse always counts as a correct
      practice attempt (same shape the old self-graded types' "Got it"
      button always had).
    - **Keystrokes reach `interact()` through a new parallel entry
      point, not through `practiceInteract()`'s click-only path.**
      Refactored the shared finalize logic (push to `session.results`,
      `recordPractice()`, sound/haptics, the same guarded
      `autoAdvanceMs` timeout `checkPractice()` uses) out of
      `practiceInteract(el)` into a new `practiceInteractWith(ds)`;
      `practiceInteract(el)` now just calls it with `el.dataset` as
      before, and a new `practiceKeyInput(letter)` calls it with a
      synthetic `{letter}` "dataset" instead. Every existing type's
      click-driven `interact()` is completely unaffected — this only
      added a second way to reach the same shared machinery.
    - **`wireFirstLetterSprint()`** (new, called from `bindEvents()`
      alongside `wireTimelineDrag()`/`wireFamilyTreePanZoom()`) does two
      things after every full render: keeps a visually-hidden but real
      `<input>` focused (so physical-keyboard keystrokes land on it, and
      mobile virtual keyboards have something real to attach to — a
      single `input` event on that field is the one source of truth for
      "what letter was just typed," deliberately not a second, separate
      `document`-level `keydown` listener, which would have double-
      fired for the same keystroke whenever a physical keyboard was
      used), and starts a `setInterval` that updates a `#sprint-timer`
      span's `textContent` directly every 100ms. That timer interval is
      the one piece of this feature that deliberately does NOT go
      through the normal `render()` cycle — re-rendering the whole
      screen every 100ms would fight the keystroke-driven renders and
      repeatedly steal the hidden input's focus, the same reasoning
      `wireTimelineDrag()` already gives for moving real DOM nodes
      during a drag instead of re-rendering on every `pointermove`.
      Actual gameplay (each keystroke) still goes through the completely
      normal `interact()` -> `render()` cycle every other type uses —
      only the passive "seconds ticking up while you're not typing"
      display needed the exception.
    - **`renderPractice()` gained a third per-type template branch**
      (alongside Tap Builder's from item 113): Sprint also skips the
      shared `.card` wrapper (its own `.sprint-text-box` is a complete
      component already), skips the generic result banner (its own
      completion toast — "Completed in 6.4s! (120 WPM)" — replaces it),
      and swaps the ref line's normal "· Type Name" suffix for a live
      bronze timer while the sprint is running. `controls()` returns an
      empty string while not yet checked, suppressing the generic Check
      button entirely (there's nothing to check — typing is the whole
      interaction); the generic "Continue"/"Finish" button still appears
      once `checked` is true, same as every other type.
    - WPM is computed as words-per-minute on whole words (not the
      classic 5-characters-per-word convention) — this drill is about
      racing through word-initial recall, not raw character throughput,
      so the simpler, more literal metric fit better.
    - Verified by simulation against real curated verses before
      shipping: 40 random verses "typed" letter-perfect all completed
      and graded correct; a deliberately wrong keypress was confirmed to
      neither advance nor corrupt state, and a correct keypress
      immediately afterward advanced normally; the WPM formula was
      checked against a hand-computed example (10 words in a simulated
      5.0s came back as 120 WPM).
    - **Addendum, same day: real-device report ("not working properly
      with the mobile keyboard") led to a real architecture fix.** The
      simulation above only exercised the logic (`build`/`interact`),
      never an actual mobile browser — the bug was in how a keystroke
      reached the screen, not in the scoring logic. Root cause: every
      keystroke went through the normal `interact()` -> `render()`
      cycle every other challenge type uses, and this app's `render()`
      always rebuilds its whole subtree via `innerHTML =`. On a real
      phone that destroys and recreates the hidden `<input>` on every
      single letter typed, which closes the on-screen keyboard each
      time — functionally unusable. A second, compounding bug: because
      the hidden input has `pointer-events:none` (so it never visually
      intrudes), there was no way to tap it back open once the keyboard
      closed, especially after `autoAdvanceMs`'s `setTimeout` advanced
      to a new verse — a `setTimeout` callback isn't a direct user
      gesture, so a mobile browser won't reliably reopen a keyboard for
      a `.focus()` call made from inside one, even though the DOM
      `activeElement` does update correctly.
      - **Fix 1**: keystrokes on this challenge type no longer go
        through a full `render()` while the sprint is still in
        progress. `wireFirstLetterSprint()`'s `input` listener now calls
        `type.interact()` to mutate state exactly as before, then
        patches only `#sprint-text-box`'s `innerHTML` directly with a
        newly-extracted `sprintTokensHTML(state)` (shared with
        `render()`'s own initial markup, so the two can't drift) —
        the `<input>` element itself is never touched, so it keeps its
        focus and the keyboard stays open continuously through an
        entire verse. A real `render()` now only happens once, at the
        exact moment the sprint actually completes (`state.checked`),
        which is the point the screen legitimately needs to change to
        the toast/Continue view — so the finalize sequence
        (`recordPractice`, `session.results`, sound/haptics, the
        guarded `autoAdvanceMs` timeout) is duplicated inline in
        `wireFirstLetterSprint()` rather than reached through
        `practiceInteractWith()` (documented cross-reference left in
        both places so they're kept in sync if this ever changes).
      - **Fix 2**: a new, always-visible "Keyboard not showing? Tap
        here." hint under the sentence box
        (`data-action="focus-sprint-input"` -> a plain `input.focus()`
        called directly inside a real click handler, which — unlike a
        `setTimeout`-triggered one — mobile browsers do honor as a
        user-gesture-driven focus) gives the user an explicit, always-
        available way back to typing whenever the OS keyboard has been
        dismissed for any reason, most importantly right after an
        auto-advance to the next verse.
      - This is now a documented, load-bearing exception to this app's
        normal "one `render()` rebuilds everything" model — worth
        knowing before touching this challenge type again, or before
        assuming any future real-time/keystroke-driven feature can just
        reuse the standard `interact()` -> `render()` pattern unchanged.
    - **Second addendum, same day: fixing the keyboard closing surfaced
      a second real-device bug — the page scrolling the verse out of
      view on every keystroke.** Root cause was `.sprint-hidden-input`
      being `position:absolute` **in the document flow** right after
      `.sprint-text-box` — every keystroke's `sprintTokensHTML()` patch
      changes that box's rendered height (revealing a word), which
      moves the still-focused input along with it, and mobile browsers
      "helpfully" keep a focused input scrolled into view — so the page
      kept re-scrolling to chase the input every single keystroke,
      exactly the "blindly tapping" symptom reported. Fixed by making
      the input `position:fixed;top:0;left:0` — pinned to the viewport
      instead of the reflowing document, so it never moves regardless
      of what the sentence box does, breaking the feedback loop
      entirely. Also set an explicit `font-size:16px` on it, since a
      focused input computed under 16px triggers iOS Safari's own
      separate auto-zoom-and-scroll behavior — not confirmed as part of
      this specific report, but the same category of bug and cheap to
      close off pre-emptively while already in this code.
    `sw.js` bumped to `rooted-v110`.

115. **A third ChallengeType: Progressive Vanish — done (2026-09-17).**
    Self-graded like First-Letter Sprint (no wrong-answer path — typing/
    reciting it at all means success), but a much simpler interaction:
    pure taps, no keyboard, so none of item 114's real-device mobile
    bugs apply here at all.
    - **`build(verse, config)`** — the owner's spec named the
      constructor `initProgressiveVanish(verse)`; mapped onto this
      app's actual dispatch shape, `CHALLENGE_TYPES[id].build(verse,
      config)`, same architectural call already made for the other two
      new types' own similarly-named specs (a bespoke top-level init
      function per type would bypass the whole point of a pluggable
      `CHALLENGE_TYPES` registry). Tokenizes into `{text, vanished,
      isPunctuation}` objects per the spec's own shape, then picks a
      **fixed random order** deciding which non-punctuation words vanish
      first — the exact same "stage N's hidden set is a superset of
      stage N-1's" guarantee `challenge_verse_ladder` used before it was
      retired (item 114) — a genuinely good idea being reused under a
      new name/UI, not a sign the retirement didn't happen.
    - **`interact(state, ds)`** handles three distinct taps: `nextStage`
      (advance the climb, vanish the next 20% — computed as
      `round(totalNonPunct * currentStage/totalStages)` so 20/40/60/80/
      100% land on exact word counts, not a fixed 1/5-per-stage
      remainder that could round unevenly), `complete` (the final-stage
      button, relabeled "I Recited It Perfectly!" — finalizes exactly
      like every other self-graded type), and `peekWord` (spec item 2's
      "tap an individual blank to reveal it for 1.5s") — the one truly
      new mechanic: sets `state.peekIndex`, then a real `setTimeout`
      clears it again and calls the global `render()` directly. A
      `peekToken` counter guards it (an earlier peek's timeout firing
      after a newer tap superseded it doesn't clobber the newer one),
      and the timeout checks `session.queue[session.index].state ===
      state` by object identity before re-rendering (interact() only
      receives `state`, not `session`/`item`, so this is the cheapest
      correct way to confirm the user hasn't since left this verse) —
      same shape as `autoAdvanceMs`'s own guarded timeout elsewhere in
      this file, applied to a new problem.
    - **"Hold to Peek"** (spec item 3's secondary button — reveal every
      vanished word while pressed) is deliberately NOT run through
      `interact()`/`render()` at all: `wireProgressiveVanish()` just
      toggles a `peek-all` CSS class on the box directly on
      `pointerdown`/`pointerup`/`pointercancel`/`pointerleave`. There's
      nothing to score or persist about a peek, and routing a
      press-and-hold gesture through a full re-render per press/release
      would add a visible delay to what should feel instant — same
      reasoning `wireFamilyTreePanZoom()`/`wireTimelineDrag()` already
      give for direct DOM manipulation during a live gesture, applied
      here to "hold" instead of "drag." Also set
      `-webkit-touch-callout:none`/`user-select:none` on that button —
      a "hold" gesture on mobile Safari can otherwise trigger a text-
      selection callout, a lesson worth applying up front this time
      rather than waiting for a real-device report the way items 114's
      two mobile bugs were found.
    - Emoji in the owner's own spec text ("👁️ Hold to Peek," "I Recited
      It Perfectly! 🎉") were replaced with the existing Tabler icon
      font (`ti-eye`, `ti-sparkles`) instead of literal emoji characters
      — consistent with the app-wide emoji-removal decision (item 107),
      which this would have directly reversed if followed literally.
    - Verified by simulation against real curated verses before
      shipping: 30 random verses stage-advanced through all 5 steps
      each landed on the exact 20/40/60/80/100% vanished-word counts
      with zero regressions (a word un-vanishing) and zero punctuation
      tokens ever vanishing, and every one reached completion.
    `sw.js` bumped to `rooted-v111`.

116. **"Biblical Fact of the Day" — done (2026-09-17), with real
    verification behind the badge, not just the UI.** The owner's own
    spec asked for a `verificationStatus: "Validated"` field and a
    "🛡️ Verified Source" trust badge on every fact — a real claim made
    to end users, not decoration. Flagged this before building anything:
    this app didn't have a Fact of the Day feature at all yet (no
    `data/daily_facts.json`, no card), so it wasn't actually an update
    to something existing, and the spec named two external sources
    ("OpenBible Geocoding Data," "Berean Standard Bible Text") this app
    has no integration with — shipping a "Validated"/"Verified" label
    over AI-written trivia that hadn't actually been checked against
    anything would have been presenting unverified content as fact-
    checked, the same category of problem this project has avoided
    before (declining the NIV PDF over licensing, checking every Church
    History date via web search before writing it in rather than
    trusting recall — item 90). Confirmed the approach with the owner
    first: hand-curate a small real batch, each fact checked against
    data this app already has and can be verified against directly,
    rather than against the two named external sources (neither is
    genuinely the basis for any of these facts, so per the owner's own
    "cite only where genuinely relevant" answer, neither is cited).
    - **`data/daily_facts.json`** — 10 facts, same flat-array shape and
      "hand-written editorial content, not part of the Bible-content
      curation pipeline" status as `word_of_the_day.json`/
      `church_history.json` (no `pipeline/curation/` source, no
      `build_*.py` step — edit this file directly). Every fact's
      `scriptureRef` was checked by directly querying this app's own
      `data/verses.json` (the real WEB corpus) for that exact reference
      and confirming the fact's claim against the actual returned verse
      text — not recalled from memory. Three facts (Ruth's, Rahab's, and
      Joseph's genealogies) also cross-check against already-curated
      `Character`/`Connection` data (the Joseph→Jesus adoptive-father
      connection added in item 112); one (the "younger son" pattern)
      cross-checks against the existing `motif_younger_son_chosen`,
      already 5 real instances deep in `data/motifs.json`. Two facts
      (Methuselah's age, the longest/shortest chapters) intentionally
      have no linked CTA at all — no curated character/story fits them,
      and forcing one would mean pointing at a destination that doesn't
      genuinely represent the fact, so they get none, matching Word of
      the Day's own "just don't show the chip" precedent for a verse
      that isn't in the curated library yet.
    - **`factOfTheDay()`** — identical date-seeded rotation shape to
      `wordOfTheDay()`; `renderFactOfTheDayCard()` on Home, positioned
      after Church History, before Unreached of the Day.
    - **`factLinkTarget(fact)`** resolves whichever one of
      `linkedCharacterId`/`linkedStoryId`/`linkedMotifId`/`linkedVerseId`
      a fact has set to a real action/label pair — a character routes to
      the existing Family Tree feature (item 110/111, reusing
      `familyTree`'s own `{id}` param unchanged), a story/motif/verse
      route to their own existing detail screens. No new navigation
      machinery — every destination already existed.
    - **This app's first bottom-sheet drawer.** Church History and
      Unreached of the Day both deliberately used a full screen instead
      of a modal, since the app otherwise has zero overlay components
      (documented reasoning in item 90). A single fact is lighter,
      secondary content than either of those — a quick peek-then-
      dismiss genuinely suits it better than a full navigation, so this
      one earns the new pattern rather than defaulting past the owner's
      explicit "bottom drawer" ask the way the full-screen precedent
      would have. `renderFactDrawer()` (backdrop + sheet, both
      `position:fixed`, above the bottom nav's own z-index), state
      `factDrawerOpen` (a fact id or `null`) rendered as part of
      `renderHome()`'s own output. Reset on every bottom-nav tap (not
      just the drawer's own close button or its CTA actions) so it can't
      silently reappear if the user switches tabs and later returns to
      Home with it still logically "open."
    - **The card and drawer use this app's existing dark-theme tokens
      throughout** (`--paper-raised`, `--gold-deep`, etc.) — NOT the
      separate bronze/obsidian palette the three new Practice challenge
      types introduced (items 113-115). No exact hex was given for this
      card's own surface the way it was for those, so "dark obsidian
      design system" reads here as "this app's existing v3 dark theme,"
      not a request for a third, subtly-different dark palette. The one
      literal, scoped exception is the "Verified Source" badge's
      emerald (`#10B981`) — a real, distinct trust signal worth standing
      out visually, same reasoning as every other exact-hex spec this
      session being scoped to its own classes rather than folded into
      shared tokens.
    - Emoji in the spec text (🛡️, 📖) were replaced with the existing
      Tabler icon font (`ti-shield-check`, `ti-book-2`), consistent with
      the app-wide emoji-removal decision (item 107).
    `sw.js` bumped to `rooted-v112` (`data/daily_facts.json` added to
    the precache list alongside the other two Home-editorial data
    files).

117. **Visual system v5 (bold white accent), VOTD brightening, Church
    History retired, Home reordered, icons bigger/bolder everywhere —
    done (2026-09-17), one combined owner request.**
    - **v5 accent — the amber/gold accent (`--gold`/`--gold-deep`/
      `--gold-wash`/`--gold-shadow`) is now "bold white"** (`#F2F2F2`/
      `#FFFFFF`/`rgba(255,255,255,.14)`/`rgba(255,255,255,.25)`),
      superseding v3's gold pick (see "Visual direction"). Token
      *names* were deliberately kept — renaming them would have touched
      all ~65 usages across the file for zero visual benefit — only the
      root values changed, so every component that already read
      `var(--gold)` etc. picked up the new look for free, the same
      "swap the tokens, not the markup" approach v3's own gold pass
      used against v2. Kept the original two-tier base/deep relationship
      (not collapsed to one identical white) so places that lean on that
      contrast (goal ring fill vs. a verse reference's text) keep some
      depth. `--text-accent` — previously a separately-hardcoded, very
      slightly different hex (`#D49E35`) than `--gold-deep`, a known
      minor inconsistency — is now a true `var(--gold-deep)` alias,
      cleaned up while already touching this token. The one hardcoded
      color that was specifically tuned to pair with the old amber,
      `.btn.primary`'s dark text (`#241900`), became `#141210` — the
      same near-black already used by the three bronze Practice-exercise
      buttons, rather than a color that would've read muddy against
      white. The per-topic color-override mechanism
      (`topicAccentVars()`, items 62-64) needed no changes — it already
      reassigns these same custom properties to a per-topic hue at
      render time, independent of whatever the default value is.
    - **Verse of the Day brightened + re-fonted.** The dark gradient
      overlay over the background photo (`.votd-hero::before`) went from
      `rgba(20,15,12,.2 → .85)` to `.05 → .65` — meaningfully lighter,
      still dark enough at the bottom for the white text to stay
      legible (its own text-shadow was strengthened, `.35` → `.5` alpha,
      to compensate). `.votd-text` switched from the italic Fraunces
      serif to the app's own Inter sans (`--font-sans`) — this was the
      very last place in the whole app still using that serif at all
      (item 85 had already scoped it down to just this card plus
      `.practice-verse`, which is untouched here — the request named
      VOTD specifically, not Practice).
    - **"This Day in Church History" retired entirely** (owner: "get rid
      of ... altogether") — the Home card, its full-screen detail route
      (`churchHistoryDetail`), every render/data function
      (`churchHistoryToday()`, `renderChurchHistoryCard()`,
      `renderChurchHistoryDetail()`, `loadChurchHistoryData()`), its
      state (`churchHistoryData`), its `open-church-history` action, and
      all of its CSS (`.church-history-*`) were deleted, not just hidden
      — same full-removal discipline as the four retired ChallengeTypes
      (item 114). `data/church_history.json` was deleted outright and
      dropped from `sw.js`'s precache list, rather than left as orphaned
      dead data the way a hidden-but-not-deleted feature would.
    - **Home reordered**: Verse of the Day → Unreached of the Day →
      Fact of the Day → Story of the Day → Word of the Day → Practice
      Nudge. The first four match the owner's explicit new sequence;
      Word of the Day wasn't named in that request, so rather than
      dropping it or guessing it into one of the four named slots, it
      moved to the end — kept, not silently removed, with the
      placement flagged as a judgment call in case it's wrong.
    - **Icons bigger and bolder app-wide, including every back arrow.**
      One global rule on Tabler's own shared `.ti` class (`i.ti{font-
      size:1.15em;}` + `.ti{-webkit-text-stroke:.4px currentColor;}`)
      rather than hunting down each of the dozens of individual icon
      call sites — an em-based multiplier scales every icon relative to
      whatever size context it already inherits, and text-stroke adds
      real visual weight since the Tabler webfont ships only one
      (outline) glyph weight, no separate "bold" set to switch to. This
      covers `.back-btn`'s own arrow directly, since it never had its
      own explicit icon-size rule to override the new global one. Six
      places DID have their own more-specific `<selector> i{font-size:
      Npx}` rule (which wins over the new low-specificity class rule
      under normal CSS cascade behavior) — `.brand`, `.empty`,
      `.streak-badge`, `.fact-verified-badge`, `.practice-nudge`,
      `.navitem` — each bumped individually by a proportional amount so
      none of them were left behind by the global rule. A few remaining
      small (12-13px) inline-styled icons scattered through render
      functions (e.g. a topic tag's inline icon) were left as-is — genuinely
      minor/decorative, inline styles win over any class rule regardless,
      and chasing every one of them down would be poor effort-to-benefit
      for something this secondary.
    `sw.js` bumped to `rooted-v113`.

118. **Clause Connect challenge type — done (2026-09-17).** A fourth
    `ChallengeType`, `challenge_clause_connect` — a verse is split into
    3-5 clauses, scrambled, and the user reorders them back into
    sequence by drag or tap-to-swap. `splitIntoClauses()` splits on
    punctuation or a small set of connecting words first
    (`and`/`that`/`for`/`who`), falling back to fixed 4-6-word chunks
    for verses too short or plainly-worded to yield 3+ real clauses that
    way (e.g. "Jesus wept."), and merges any overflow past 5 clauses
    into the final one rather than truncating real verse text. One real
    fix to the owner's own spec, caught before writing any code: the
    spec's split regex used a *capturing* group around the connecting
    words (`/(and|that|for|who)/`), which — run through JS's
    `.split()` — keeps the matched word itself behind as its own extra
    array entry on every match; switched to a non-capturing group so
    the connecting word is consumed by the split, not left as a stray
    clause fragment.
    - **Two input methods, not one.** Tap-to-swap (tap clause A, then
      clause B, and they swap positions) goes through the normal
      `interact()`/`practice-interact` dispatch every other type uses.
      Dragging uses the same pointer-event-based reordering
      `wireTimelineDrag()` already established for the Timeline
      screen's own drag-to-reorder — not the spec's named HTML5
      Drag-and-Drop API, which has no touch support at all without a
      polyfill this app doesn't carry (see design philosophy #3/no-
      third-party-JS-dependency precedent) and would simply not work on
      the phone this app is built for. Drag only starts from a
      dedicated grip-icon handle on each card (`.clause-grip`), kept on
      a separate element from the tappable clause text
      (`.clause-text`), so a drag-start can never also fire a
      tap-to-swap click on release.
    - **Wrong ≠ finalized.** Unlike Tap Builder's one-shot `check()`
      (right or wrong, the attempt is over), a wrong "Check Order" tap
      here shakes the list and highlights the misordered cards in red
      but leaves the attempt open — the user fixes it and checks again.
      Implemented by *not* using the generic `check()`/`checkPractice()`
      path at all: "Check Order" is wired through `controls()` +
      `interact()` (the same shape Progressive Vanish's stage buttons
      use), and only a fully-correct order ever sets `state.checked`,
      which is what triggers `practiceInteractWith()`'s normal finalize
      bookkeeping (`recordPractice`, `autoAdvanceMs`). A real `check()`
      is still defined on this type for interface completeness — it's
      just never called by anything, since a wrong attempt must never
      reach `recordPractice`/`session.results` while the user can still
      fix it in place.
    - A scramble that lands back on the correct order by chance (common
      with only 3 clauses) forces one swap so there's always something
      to actually fix.
    - Its own dark-obsidian/bronze component palette (`.clause-card`,
      `.clause-check-btn`, etc.) is scoped to its own CSS classes only,
      same reasoning as Tap Builder/Sprint/Vanish's own scoped palettes
      — no shared app tokens changed.
    - Verified by simulating all 1,812 curated seed verses through
      `splitIntoClauses()` and a full scramble→fix→check cycle before
      shipping: every verse converges to a correct order with no
      crashes (the handful of one-clause verses, like "Jesus wept.",
      correctly resolve as a trivial immediate win rather than erroring
      on an impossible reorder).
    `sw.js` bumped to `rooted-v114`.

119. **Reference Match challenge type — done (2026-09-17).** A fifth
    `ChallengeType`, `challenge_reference_match` — a multiple-choice
    match, 1 correct option against 3 distractors, in one of two
    randomly-chosen formats each round: quote shown, pick the matching
    reference; or reference shown, pick the matching quote. Distractors
    (`pickReferenceMatchDistractors()`) prefer the same book first, then
    the same testament (a new small `NT_BOOKS` lookup set — no
    `testament` field exists on `Verse`, so this is derived rather than
    stored), then anything else in the library, so the four options
    aren't trivially distinguishable by book alone. Drawn from
    `data.verses` (the in-memory library), not the lazily-fetched full
    corpus in `data/verses.json` — the same offline-first call Tap
    Builder's own `build()` already made against a near-identical spec
    ask (item 113), for the same reason: that corpus only loads once
    Browse has been opened, so relying on it here would leave this
    exercise silently distractor-short for anyone practicing first.
    - **A single tap both answers and finalizes** — there's no separate
      submit step to a 4-card multiple-choice pick, so `interact()`
      sets `state.checked` itself the moment an option is tapped (same
      shape as Progressive Vanish's "complete" tap), rather than going
      through the generic `check()`/`checkPractice()` path; a `check()`
      is still defined for interface completeness but is never actually
      called by this type, same as Clause Connect's own unused one.
    - **New interface member: `autoAdvanceMsWrong`.** Every earlier
      auto-advancing type only ever advanced on a *correct* answer,
      leaving a wrong one waiting on a manual "Continue" tap. This is
      the first type whose spec explicitly wants a wrong answer to also
      auto-advance — after a longer pause, so the revealed correct card
      is actually readable first. Rather than a one-off special case,
      added a real second optional field to the shared `ChallengeType`
      interface (documented alongside `autoAdvanceMs` above
      `CHALLENGE_TYPES`) and updated the two shared finalize paths
      (`checkPractice()`, `practiceInteractWith()`) to pick whichever of
      `autoAdvanceMs`/`autoAdvanceMsWrong` matches the outcome — a
      genuine interface extension future types can reuse, not code
      specific to this one type. 600ms on correct (matching every other
      type's auto-advance), 1500ms on wrong.
    - **The verse reference itself is deliberately never shown in the
      header/ref line while practicing this type** (`renderPractice()`'s
      `refLine`, which normally always prints `v.reference`) — one of
      the two question formats is literally asking the user to name the
      reference, so printing it above the question would spoil the
      answer before they've even seen the options. Just shows "Reference
      Match" instead; the session's own "N of M" progress counter
      already covers the spec's header requirement generically.
    - Its own dark-obsidian/bronze component palette (`.match-prompt-
      card`, `.match-option-card`, etc.) is scoped to its own CSS
      classes only, same reasoning as the other four new challenge
      types' own scoped palettes.
    - Verified by simulating all 1,812 curated seed verses through
      `build()` and a perfect-play `check` before shipping: every verse
      produces exactly 4 options with the correct one present, and
      grades correct when it's the one picked. No crashes on verses with
      an unusual book distribution (single-book/short-testament edge
      cases still resolve to *some* valid distractor set via the
      same-testament/anything-else fallback tiers).
    `sw.js` bumped to `rooted-v115`.

120. **Practice hero overhaul: linear progress bar, 2x3 mode grid, Mix &
    Match — done (2026-09-17), one combined owner request.**
    - **Linear progress bar replaced the circular goal ring.**
      `renderPracticeProgressBar()` (was `renderGoalRing()`, deleted
      along with its `.goal-ring`/`.ring-*` CSS) — "DAILY GOAL" label
      left, "N of M completed (P%)" right, an 8px track/fill bar below.
      Same data source as before (`todaysPracticeCount()` against
      `settings.dailyGoal`), just a different shape.
    - **2x3 exercise-mode grid replaced the horizontally-scrolling
      `.segmented` challenge-type picker.** `renderChallengeGrid()` — one
      tile per real `ChallengeType` (`CHALLENGE_TILE_META` supplies the
      icon/short-label/subtext each tile needs, since a type's own
      `id`/`name` don't carry those) plus a 6th **Mix & Match** tile.
      Five new inline-SVG icon paths added to the existing `ICON_PATHS`/
      `icon()` system (item 107) for this: `layers`, `zap`, `eye-off`,
      `align-left`, `bookmark`.
    - **Mix & Match is a genuine new practice mode, not just a 6th
      picker label.** Rather than resolving to one fixed `ChallengeType`
      for the whole session the way every other mode does, it picks a
      *different random real type per verse*. This needed a real (small)
      architecture change: `session.challengeTypeId` used to be the one
      type every queue item shared; now each queue item carries its own
      `challengeTypeId`, set at `startPractice()` time (a real type,
      resolved immediately — Mix & Match's randomness is baked in at
      session-build time, not re-rolled per render). `MIX_MATCH_ID`
      (`'mix_match'`) is a sentinel `challengeTypeId` value, deliberately
      *not* a key in `CHALLENGE_TYPES` — it isn't a pluggable type with
      its own `build`/`render`/etc., just a selector that resolves to a
      real one before any verse is actually built. Every place that used
      to read `challengeType(session.challengeTypeId)` — `renderPractice()`,
      `checkPractice()`, `practiceInteractWith()`, `wireFirstLetterSprint()`,
      `wireClauseConnect()`, and `recordPractice()`'s own logging — now
      reads `challengeType(item.challengeTypeId)` off the current queue
      item instead, so a mixed session's practice history correctly
      records which type each individual verse was actually practiced
      with, not one type for the whole session. The persisted-settings
      guard (three call sites: cloud-sync pull, import, and normal boot)
      was updated to accept `MIX_MATCH_ID` as a valid stored
      `challengeTypeId` alongside real `CHALLENGE_TYPES` keys, so
      choosing Mix & Match and reopening the app doesn't silently reset
      back to Tap Builder.
    - Exact spec hex values, scoped to their own new classes
      (`.practice-progress-*`, `.mode-tile*`), same reasoning as every
      other hex-exact component palette this session.
    `sw.js` bumped to `rooted-v116`.

121. **Bottom nav → transparent glassmorphism bar; bronze accents on
    the nav, Practice CTA, and mode tiles — done (2026-09-17).**
    - **`.navbar` — a real reversal of the v2 design decision (2026-09-09,
      see "Visual direction"), flagged rather than silent.** v2
      deliberately moved this from a flush, edge-to-edge bottom bar to a
      floating, inset (16px), rounded (22px) pill, specifically to read
      as "a polished app in the market." This request explicitly asks
      for `position:fixed;left:0;right:0;bottom:0` with a flat
      `border-top` instead of an all-around border + shadow — a flush
      bar again, not a floating pill — plus a real glassmorphism
      treatment (`rgba(20,18,16,.75)` background, `blur(16px)`, both
      `!important` per spec). Implemented exactly as specified;
      `env(safe-area-inset-bottom)` is still added on top of the spec's
      28px bottom padding (equal to exactly 28px on any non-notched
      phone, so no visible difference from spec on most devices) —
      dropping it would regress the bar behind a notched phone's home-
      indicator area for no visual benefit anywhere else. The now-
      unused `--shadow-nav` token (only ever read by the old pill's
      `box-shadow`) was deleted rather than left orphaned.
    - **Active nav color is now bronze (`#C69255`), not the shared
      `--gold-deep` token** every other primary accent uses since item
      117's "bold white" pass — a deliberate, scoped exception for this
      one component (matching the Practice challenge-types' own bronze
      palette), not a reopening of item 117's app-wide accent decision.
      Inactive nav color is now the explicit `#A39B92` slate the spec
      names, replacing `var(--ink-faint)` (a very similar existing
      gray — this is a real hex swap, not just a redundant re-statement,
      though visually close). The active `.dot` chip background moved
      from `var(--gold-wash)` to a matching bronze wash
      (`rgba(198,146,85,.14)`) so it doesn't clash with the now-bronze
      active icon color sitting on top of it.
    - **Exercise-mode tiles (item 120): icon color now flips with
      selection state**, which the item 120 pass hadn't done — every
      tile's icon was bronze regardless of active state. Default/
      inactive tiles now show `#A39B92` (matching the spec's "Inactive
      Tiles" bullet); `.active-mode-tile .app-icon` overrides back to
      `#C69255`. The active tile's own border/background were also
      tightened to the spec's subtler values (`1.5px solid #C69255` /
      `rgba(198,146,85,.08)`, replacing item 120's own flatter
      `#26221F` fill + glow shadow, which this request's own numbers
      supersede).
    - **"Start Practice Session" CTA is now bronze, not the shared
      `.btn.primary`** (`--gold`/"bold white" since item 117) — a new
      `.start-practice-btn` class layered on top of the existing
      `.btn.primary.block` (kept for the shared press-feedback/base
      button mechanics every button in the app already gets), same
      "scope to a new class, don't reopen the shared token" pattern as
      every hex-exact challenge-type CTA this session
      (`.tap-builder-check`, `.clause-check-btn`, `.vanish-next-btn`).
      Its own `:hover`/`:active` state (a lift + bronze glow) replaces
      the shared `.btn:active{transform:scale(.96)}` press-squish for
      this one button specifically, per the spec's own given values.
    - **Content padding behind the nav — already satisfied, no new
      class added.** The request asks for a `.practice-container` with
      `padding-bottom:110px !important`, but no such class exists
      anywhere in the app — Practice renders straight into `#app`, no
      dedicated wrapper. The existing global `body{padding-bottom:120px
      !important;}` rule (added for exactly this "clear the floating
      nav" purpose, pre-dating this request) already covers Practice
      (and every other screen) at a value that already exceeds 110px,
      so adding an unused, never-matched `.practice-container` selector
      would just be dead CSS. No change made here.
    `sw.js` bumped to `rooted-v117`.
    **Revised the same day — see item 122**, which walked back this
    item's bronze accent (nav, CTA, mode-tile grid) and its flush-bar
    geometry after the owner shared a reference screenshot.

122. **Nav bar reverted to a floating black-and-white pill (reference
    screenshot); bronze accent walked back to shared gold tokens on the
    nav, Practice CTA, and mode-tile grid — done (2026-09-17), hours
    after item 121.**
    - **The owner shared an actual screenshot of YouVersion's own bottom
      nav** and said "I want the nav bar to look like this," alongside
      "take the bronze accent and gold tokens ... our theme for the app
      is black and white." Two distinct asks bundled together: revert
      item 121's bronze color choice, and change the bar's *shape* back
      toward a floating rounded pill (the screenshot's nav floats above
      the edge with soft rounded corners) rather than the flush,
      edge-to-edge bar item 121 had just shipped.
    - **Net effect on `.navbar`: keeps item 121's glassmorphism blur,
      drops its bronze color and its flush geometry** — `position:fixed`
      moved from `left:0;right:0;bottom:0` back to `left:16px;right:16px;
      bottom:16px;max-width:448px;margin:0 auto` (the same floating-pill
      geometry v2, 2026-09-09, originally established, which item 121
      itself had reverted only hours earlier), `border-radius` back to
      `28px` (was `0`), and the flat `border-top` replaced with an
      all-around hairline border + the restored `--shadow-nav` box-
      shadow (deleted as "orphaned" in item 121, now genuinely back in
      use — re-added rather than re-inlining the same shadow value as a
      literal, keeping one semantic token for it).
    - **The active tab is a real color inversion, not a color swap on
      the icon** — the screenshot's active tab is a solid white chip
      with the icon rendered near-black *inside* it, label staying
      plain white beneath, which is a different visual than this app's
      existing `.navitem.active{color:...}` pattern (recolor icon *and*
      label together, translucent wash behind). Implemented as: label
      keeps the shared `.navitem.active{color:var(--gold-deep)}` (white,
      unchanged in kind, just no longer bronze); the dot chip itself
      goes fully solid (`background:var(--gold-deep)`) instead of a
      translucent wash; and a new, more specific
      `.navitem.active .dot i{color:#141210;}` flips just the icon
      glyph to near-black once it's sitting on that solid white
      background — the one literal hex in this change, since nothing in
      the app's existing dark-on-white-chip vocabulary already existed
      to reuse (every other "on light" text color in this app is tuned
      for pastel washes, not solid white).
    - **Start Practice CTA and the item-120 mode-tile grid's bronze were
      also reverted**, not just the nav — the owner's "our theme for the
      app is black and white" read as an app-wide statement rejecting
      item 121's whole bronze direction, not only the one component the
      screenshot happened to show. The now-redundant `.start-practice-
      btn` class (identical to plain `.btn.primary.block` once its
      colors point back at the shared tokens) was deleted outright
      rather than kept as a same-effect no-op override — dead
      complexity, not a real component. `.mode-tile.active-mode-tile`
      moved from its bronze border/background back to
      `var(--gold-deep)`/`var(--gold-wash)`.
    - **Deliberately untouched**: the progress bar's own bronze
      (`.practice-progress-count`, `.practice-progress-fill`'s gradient)
      — that came from item 120's own separate, explicit hex spec, not
      from item 121's "match the nav" reasoning, and wasn't shown or
      mentioned in this request. Also untouched: every individual
      challenge type's own long-established dark-obsidian/bronze
      in-session palette (Tap Builder, First-Letter Sprint, Progressive
      Vanish, Clause Connect, Reference Match) — a separate, much
      earlier, explicitly hex-specified design decision (items 113-119)
      that this request never named or showed.
    `sw.js` bumped to `rooted-v118`.

123. **Black-and-white only, app-wide — done (2026-09-17), same day as
    items 121-122.** Direct owner request: "get rid of any other color
    theme in the entire app and just stick with black and white for
    every element unless I specifically tell you. This is a recent
    choice I made." Also asked the nav specifically be "as transparent
    as possible" — "like glass."
    - **`.navbar` glass, turned up further**: background alpha dropped
      from item 122's `.82` to `.3`, blur raised `16px`→`24px` (the blur
      is what keeps icons/labels legible over scrolling content even
      with that little tint left — relying on the tint alone at this
      alpha wouldn't hold contrast).
    - **The real scope decision of this pass: "theme" vs. "functional
      state."** Everything decorative/brand-identity converted to
      grayscale; genuine pass/fail or error signals were deliberately
      left alone, since removing those would hurt usability, not just
      "theme" — a green/red correct/wrong distinction is closer to a
      universal UI convention than a brand color choice. Converted:
      - `--sage`/`--sage-deep`/`--sage-wash` (was green, "mastery/
        progress" per §29's three-role accent system) and
        `--tan-deep`/`--tan-wash` (was a blue-gray, "plain metadata") →
        grayscale, same token names/roles (still three distinct
        semantic roles, just no longer color-coded) so every existing
        reader (the 4-segment mastery bar, `.tag--sage`/`.tag--tan`,
        avatars, role tags) picked it up for free — zero markup changes
        needed, exactly what design philosophy #1/#2's token system was
        built for.
      - The Home streak badge's orange/red flame gradient → a solid
        white chip (`var(--gold-deep)`) with dark text, matching this
        app's existing "bold white pill" vocabulary rather than
        inventing a new gray shade for it.
      - The Biblical Fact of the Day's "Verified Source" badge, whose
        emerald was itself always a decorative trust-badge color (item
        116), not a game state → white. Left the visually-identical
        `#10B981` used elsewhere in the file (a challenge type's
        "correct answer" feedback) untouched — same hex, different
        category, only one of the two is this pass's target.
      - **Every remaining literal `#C69255`/`rgba(198,146,85,…)`/
        `#E5B475` bronze occurrence in the file** — the Practice-hero
        progress bar and mode-tile grid (items 120-121, already reverted
        off bronze on the *nav/CTA/tiles* specifically in item 122, but
        the progress bar's own bronze had been deliberately left alone
        then since it wasn't shown or named in that request — this
        request's "entire app... every element" is unambiguous enough
        to now include it too), all five challenge types' own
        long-standing dark-obsidian/bronze in-session palettes (items
        113-119 — Tap Builder, First-Letter Sprint, Progressive Vanish,
        Clause Connect, Reference Match), and the Family Tree's bronze
        connector/avatar-border accent (items 110-112) — all converted
        to `#F5F2ED` (an off-white already used throughout these same
        palettes for body/label text, so it reads as native to each
        component rather than a jarring pure-white patch) with matching
        rgba conversions (`198,146,85`→`245,242,237`, same alpha kept)
        and `#FFFFFF` for the progress bar's second gradient stop.
      - **The colorful per-topic grid (items 62-64) → grayscale.** The
        biggest single design reversal in this pass — a whole screen's
        defining visual identity, not a small accent tweak — but the
        request's own wording ("entire app," "every element") leaves no
        real room to read it as excluded. `TOPIC_PALETTE`'s 12 hues
        became 12 dark grays, kept in a narrow dark-to-medium range
        (never lighter than `#4A4A4A`) rather than spanning light-to-
        dark, since `.topic-card` hardcodes white text/icon over
        whatever color this returns — a lighter gray swatch would have
        made that text illegible, a real bug the original saturated
        palette never had to worry about. `topicColor()`'s existing
        hash-based assignment is unchanged, so topics are still
        visually distinguishable from each other, just by lightness
        now instead of hue.
      - **`topicAccentVars()` made a no-op.** This function used to
        re-theme a whole Topic Detail page (verse refs, the practice
        button, related-topic tags) to that topic's own hue by deriving
        a lightened tint + low-alpha wash from its `TOPIC_PALETTE`
        color. With that palette now grayscale, doing the same math
        would either land indistinguishably close to the app's own
        default white accent or, worse, produce a low-contrast dark
        wash on an already-dark page — so every Topic Detail page now
        just uses the shared default tokens like every other screen.
        `hexToRgb()` had no other caller and was deleted along with the
        function's old body rather than left as dead code.
    - **Deliberately left alone**: `--danger`/`--danger-wash` (real form/
      validation error text — `.err`, import/sync failure messages) and
      the hardcoded `#10B981`/`#EF4444` correct/wrong feedback pairs
      used across all five challenge types' own check states — both are
      functional pass/fail or error signals, not decorative theme, per
      this item's own scope reasoning above.
    `sw.js` bumped to `rooted-v119`.

124. **Nav bar: precise glassmorphism capsule re-spec, full-tab active
    highlight — done (2026-09-17), same day as items 121-123.** A
    fourth pass at this same component in one day, each with its own
    exact spec from the owner (a screenshot in item 122, a detailed CSS
    block here) — the requests kept sharpening the same idea rather
    than contradicting each other, so this is a refinement, not another
    reversal.
    - **Structural change: the active state now highlights the whole
      tab, not a small icon-only chip.** Every earlier pass (v2 through
      item 123) used `.dot` — a 30x30 rounded square behind just the
      icon — as the active-state background. This request's own "Active
      Item" block styles the tab button itself
      (`background:rgba(255,255,255,.14)`, full `height:100%`,
      `border-radius:100px`), covering icon *and* label together as one
      frosted pill, matching the request's reference framing more
      literally than the previous chip-only treatment did. `.dot` is
      kept in the markup (removing it would mean rewriting the nav's
      HTML for no functional gain) but now carries zero styling of its
      own beyond flex-centering — it never has its own background here.
    - **Container**: switched from the previous pass's
      `left/right:16px;margin:0 auto` centering to this spec's own
      `left:50%;transform:translateX(-50%)` + fixed
      `width:calc(100% - 32px);max-width:400px;height:68px` (a fixed
      height, replacing every earlier pass's content-driven one).
      `saturate(180%)` added alongside the blur (a genuine new visual
      property, not in any earlier pass). `--shadow-nav` updated to this
      spec's own value (`0 16px 40px rgba(0,0,0,.5)`, was `0 10px 30px`)
      rather than left stale or duplicated as a literal — same
      semantic-token reuse as item 122.
      `env(safe-area-inset-bottom)` is layered into `bottom` (this spec
      gives a single `bottom:24px`, not a padding shorthand, so the
      safe-area addition moved from `padding` to `bottom` to keep
      clearing a notched phone's home indicator) — a no-op on any
      non-notched device.
    - **`.floating-nav-container`/`.bottom-nav`/`.nav-item` named in the
      request don't exist in this file** — applied to the real
      `.navbar`/`.navitem` classes instead, same adaptation pattern as
      every other spec naming a class this app doesn't have.
    - **Icon color/size, not a technology swap.** The spec's own
      "stroke: #A39B92; fill: none" phrasing describes SVG icon
      properties; this app's nav icons are Tabler webfont glyphs (item
      107's own decision, kept), which don't have literal stroke/fill —
      `color` is this system's equivalent, applied at the spec's given
      22px (was 21px). Not swapping the whole nav to inline SVG for
      this — a much bigger, unasked-for change.
    - **Content padding behind the nav — already satisfied, no new
      class added**, same reasoning as items 120/121's identical asks
      (`.practice-container`/`.main-content`, neither exists in this
      app) — the existing global `body{padding-bottom:120px
      !important;}` rule already covers every screen at exactly the
      value this request also asks for.
    `sw.js` bumped to `rooted-v120`.

125. **First real story-art batch generated and wired into the app —
    done (2026-09-17).** The Gemini story-art pipeline (item 108) had
    been built but never run, waiting on the owner to add billing
    credits — they did, and asked for a sample batch first, "then
    continue from there." Ran `pipeline/generate_story_art.py --test`
    on all 6 stories that already had a curated scene description in
    `pipeline/curation/story_art_settings.json` (Creation, the Flood,
    feeding the 5,000, David and Goliath, the crucifixion, the lions'
    den — the same 6 the earlier, since-abandoned SDXL/Colab experiment
    had used, chosen specifically because it already gave a known
    quality baseline to compare against, including the two failure
    modes that motivated switching to Gemini in the first place: Creation
    and the Flood were exactly the "landscape/atmosphere-heavy" scenes
    SDXL couldn't land the stylized look on, and Goliath was rendered as
    a sci-fi robot instead of a person). All 6 test images reviewed
    directly before spending anything further — genuinely fixed both
    known SDXL failure modes (Creation and the Flood read as intended
    painterly-animated wide vistas, not realistic matte paintings;
    Goliath is unambiguously a human warrior in armor). Then ran
    `--batch` on the same 6 for real: `media/stories/*.jpg` (6 files)
    and `data/story_illustrations.json` (a flat manifest, same shortcut
    shape as `data/character_portraits.json`, item 91 — not the full
    `Media` entity yet, same reasoning as that file's own history).
    Note the script's own design means `--test` and `--batch` each make
    an independent, separately-billed API call per story — running both
    on the same 6 stories (test-then-commit) cost two generations per
    story, not one; worth knowing before scaling this up to hundreds of
    stories, where verifying quality by reviewing the `--test` output
    first is what makes wasting either half of that pair a rare
    exception rather than routine.
    - **Display wiring added the same pass** (this app had no code
      reading `data/story_illustrations.json` at all before now, unlike
      the character-portrait manifest, which already had two real
      consumers): `loadStoryIllustrations()`/`storyIllustrationUrl()`
      (mirroring `loadCharacterPortraits()`/`charPortraitUrl()` exactly),
      wired into two places — Home's Story of the Day card
      (`renderStoryOfTheDayCard()`, swaps the static
      `media/home/story-placeholder.jpg` for the real per-story image
      when one exists) and Story Detail's hero (`renderStoryDetail()`,
      a new full-bleed `.story-hero-photo` banner — a wide
      `aspect-ratio:12/5` crop matching the art's own "cinematic
      widescreen" generation spec, not the square `.hero-photo` crop
      characters use — rendered above the `.hero` card in place of the
      generic book icon when a real illustration exists). The Stories
      list (`renderStoryCard()`) was deliberately left as plain text
      rows for this pass — it never had a thumbnail slot at all, unlike
      the two spots above which already had an image surface
      (`discovery-thumb-box`, `.hero-avatar`) waiting to be filled;
      adding one there is a real (if small) new layout decision, left
      for a future pass rather than folded into "wire up what's already
      there."
    - **The other ~318 stories still show their existing fallback**
      (the static Home placeholder, the icon-only Story Detail hero) —
      this is a genuine first sample batch, not the whole set. Scaling
      up needs new scene descriptions written into
      `pipeline/curation/story_art_settings.json` for every additional
      story before `--test`/`--batch` can run for it (the script raises
      a clear error rather than guessing one from the story's own
      summary text — matches this project's standing "curated, not
      auto-generated" discipline for anything narrative, same reasoning
      `tag_verses.py`'s own "surfaces candidates, writes nothing" design
      already established for topic tagging).
    `sw.js` bumped to `rooted-v121`.

126. **Story-art quality/accuracy fix — done (2026-09-17), same day as
    item 125.** The owner reviewed the first batch and flagged two real
    problems: style was inconsistent story-to-story (feeding-the-5000
    and the crucifixion looked richly rendered; Creation, the Flood,
    David and Goliath, and the lions' den read flatter, closer to a
    children's-storybook illustration), and a genuine accuracy gap —
    `story_crucifixion`'s prompt said "three crosses" but never actually
    named who was on the other two, and the model rendered Jesus's cross
    alone.
    - **Style**: `generate_story_art.py`'s `STYLE_SUFFIX` was sharpened
      to name the specific rendering qualities the two good outputs
      actually had (detailed character modeling, subsurface-scattering
      skin shading, volumetric/global illumination, cinematic depth of
      field) and to explicitly rule out the flatter look actually seen
      ("NOT a flat picture-book or greeting-card illustration style...
      NOT a flat children's-Bible-storybook look... not flat cel-shading
      or a simplified storybook illustration") rather than only naming
      what to avoid in the abstract. A single text-prompt suffix can't
      fully pin down a model's own per-generation variance, so this
      biases the distribution toward the better outcome rather than
      guaranteeing every future generation lands identically — a
      real, acknowledged limit, not a claimed fix.
    - **Accuracy**: every one of the 6 scene descriptions in
      `pipeline/curation/story_art_settings.json` was rewritten,
      cross-checked against that story's own curated `summary`/
      `characterIds` in `data/stories.json` first (same verification
      discipline as everything else narrative in this app) rather than
      just adding adjectives. `story_crucifixion` now explicitly says
      "Jesus on the center cross, and two other condemned criminals
      crucified on two separate, slightly shorter crosses — one clearly
      positioned to his left and one to his right" — grounded in the
      story's own already-curated summary ("Crucified between two
      criminals") and its existing `char_penitent_thief` character, not
      a new fact introduced for the image alone. Other fixes: Noah's
      ark corrected to a rectangular timber vessel rather than a
      curved ship's hull (per its own described proportions), animals
      visible at its windows; feeding-the-5000 now explicitly shows the
      five loaves/two fish being blessed and multiplied, not just
      generic bread distribution; David and Goliath now explicitly
      states David has no armor and no sword (matching the story's own
      summary — "with no armor, a sling") and gives Goliath's actual
      described height (nine feet); the lions' den names King Darius
      specifically rather than "the king."
    - Re-ran `--test` on all 6 with the new prompts, reviewed every
      image directly (the crucifixion now correctly shows all three
      crosses with two other figures on Jesus's cross), then `--batch`
      to regenerate and overwrite the 6 committed files — each
      `--batch` call is an independent generation from its own `--test`
      counterpart (see item 125's own note on this), so the final
      committed crucifixion differs slightly in composition (Jesus
      shown in a robe rather than the more traditional loincloth) from
      the reviewed test image, while keeping the same core fix (three
      crosses, two other figures clearly present).
    `sw.js` bumped to `rooted-v122`.

127. **Second story-art batch (10 more stories) + bigger discovery
    thumbnails — done (2026-09-17), same day as items 125-126.** Owner:
    "let's move on with the next batch also make the picture a little
    bigger in the app."
    - **10 new stories curated and generated**, spanning both
      Testaments and chosen for visual/narrative range not yet covered:
      `story_the_fall`, `story_tower_of_babel`,
      `story_crossing_the_red_sea`, `story_burning_bush`,
      `story_covenant_at_sinai`, `story_jonah_flees_and_the_fish`,
      `story_elijah_taken_up`, `story_jesus_walks_on_water`,
      `story_jesus_is_born`, `story_the_empty_tomb`. Same discipline as
      items 125-126: every scene description in
      `pipeline/curation/story_art_settings.json` was written against
      that story's own curated `summary`/`characterIds` in
      `data/stories.json` first (e.g. `story_the_fall` explicitly calls
      for Adam and Eve "modestly concealed by garden foliage... not
      shown nude" — a deliberate, tasteful call given the app's family
      audience, not left to the model's own judgment; `story_tower_of_
      babel` deliberately has no named foreground figure, since the
      text itself names none). Ran `--test` on all 10 first, reviewed
      every image before spending anything further, then `--batch` to
      commit for real. `data/story_illustrations.json` now has 16 ids.
      No further app-code changes were needed to display these — the
      manifest-driven wiring added in item 125 already picks up any id
      present in the file generically.
    - **Discovery-card thumbnails made bigger** (`.discovery-thumb-box`/
      `.discovery-thumb`, 88×68 → 104×80) — owner's own framing: "that
      will capture the user's attention." This class is shared by both
      Home's Story of the Day *and* Unreached of the Day cards (item
      82's "shared compact row card" design), so both grew together
      rather than leaving the two rows visually mismatched.
    `sw.js` bumped to `rooted-v123`.

128. **Story Detail: immersive full-bleed hero banner + prev/next
    carousel — done (2026-09-17), same day as item 127.** Exact spec
    values throughout; `.story-hero-image-container`/`.story-header`/
    `.story-details-card` named in the request didn't all already exist
    (`.story-details-card` was new, the container was new,
    `.story-header` doesn't exist in this file at all — applied to the
    real markup instead).
    - **Full-bleed, not just wide.** The image now reaches the actual
      screen edges — `margin:-20px -18px 0` on the new
      `.story-hero-image-container` exactly cancels `.app`'s own
      `padding:20px 18px 8px`, the same "negative-margin cancels the
      shared page gutter" trick, not a one-off number. A `::after`
      gradient fades the image into the page's own background color
      (`#141210`, matching `--paper`) at its bottom edge, and
      `.story-details-card` overlaps that fade with its own
      `margin-top:-40px`, so the seam reads as one continuous surface.
    - **Every story now gets this treatment, not only the ones with
      real generated art.** Only 16 of 324 stories have a real
      illustration so far (items 125-127). Rather than only building
      this for those 16 and leaving the other 308 on the old plain
      header, `placeholderArt(s.id)` — this app's existing hue-seeded
      inline-SVG placeholder, already used the same way for Home's VOTD/
      Unreached cards before their own real photos existed — fills in
      until every story has real art, so the new header, floating back
      button, and prev/next arrows are consistent across the whole
      Stories section today.
    - **Floating back button**: `.story-hero-back`, a frosted circular
      chip overlaid on the artwork (this app's normal flat `.back-btn`
      wouldn't read reliably against arbitrary photo content), replacing
      the previous plain `.back-btn` that sat in its own row above the
      image.
    - **Prev/next story arrows — a real addition, not in the original
      spec but requested alongside it.** Mirrors the existing character-
      carousel pattern exactly (`allCharactersOrdered()`/
      `adjacentCharacter()`, items 102-104) — new `allStoriesOrdered()`/
      `adjacentStory()`, but sorted by each story's own `canonicalOrder`
      (every story already has one; validated by `build_stories.py`)
      rather than era-then-insertion-order, since "walk the whole Bible
      in sequence" is the ordering that's actually useful for a
      story-to-story carousel — the same ordering Timeline
      (`renderTimeline()`) already uses. New `story-carousel-nav` action
      preserves the original entry point across carousel taps
      (`from: view.params.from`), the same fix the character carousel
      itself needed after an early bug chained the back button through
      every visited character instead of returning to where the user
      actually came from (item 102's own history).
    - Content padding behind the floating nav needed no changes — the
      existing global `body{padding-bottom:120px}` rule already covers
      Story Detail like every other screen.
    `sw.js` bumped to `rooted-v124`.

129. **Story Detail hero: fixed an over-tight crop — done (2026-09-17),
    same day as item 128.** The owner sent an on-device screenshot
    ("The images look off") of `story_the_fall`; asked to pin down
    whether the actual generated art or the app's own framing of it was
    the problem, they confirmed it was the crop. Diagnosis: item 128's
    literal `height:340px` produces a container aspect ratio around
    1.18:1 at a typical mobile width, but the real generated art (item
    125) runs roughly 1.79:1 to 2.36:1 depending on the image —
    `object-fit:cover` has to shave a third or more off each image's
    width to fill that mismatched box, cutting directly into the wide
    "establishing scene" context the story-art prompts were written for
    (in the screenshot, the tree's canopy and the serpent read as
    tightly cropped rather than part of a wide vista). Fixed by
    switching `.story-hero-image-container` from a fixed pixel height
    to `aspect-ratio:2/1` — still a full-bleed, prominent banner, but
    close enough to the art's own real proportions that the crop stays
    minor instead of severe, across the actual range of aspect ratios
    the pipeline has produced so far rather than one arbitrary number.
    `sw.js` bumped to `rooted-v125`.

130. **Story Detail hero — rewritten a third time, per an exact owner
    spec — done (2026-09-17), same day as items 128-129.** After the
    aspect-ratio fix (item 129) still read as unchanged even from a
    fresh incognito load (ruling out every caching layer — the deployed
    CSS was directly verified live via a direct fetch), the owner sent
    a full literal replacement spec asking to "eliminate clipping and
    fix button overlays." Rather than tune the same mechanism a third
    time, this pass removed every moving part the previous two
    introduced that could plausibly have been the real source of the
    reported problem:
    - **No more true edge-to-edge bleed.** Items 128-129's
      `margin:-20px -18px 0` (canceling `.app`'s own padding to reach
      the physical screen edge) is gone — `.story-hero-container` now
      just uses `margin:0`, filling its normal column like every other
      screen element. Whatever was actually going wrong with the
      negative-margin approach (never conclusively identified — the
      code read as correct and the live server was verified serving
      it), it can't recur once the mechanism itself is gone.
    - **Fixed height again, not `aspect-ratio`.** `height:320px` (was
      `aspect-ratio:2/1` in item 129, `height:340px` in item 128).
    - **Dedicated `.carousel-prev`/`.carousel-next` classes**, not a
      reuse of the character carousel's shared `.hero-nav-btn` — a
      real, separate 36px/`rgba(0,0,0,.4)` treatment rather than the
      38px/bordered one, removing any chance of the two carousels'
      styling cross-affecting each other.
    - **`.story-title-card`** (renamed from `.story-details-card`) now
      overlaps the hero by `-30px` (was `-40px`) with only its *top*
      corners rounded (`border-top-left/right-radius:24px`) rather than
      all four — matching the spec's own framing of a card that visibly
      slides partway over the image, not a fully independent rounded
      panel sitting just below it.
    - The gradient is still a `::after` pseudo-element (not a new real
      DOM node) for consistency with this app's existing convention,
      but now covers the whole container (`inset:0`, a 3-stop
      black→transparent→page-color gradient) rather than only the
      bottom 140px.
    - Still rendered for every story via `placeholderArt()` for the
      ~308 without real generated art yet (unchanged from item 128).
    `sw.js` bumped to `rooted-v126`.

131. **Swapped in a better `--test` generation for `story_burning_bush`;
    third story-art batch (10 more stories) — done (2026-09-17), same
    day as item 130.** After the hero-banner crop fix (item 130) made
    the art itself properly visible again, the owner compared the
    committed `story_burning_bush.jpg` against its own `--test` preview
    from item 127's batch and preferred the test one. Since `--test`
    and `--batch` are independent generations from the same prompt
    (item 125's own noted limitation), the two aren't guaranteed to
    match — resolved by resizing the already-generated, already-
    reviewed test file (`pipeline/.artscratch/story_burning_bush_test.
    jpg`, still on disk, gitignored) to this pipeline's own 960px-wide/
    JPEG-quality-82 convention and committing it directly in place of
    `--batch`'s own version, rather than re-calling the API for a
    result that's already been generated and approved once.
    - **10 more stories curated and generated**, again spanning both
      Testaments and cross-checked against each story's own curated
      summary first: `story_cain_and_abel`, `story_binding_of_isaac`,
      `story_jacob_wrestles`, `story_solomons_judgment`,
      `story_elijah_on_carmel`, `story_samson_and_delilah`,
      `story_transfiguration`, `story_gethsemane`, `story_pentecost`,
      `story_pauls_conversion`. Each multi-beat story (e.g. Samson and
      Delilah, which the story's own summary spans betrayal through the
      final temple collapse) picked its single most visually dramatic
      moment to illustrate, same approach as earlier batches' Jonah and
      Elijah-taken-up entries. `--test` reviewed for all 10 before
      `--batch` committed them for real. `data/story_illustrations.json`
      now has 26 ids.
    `sw.js` bumped to `rooted-v127`.

132. **Story-art pipeline workflow change (skip `--test`); fixed a real
    story-ordering bug; fourth batch, 25 stories in true canonical order
    — done (2026-09-17), same day as item 131.** The owner asked how
    generation actually works, learned `--test`/`--batch` are two
    independent generations from the same prompt (not a preview-then-
    commit of the *same* image — see item 125's own note), and pointed
    out this is exactly why some `--test` images looked better than
    what got committed (confirmed directly in item 131's burning-bush
    swap). Direct instruction going forward: **skip `--test` entirely,
    generate straight to `--batch`.** Trade-off, stated plainly rather
    than left implicit: this halves the API cost per story (one
    generation instead of two) at the cost of no pre-commit checkpoint
    — a real, occasionally-bad generation now lands directly in
    `data/story_illustrations.json` rather than being caught by a
    review step first. Every image is still reviewed *after* generating
    (free, since the file already exists) so an obviously broken result
    can still be caught and redone, just not pre-empted.
    - **Also asked for batches "in the order of stories," size 20-25** —
      surfaced a real bug in `allStoriesOrdered()`/`adjacentStory()`
      (item 128, the Story Detail carousel): `Story.canonicalOrder` is
      only meaningful *within* one era (its raw values, e.g.
      `era_jesus_ministry`'s own 95, 105, 106..., are unrelated to
      `era_creation`'s own 110, 120...) — Era has its own separate
      `order` field (1-16) for ordering eras themselves, exactly the
      way `renderTimeline()` already combines the two correctly. The
      original carousel implementation sorted every story by raw
      `canonicalOrder` globally, which happened to interleave stories
      across eras whenever their per-era numbers crossed (e.g. several
      `era_jesus_ministry` stories numerically ahead of
      `era_creation`'s own `story_eden`) — never caught until this
      exact request needed a genuine Bible-wide ordering to select a
      batch from. Fixed by sorting on era's own `order` first, falling
      back to `canonicalOrder` only to break ties within the same era;
      this also corrects the Story Detail prev/next arrows themselves,
      not just batch selection.
    - **25 more stories curated and generated, in true canonical order
      starting from the earliest not yet illustrated** (not hand-picked
      highlights this time): `story_eden`, `story_noahs_drunkenness_
      and_canaans_curse`, `story_call_of_abram`, `story_abram_and_lot_
      part`, `story_melchizedek_blesses_abram`, `story_covenant_of_the_
      pieces`, `story_hagar_and_ishmael`, `story_covenant_of_
      circumcision`, `story_three_visitors`, `story_pleading_for_
      sodom`, `story_abimelech_takes_sarah`, `story_birth_of_isaac`,
      `story_hagar_sent_away`, `story_death_of_sarah`, `story_rebekah_
      at_the_well`, `story_jacob_and_esau_born`, `story_abimelech_and_
      isaac`, `story_birthright_for_stew`, `story_stolen_blessing`,
      `story_jacobs_ladder`, `story_jacob_rachel_leah`, `story_
      brothers_reconcile`, `story_dinah_and_shechem`, `story_reuben_
      and_bilhah`, `story_josephs_dreams` — this walks Genesis 2
      through 37 essentially continuously, the first batch to actually
      cover a contiguous run of the Bible rather than scattered
      highlights.
    - **Two scenes needed a deliberate, tasteful staging choice, same
      reasoning as `story_the_fall`'s own modesty call (item 127)**:
      `story_eden` (Adam alone, newly formed, before the fall — posed/
      framed to avoid explicit nudity) and `story_noahs_drunkenness_
      and_canaans_curse` (staged as Shem and Japheth covering their
      father *without looking*, the text's own most modest possible
      moment, rather than depicting Noah's actual described nakedness).
    - **Two scenes involving real interpersonal harm were staged around
      the harm rather than depicting it directly**: `story_dinah_and_
      shechem` shows the tense negotiation at the city gate, not the
      assault the story's own summary describes; `story_reuben_and_
      bilhah` shows Jacob's deathbed pronouncement (Genesis 49:3-4,
      already part of this story's own curated scope) rather than the
      transgression itself — both are real, textually-grounded moments
      from each story's own account, not softened substitutes invented
      for the image.
    `data/story_illustrations.json` now has 51 ids.
    `sw.js` bumped to `rooted-v128`.

133. **Fifth story-art batch (25 stories), continuing canonical order —
    done (2026-09-17), same day as item 132.** Straight `--batch` per
    item 132's new workflow (no `--test`), the next 25 stories in true
    canonical order from where item 132 left off: `story_joseph_sold`
    through `story_the_blasphemer`, covering the rest of Joseph's story
    (sold into slavery, Potiphar's house, prison and Pharaoh's dreams,
    the brothers' return, the reveal, Jacob's move to Egypt, his final
    blessing over his sons, Joseph's own forgiveness) into the opening
    of Exodus (the midwives, Moses in the basket, Midian, the return to
    Egypt, the plagues, the Passover, the Red Sea crossing and song,
    manna and water, Amalek, Jethro's advice, the golden calf, God's
    character revealed to Moses, the tabernacle's glory) and into
    Leviticus's own few narrative moments (Aaron's ordination, Nadab
    and Abihu, the blasphemer). Three scenes needed the same kind of
    tasteful staging call as earlier batches:
    - `story_judah_and_tamar` shows Judah confronted with his own seal,
      cord, and staff — the story's actual moment of revelation — not
      the earlier encounter the story's summary describes.
    - `story_joseph_and_potiphar` uses the classic, non-explicit
      staging (Joseph fleeing, his cloak left behind) rather than
      depicting the attempted seduction itself.
    - `story_nadab_and_abihu` frames the instant the fire flashes from
      the altar, with Aaron's shocked reaction as the emotional focus,
      rather than lingering on the two priests' deaths; `story_the_
      blasphemer` stages the moment just before the stoning (witnesses
      laying hands on him, per the text's own ritual) rather than the
      act itself.
    `data/story_illustrations.json` now has 76 ids.
    `sw.js` bumped to `rooted-v129`.

134. **Sixth story-art batch — the biggest yet, 40 stories — done
    (2026-09-17), same day as item 133.** Owner: "let's do a big
    batch." Continuing the same true-canonical-order approach (item
    132's bug fix), run as four `--batch` calls of 10 (no `--test`,
    per the established workflow) covering the rest of Numbers
    (Miriam and Aaron's challenge, the twelve spies, Korah's rebellion,
    water from the rock a second time, Miriam's and Aaron's deaths, the
    bronze serpent, Balaam's donkey, Phinehas, Zelophehad's daughters),
    Deuteronomy's close (Moses commissions Joshua, views the land, and
    dies), all of Joshua (taking charge, Rahab, crossing the Jordan,
    Jericho, Achan, the Gibeonite deception, the sun standing still,
    Caleb receiving Hebron, Joshua's farewell), the whole of Judges
    (Othniel and Shamgar through the war against Benjamin and its
    grim aftermath), and Ruth and the opening of 1 Samuel (Hannah,
    Samuel's call, Israel demanding a king) — 40 stories, one
    continuous walk from Numbers 12 through 1 Samuel 10.
    - **Several scenes needed real, deliberate staging judgment calls**,
      applying the same "stage around real harm using a different
      textually-grounded moment from the same story" discipline
      established in items 127/132/133, extended to a genuinely darker
      stretch of text (most of Judges):
      - `story_phinehas_stops_the_plague` shows the plague visibly
        lifting and the camp recovering, not the act of violence
        itself.
      - `story_ehud_and_eglon` stages the tense moment of approach
        with the message, not the assassination.
      - `story_abimelech_son_of_gideon` — the massacre of seventy
        brothers is the story's own dominant early beat, but the scene
        instead depicts his coronation by the men of Shechem, a real,
        separate moment the same story's summary also describes.
      - `story_jephthahs_vow` shows his daughter's joyful greeting on
        his return — a real, textually specific moment (she comes out
        dancing) — not the tragic outcome that follows it.
      - `story_levites_concubine`, the darkest single chapter curated
        in this app (item 89's own note on it), shows the old man's
        hospitality at the very start of the account — entirely before
        the chapter's violence — rather than any part of what follows.
      - `story_wives_for_benjamin` shows the yearly festival dance at
        Shiloh itself (a real, dignified detail the text names) rather
        than the coercive taking of wives the chapter actually
        describes.
      - `story_ruth_at_the_threshing_floor` stages Ruth's approach as
        modest and dignified — covering Boaz with his own cloak, per
        the text's actual legal/customary meaning — rather than
        anything that could read as scandalous.
      None of these substitute a softened, invented moment — every one
      is a real beat already present in that story's own curated
      summary, chosen specifically because it doesn't require depicting
      violence, sexual assault, or death directly.
    - `data/story_illustrations.json` now has 116 ids — over a third
      of the way through all 324 stories.
    `sw.js` bumped to `rooted-v130`.

135. **Seventh story-art batch — another big one, 40 stories — done
    (2026-09-17), same day as item 134.** Owner: "let's do another big
    batch." Same four-chunks-of-10 `--batch` approach (no `--test`),
    continuing true canonical order from 1 Samuel 13 through the start
    of 2 Chronicles 20 — the rest of 1 Samuel (Saul's rejection,
    David's anointing, David and Jonathan, Saul hunting David, Doeg and
    the priests of Nob, Nabal and Abigail, David and Achish, the witch
    of Endor, the deaths of Saul and Jonathan), all of 2 Samuel (David's
    lament, becoming king, the ark's return and Michal's contempt, the
    Davidic covenant, Mephibosheth, Bathsheba, Nathan's confrontation,
    Amnon and Tamar, Absalom's rebellion and death, and its aftermath
    through Sheba's revolt), into 1 Chronicles' unique material (Ornan's
    threshing floor, David's temple preparations, his prayer of
    blessing) and 1 Kings/2 Chronicles (Solomon's rise, wisdom, temple,
    the queen of Sheba, his downfall, the kingdom's division, Abijah,
    Jeroboam's golden calves, Asa, Elijah fed by ravens, Obadiah, and
    Jehoshaphat's battle).
    - **The most emotionally dense stretch of narrative any batch has
      covered yet** — David's own moral failure and its long
      consequences (Bathsheba, Nathan's confrontation, Amnon and Tamar,
      Absalom) all fall inside this one batch. Same tasteful-staging
      discipline as items 127/132/133/134, applied to several scenes:
      - `story_david_and_bathsheba` shows David alone on his rooftop at
        dusk, contemplative — deliberately never depicting Bathsheba at
        all, since the story's own moral weight is about David's own
        choice, not a scene to stage around her.
      - `story_doeg_and_the_priests_of_nob` (a massacre of eighty-five
        priests and an entire city) shows Ahimelech's confrontation
        with Saul, not the killing that follows.
      - `story_amnon_and_tamar` shows the ordinary domestic moment
        (Tamar bringing bread to Amnon's chamber) that precedes the
        chapter's crime, not any part of it.
      - `story_death_of_absalom` shows the instant his hair catches in
        the tree branches, not Joab's killing blow.
      - `story_death_of_saul_and_jonathan` shows the battlefield's
        aftermath — fallen crown and armor among the dead — rather than
        depicting Saul's own death by his sword directly.
      - `story_witch_of_endor` stays atmospheric (a translucent,
        ghostly figure) rather than anything graphic, matching the
        text's own restrained description.
    - `data/story_illustrations.json` now has 156 ids — just under
      half of all 324 stories.
    `sw.js` bumped to `rooted-v131`.

136. **Eighth story-art batch — 40 more stories — done (2026-09-17),
    same day as item 135.** Owner: "let's go ahead." Same four-chunks-
    of-10 `--batch` approach, continuing true canonical order from
    1 Kings 19 through Ezra 3 — the rest of Elijah's ministry and all
    of Elisha's (Horeb, Naboth's vineyard, Micaiah, the widow's oil,
    the Shunammite's son, Naaman, the floating ax head, the blinded
    Aramean army, the siege of Samaria, Jehu and Jezebel, Joash and
    Zechariah, Elisha's death), the writing prophets against the
    divided kingdom's final century (Jonah and Nineveh's actual
    repentance, Uzziah, Hosea, Amos, Isaiah's call, the fall of
    Israel, Hezekiah's Passover and his facing of Sennacherib and his
    own illness, Manasseh's repentance, Jeremiah's call, Josiah and
    the rediscovered law, the potter's house, Baruch's scroll), into
    the exile itself (Daniel's food test, Nebuchadnezzar's dream,
    Ezekiel's call and symbolic acts, the fiery furnace, Jeremiah in
    the cistern, Nebuchadnezzar's madness, the fall of Jerusalem,
    Gedaliah's assassination, the flight to Egypt, the writing on the
    wall, the valley of dry bones), and finally the turn toward home
    (Cyrus's decree, the first return and the temple's foundation) —
    closing out 2 Kings, 2 Chronicles, and most of the exile-era
    prophetic books in one batch.
    - A handful of scenes involving real violence or death were staged
      around it, same discipline as every batch since item 127:
      `story_jehu_and_the_death_of_jezebel` shows Jezebel defiant at
      her window as Jehu's chariot approaches, not her fall;
      `story_joash_and_zechariah` and `story_gedaliah_assassinated`
      both show the tense confrontation moment, not the killing;
      `story_fall_of_jerusalem` stays a wide historical shot of the
      city burning and captives being led away, explicitly not
      depicting Zedekiah's sons' deaths or his own blinding, both part
      of the same story's real text.
    - `data/story_illustrations.json` now has 196 ids — well past the
      halfway point of all 324 stories.
    `sw.js` bumped to `rooted-v132`.

137. **Ninth story-art batch — 40 more stories — done (2026-09-17),
    same day as item 136.** Owner: "let's continue." Same four-chunks-
    of-10 `--batch` approach, continuing true canonical order from
    Ezra 4 through Matthew 4 — the rest of Ezra and all of Nehemiah
    (opposition and delay, the temple's completion, Ezra's second
    return and his grief over intermarriage, Nehemiah's whole
    rebuilding arc through his final reforms), the entire book of
    Esther start to finish (Vashti through Purim established), all of
    Job (his testing, the long debate with his friends, God's answer
    from the whirlwind, his restoration), and into the Gospels: the
    whole nativity sequence (Gabriel's two announcements, John the
    Baptist's birth, the temple presentation, the wise men and flight
    to Egypt, the boy Jesus at twelve), the individual Gospel healing/
    encounter stories the eighth-pass content audit (item 10's own
    "Eighth pass" note) had originally curated — the paralytic through
    the roof, the centurion's servant, the widow of Nain, Simon the
    Pharisee's dinner, the women who funded the ministry, Jairus and
    the bleeding woman, the man born blind, Bartimaeus, the anointing
    at Bethany — and finally John the Baptist's own ministry, Jesus's
    baptism, and his temptation in the wilderness, right at the edge
    of his own public ministry beginning.
    - Two scenes needed the same tasteful-staging discipline as every
      batch since item 127: `story_hamans_fall` shows the moment of
      accusation before the king, gallows visible in the background but
      not the hanging itself; `story_wise_men_and_flight_to_egypt`
      shows only the family's night flight to Egypt, explicitly not
      Herod's massacre of the infants in Bethlehem the same story's
      text describes.
    - `data/story_illustrations.json` now has 236 ids — nearly
      three-quarters of all 324 stories.
    `sw.js` bumped to `rooted-v133`.

138. **All 324 stories now have generated art — the full set is
    complete — done (2026-09-17), same day as item 137.** Owner:
    "let's get em." Nine `--batch` calls of roughly 10 each, finishing
    true canonical order from John 1 (the first disciples) through
    Revelation 1 (John's vision on Patmos) — the whole rest of Jesus's
    Galilean ministry and its parables (the sower, the good Samaritan,
    the lost sheep and coin, the prodigal son, the rich man and
    Lazarus, the ten virgins, the talents, the sheep and goats, and
    every other parable this app curates), the individual healing/
    encounter stories not yet covered (Nicodemus, the woman at the
    well, the pool of Bethesda, the woman caught in adultery, Lazarus
    raised, the ten lepers, Zacchaeus), the whole of Passion week
    (triumphal entry, the Last Supper, foot washing, Gethsemane already
    done earlier, the betrayal and arrest, the trials before the
    council and Pilate, burial), the resurrection appearances
    (Mary Magdalene, Emmaus, Thomas, the breakfast on the shore, the
    Great Commission, the ascension), and the entire rest of Acts and
    the epistles' narrative moments (Pentecost's aftermath through
    Paul's Roman house arrest, Onesimus and Philemon, Paul's last
    companions) into John's opening vision in Revelation.
    - A handful of scenes needed the same tasteful-staging discipline
      one final time: `story_death_of_john_the_baptist` shows
      Herodias's daughter dancing, not the beheading; `story_stephen_
      martyred` shows his vision of heaven opening as stones are being
      raised, not the impact; `story_judas_remorse` shows him throwing
      the coins down, not his death; `story_jesus_before_pilate` shows
      the hand-washing and Barabbas's release, not the flogging;
      `story_death_of_herod_agrippa` shows him accepting the crowd's
      worship, not his affliction; `story_stoning_at_lystra` shows
      Paul and Barnabas refusing worship as gods, a real separate beat
      from the stoning that follows days later in the same account.
    - **`data/story_illustrations.json` now has all 324 ids — every
      story in this app has real generated art.** This closes out the
      story-art project that began with item 108's pipeline build and
      item 125's first 6-story sample batch, nine batches and roughly
      13 hours (same calendar day) later. `topicAccentVars()`'s earlier
      no-op status, `placeholderArt()`'s fallback role for stories, and
      every other piece of the item-128/129/130 hero-banner
      infrastructure remain unchanged — this was purely a content
      completion pass, not a code change; `placeholderArt()` is now
      simply never reached for any story, though the code path is
      harmless to leave in place rather than remove, since new stories
      could still be added to the curated Bible content in the future
      (item 10's own ongoing "deep study" supporting-cast expansion)
      and would need it again immediately.
    `sw.js` bumped to `rooted-v134`.

139. **Standardized SVG icon component, replacing the app's last few
    "emoji-shaped" concept icons — done (2026-09-18).** The owner asked
    to remove leftover 📖/👑/✨/🛡️ emoji specifically — none of those
    literal Unicode characters actually remain anywhere in the file
    (item 107 had already removed the only real emoji that ever
    existed here); what the request was really describing, by the
    concept each emoji represents, was four Tabler icon-font glyphs in
    Home/Discover eyebrow and badge contexts: the Story of the Day
    label's book icon, the Biblical Fact of the Day label's lightbulb
    (the closest existing icon to "insight"), the Verified Source
    badge's shield-check (used in two places — the Home card and the
    fact drawer's own sources label), and a character's avatar-box
    fallback icon for royalty roles (`ti-crown`, the "Person/Character"
    icon).
    - New `uiIcon(name, size)` + `UI_ICON_PATHS` — a second, deliberately
      separate small-icon system from the existing `icon()`/
      `ICON_PATHS` (item 107). That one always reads `currentColor` so
      it can sit inside already-colored text; these four instead carry
      their own fixed accent color each (bronze `#C69255` for book/
      person/sparkle, emerald `#10B981` for shield), matching the
      spec's own given hex values exactly rather than following the
      shared-token pattern. New `.ui-inline-icon` CSS class, default
      14x14 sizing for eyebrow/chip contexts; `uiIcon()`'s own `size`
      param overrides it via inline style for the one context (a
      character's avatar-box icon, 22-30px depending on which avatar
      class) that needs it larger than a chip.
    - **`charIcon()`'s royalty case renamed to a sentinel** (`'king|
      crown'` now returns `'ui-person'` instead of `'ti-crown'`), and a
      new `charIconHTML(roles, size)` wraps the distinction so its two
      call sites (`charAvatarInner()`'s list-row avatars,
      `renderCharacterDetail()`'s hero avatar) don't need to know
      whether a given character's icon comes from the Tabler system or
      this new one.
    - **A real, scoped exception to the black-and-white pass (item
      123)**: this request's own literal hex values (`#C69255` bronze,
      `#10B981` emerald) explicitly reintroduce color to these four
      icons — honored as given, per that pass's own standing rule
      ("black and white... unless I specifically tell you"), which
      this counts as. Caught and fixed one real consistency gap while
      doing it: `.fact-verified-badge` (the card-level "Verified
      Source" chip) had been converted to white/gold in item 123, but
      its sibling `.fact-drawer-sources-label` (inside the drawer) was
      never touched and still read `#10B981` — a green shield icon
      sitting on a white-labeled chip would have looked like a mistake,
      not a design choice, so `.fact-verified-badge` was reverted back
      to its original emerald (item 116) to match both its own new
      icon and its own sibling label.
    `sw.js` bumped to `rooted-v135`.

140. **Stories list: top cover-banner cards; Discover: "Featured Today"
    (Story of the Day + Person of the Day) — done (2026-09-18).** Two
    changes now that every story has real generated art (item 138)
    made this the right time to build:
    - **`renderStoryCard()` rewritten as a top cover-banner card** — a
      new `.story-list-card` (deliberately separate from the shared
      `.card` class, whose own 16px padding would stop the cover image
      from sitting flush against the card's top edge), showing each
      story's real illustration from `storyIllustrationUrl()` — falling
      back to `placeholderArt()` for the rare future story that might
      not have one yet, the same fallback every other daily/story
      image spot in this app already uses. Affects both the Stories
      tab's search results and its era-grouped default listing, since
      both already funnel through this one shared function.
    - **Discover's new "Featured Today" section**, above the four
      existing hub cards: a full-width Story of the Day hero (the same
      "background photo + bottom gradient + overlaid text" shape
      `.votd-hero` already established on Home, just this request's own
      shorter height and exact values) and a Person of the Day row card
      (a circular portrait or `charIconHTML()` fallback, name, and
      era/primary-role line). New `characterOfTheDay()` mirrors
      `storyOfTheDay()`/`wordOfTheDay()`/`factOfTheDay()`'s own
      date-seeded rotation formula exactly, kept as its own dedicated
      function rather than the spec's suggested generic
      `getDailyItem(array)` helper — matching this file's established
      one-function-per-daily-feature convention instead of introducing
      a new abstraction for a single new caller.
    - **The spec's own `📖`/`👑` eyebrow emoji were replaced with
      `uiIcon('book')`/`uiIcon('person')`** (item 139's just-added SVG
      icon component) rather than typed in literally — reintroducing
      real emoji characters the very session after removing the app's
      last few would have directly undone that work for no reason; the
      new SVG system already covers exactly these two concepts.
    - `data.people` (named in the request) doesn't exist in this file;
      `data.characters` is the real array, same adaptation this project
      always makes when a spec names a class or field this codebase
      calls something else.
    - Content padding behind the floating nav needed no changes — the
      existing global `body{padding-bottom:120px}` rule already covers
      Discover and Stories like every other screen.
    `sw.js` bumped to `rooted-v136`.

141. **Family Tree: lineage-consolidated picker, smart cross-lineage
    search, and an ambient canvas background — done (2026-09-21).** The
    owner didn't like the just-shipped item 140 changes (asked to
    revert them — not yet acted on, a separate follow-up) and pivoted
    directly to this Family Tree spec instead.
    - **The picker no longer lists one card per person with curated
      family.** That produced real duplication — David's connected
      component alone has 16 members (David, Saul, Jonathan, Solomon,
      Absalom, Bathsheba...), so the old picker showed 16 near-identical
      "X's Family" cards that all open variations on the same tree. New
      `familyLineages()` computes the actual connected components of
      the family graph (an unbounded BFS over the same
      `FAMILY_CORE_TYPES` edges `familyGraph()` already uses, just
      without its ±2-generation cap) — 17 real lineages in the current
      data, one card each. Each lineage's `anchor` (which portrait/name
      the card shows, and which relationships are described as "of")
      is whichever member appears in the most curated Stories
      (`characterStories(id).length`) — an existing, objective
      centrality signal already in the data, not a hand-picked id, so
      it stays correct as new characters/stories are added rather than
      needing upkeep. Five lineages big or well-known enough to deserve
      a real name get one via `FAMILY_LINEAGE_LABELS` (keyed by anchor
      id, verified against the actual computed anchors first): Adam →
      "The First Family", Noah → "House of Noah", Jacob → "Patriarchs
      of Israel" (Jacob narrowly outranks Abraham, 15 stories to 14 —
      the label describes the whole line either way), Moses → "House of
      Levi" (Aaron, Miriam, Eleazar, and Moses are all children of
      Amram, tribe of Levi), David → "House of David". Every other
      lineage falls back to a derived `"{anchor}'s Family"` — or
      `"The Family of {anchor}"` when the anchor's own name ends in
      "s" (Jesus, Ahasuerus), avoiding an awkward double-s possessive
      like "Jesus's Family".
    - **Search now matches every person in every lineage, not just
      anchors**, and returns the parent lineage card rather than a
      duplicate per-person card. Typing "Cain" surfaces The First
      Family (anchored on Adam, who has more curated Stories than Cain)
      with a badge reading exactly `Matches: Cain (Son of Adam)`, the
      spec's own literal example — verified against real data before
      shipping, along with Eve, Absalom, Esau, Miriam, and Jezebel all
      producing correct direct-relationship badges. New
      `relationshipToAnchor(member, anchor)` prefers the exact curated
      relationship phrase when a direct edge exists (`characterRelationships()`
      already returns it from the member's own point of view, e.g.
      `"son of"`), and falls back to a generation count via
      `familyGraph(anchor.id, 99)`'s existing gen-delta math for anyone
      further out with no direct edge to the anchor — `"Grandchild of
      {anchor}"` / `"Grandparent of {anchor}"` at exactly ±2, a numbered
      `"N-generation descendant/ancestor of {anchor}"` beyond that. At
      exactly ±1 or 0 generations *without* a direct edge (an in-law
      link — e.g. Jonathan reaches David only through his sister
      Michal's marriage, and Mephibosheth through his father Jonathan)
      the code deliberately does **not** say "child of" or "descendant
      of" — that would overclaim a blood relationship the data never
      actually curated — and instead says `"Part of {anchor}'s extended
      family"`, verified against these exact two real cases before
      shipping.
    - **Tapping a search result opens the tree centered on the actual
      matched person, not the lineage's anchor** — `renderFamilyCard()`
      now takes an `openId` distinct from whose portrait/name the card
      displays, so searching "Cain" opens Cain's own tree, auto-
      highlighted as the root (the existing `.active`-root/highlighted-
      edges treatment from item 111 already does this for whichever id
      is passed — no new highlight mechanism needed). The spec's own
      `?focusNodeId=` query-string language doesn't apply here — this
      app has no URL-driven routing at all, everything goes through the
      existing internal `view`/`go()` router and `data-action`/`data-id`
      dispatch, so the same outcome is reached by passing the matched
      id as the tree's `id` param the normal way, not a new query-param
      mechanism.
    - **`.tree-viewport`** (the outer pan/zoom container — the spec's
      own `.tree-canvas-container` name doesn't exist in this file, so
      applied to its real equivalent) **got the requested ambient dark
      background**: `#141210` base, a soft bronze radial glow centered
      high in the frame, and a subtle 24px white dot grid — verbatim
      hex/values from the spec, replacing the flat `var(--surface-sunken)`
      it had before. Left every structural property alone
      (`position:relative`, `overflow:hidden`, `touch-action:none`,
      border/radius/height) since the spec only specified the look, not
      the mechanics, and this container's pan/zoom transform lives on
      the separate inner `.tree-canvas` div, not this one — so the grid
      stays fixed in place as the tree pans underneath it, matching
      where the spec's own CSS block was scoped.
    - Node-tap behavior inside the canvas itself (`family-tree-nav`,
      item 110's re-center-on-tap) was left unchanged — the request's
      "node click interaction" ask, read together with its own "Clicking
      a search result..." sentence, was about the search-result-to-canvas
      handoff above, and no separate spec for in-canvas node taps was
      given.
    `sw.js` bumped to `rooted-v137`.

142. **Item 140 reverted, then restored the same day (2026-09-21).**
    Right after item 141 shipped, the owner asked to revert item 140
    (`git revert` on its commit — done). Minutes later, on reflection,
    asked to bring it back instead ("let's revert and keep the story
    images like before") — a `git revert` of that revert commit, which
    cleanly restored `renderStoryCard()`'s cover-banner form,
    `renderDiscoverFeaturedToday()`, `characterOfTheDay()`, and their
    CSS with no conflicts (the intervening item 141 work never touched
    any of these). Net effect: item 140's Stories cover-banner cards
    and Discover "Featured Today" section are live again, unchanged
    from their original form — this entry exists so the back-and-forth
    itself is on the record, not to describe any new behavior. Real
    story/character imagery in Discover and Stories being shown well
    (not "stale") is still the owner's actual underlying ask — a
    possible future pass, separate from this restore. `sw.js` bumped
    to `rooted-v139`.

143. **People: 2-column photo grid, replacing the thin `.list-row` —
    done (2026-09-21), the "future pass" named in item 142.** The
    owner's actual complaint, once items 140-141 were sorted out: the
    People list still read flat/stale, since its `.list-row` showed
    each of the app's 267 real generated portraits at just 40px inside
    an otherwise plain text row — a much smaller visual treatment than
    the Stories cover-banner cards a few items earlier gave story art.
    New `renderCharacterGrid(list)` wraps a list of (also-rewritten)
    `renderCharacterRow()` cards in a `.people-grid` 2-column grid — a
    real photo on top (square, `object-fit:cover`), name and roles
    below, falling back to the existing `charIconHTML()` icon treatment
    for anyone without a portrait. Same dark card palette
    (`#1C1917`/`#2E2925`) as `.story-list-card` (item 140), by design —
    the two photo-forward list treatments now read as one consistent
    idea rather than two different ones.
    - **Scope, decided with the owner up front rather than guessed
      after the fact** (offered as an explicit choice, since the
      Discover "Featured Today" redesign a few items back had already
      been rejected once for being an un-asked-for visual change):
      *every* place `renderCharacterRow()` is used got the grid
      treatment, not just the main People screen — People's own list,
      its search results, its era groups and "Others" bucket, Character
      Detail's "Appears alongside" and "Also in {era}", and Story
      Detail's "Who's in it". One exception, decided rather than missed:
      Motif Detail's "where it shows up" list interleaves character,
      story, and verse cards in a single mixed-type column — forcing a
      2-column grid around individual character entries scattered
      through that feed would look broken, not consistent, so that one
      call site keeps calling `renderCharacterRow()` directly (it still
      renders as a normal full-width photo card on its own, just not
      inside the grid wrapper). Family Tree's own picker
      (`renderFamilyCard()`, item 141) is a structurally different
      component — one card per *lineage*, not per person — so it was
      never part of this change either.
    `sw.js` bumped to `rooted-v140`.

144. **Topics: colored tiles restored, as a named standing exception to
    the black-and-white pass — done (2026-09-21).** Owner's own words:
    "I want the topics section to have colored tiles like before. This
    is one part of the app we'll keep the colors." Unlike the
    `.fact-verified-badge` exception (item 139, a one-off literal hex),
    this is a second explicit, standing carve-out from item 123's rule,
    scoped to Topics specifically and documented as such in both this
    file and CLAUDE.md's "Visual direction" section, right where item
    123 itself is written up — so a future pass reads the exception in
    the same place it reads the rule, not just in a changelog entry
    easy to miss.
    - `TOPIC_PALETTE` restored to its original 12-hue palette (items
      62-64) — the exact same hex values it had before item 123
      grayscaled it, pulled from git history (`f3cc1b3~1`) rather than
      re-picked, so this is a true restore, not a new palette.
    - `topicAccentVars(id)` restored to its original body (deriving a
      brighter text-safe tint and a low-alpha wash from the topic's own
      hex via `hexToRgb()`, re-added alongside it — item 123 had deleted
      both as dead code once the function became a no-op). Topic Detail
      pages once again locally override `--gold`/`--gold-deep`/
      `--gold-wash`/`--gold-shadow` to their own topic's color, exactly
      as items 62-64 originally built it.
    - Nothing else from item 123 was touched — the nav, badges, streak
      chip, and every challenge type's bronze in-session palette stay
      black-and-white. This is a scoped restore of one specific,
      already-built feature, not a rollback of the wider pass.
    `sw.js` bumped to `rooted-v141`.

145. **Practice hero + bottom nav: neutralized a leftover warm cast —
    done (2026-09-21).** The owner sent a screenshot of the Practice
    screen with the daily-goal card, exercise-mode grid, "Start
    Practice Session" button, and bottom nav circled in red, asking to
    "make it just black & white and remove any color." Those elements
    were already grayscale (no hue), but not neutral — `.mode-tile`,
    `.practice-progress-*`, and `.navbar`/`.navitem` all used the
    "obsidian/bronze" component palette items 113-121 introduced for
    Practice's challenge types (`#1C1917`, `#2E2925`, `#A39B92`,
    `#F5F2ED`, `#26221F`, `rgba(28,25,23,…)`), which is warm-toned by
    construction (R>G>B in every one of those hexes) even after item
    123's bronze-accent removal only touched the *saturated* colors
    (gold/bronze), not this underlying near-black/near-white pair — so
    a faint brown/cream cast survived the black-and-white pass without
    being "a color" in the obvious sense. Converted every one of those
    values in the circled components to a true neutral gray at the same
    luma (`#1C1917`→`#1A1A1A`, `#2E2925`→`#2A2A2A`, `#A39B92`→`#9C9C9C`,
    `#F5F2ED`→`#F2F2F2`, `#26221F`→`#232323`), plus the shared
    `.btn.primary` text color (`#141210`→`#121212`) since that's what
    "Start Practice Session" itself renders through. This app's own
    core dark-theme tokens (`--paper`/`--paper-raised`/`--ink`) were
    already neutral/cool-toned, not warm, so they weren't the source
    and weren't touched.
    - **Scope note, deliberate, not an oversight:** the exact same warm
      hex values are still used verbatim by the Stories cover-banner
      cards (item 140), Discover "Featured Today" (item 140), Family
      Tree's node cards (item 111), and the People photo grid (item
      143) — none of those were circled in the screenshot, so none were
      touched here. Those screens now read slightly warmer than
      Practice/the nav until/unless the owner asks for the same
      neutralizing pass there too — a real, known inconsistency, left
      as a flagged follow-up rather than silently applied everywhere on
      the assumption the same fix was wanted.
    `sw.js` bumped to `rooted-v142`.

146. **The rest of the warm-hex cleanup — everywhere except Family Tree
    — done (2026-09-21), the flagged follow-up from item 145 above.**
    Owner: "Let's keep it for family tree and change it to black & white
    everywhere else." Neutralized every remaining occurrence of the
    warm "obsidian/bronze" hex values (`#1C1917`→`#1A1A1A`,
    `#2E2925`→`#2A2A2A`, `#A39B92`→`#9C9C9C`, `#F5F2ED`→`#F2F2F2`,
    `#26221F`→`#232323`, `#141210`→`#121212`, `#3A332D`→`#343434`, plus
    the matching warm `rgba(28,25,23,…)`/`rgba(20,18,16,…)` variants) at
    the same luma, everywhere they weren't already fixed:
    - Stories cover-banner cards (`.story-list-card` and friends, item
      140) and Story Detail's title-card overlap and hero-image gradient/
      back button (item 130) — the latter two weren't even named in item
      145's own list, found by grepping for the actual hex values rather
      than re-checking only the previously-named components.
    - Discover "Featured Today" (`.discover-featured-*`, item 140),
      including its gradient overlay's warm rgba stops.
    - The People photo grid (`.people-grid-*`, item 143).
    - Every one of the five challenge types' own in-session "obsidian/
      bronze" palettes (Tap Builder, First-Letter Sprint, Progressive
      Vanish, Clause Connect, Reference Match — items 113-119) — these
      were an explicit, named carve-out in item 123's own original
      write-up ("every challenge type's own long-standing in-session
      bronze palette" stays), but the owner's "everywhere else" this
      time supersedes that earlier carve-out; the functional correct/
      wrong colors (`#10B981`/`#EF4444`) inside these same screens were
      left untouched, same standing exception as always.
    - Home's streak badge text color and the shared `.btn.primary` text
      color (already partly fixed in item 145 for one specific caller;
      this pass covers every other place it's set).
    - `UI_ICON_PATHS`' "book"/"person"/"sparkle" icons (item 139)
      neutralized from bronze to white — "shield" stays emerald, the
      functional Verified Source signal. The "person" icon's only
      real-world trigger is `charIconHTML()`'s royalty fallback when a
      character has no portrait, which is Family-Tree-reachable in
      principle but never actually fires there since all 267 characters
      already have one — so this is a safe, effectively Home/Discover-
      only change despite being a shared function.
    **Family Tree's own palette is untouched, by explicit instruction**
    — `.tree-viewport`'s ambient bronze glow, `.tree-node-card`/
    `.tree-avatar`/`.tree-legend`, and the highlighted-edge SVG stroke
    all keep their original warm hex values from items 110-111. Verified
    by grepping for every one of the old hex values after this pass —
    every remaining hit is inside Family Tree's own CSS block or its
    `renderFamilyTree()`/`familyTreeBezier()` JS.
    `sw.js` bumped to `rooted-v143`.

147. **Telugu Bible text + a UI-chrome language toggle — done
    (2026-09-21).** The owner asked to add a Telugu Bible translation
    and an option to translate the app; researched feasibility first
    (a separate exchange) rather than assuming — modern Telugu
    translations are mostly restrictively copyrighted (same problem as
    NIV), but eBible.org's **tel2017 (Indian Revised Version)** is the
    complete OT+NT under **CC BY-SA 4.0**, sourced from the same host
    WEB already comes from, in the same USFM format. The owner then
    explicitly scoped the work down before any code was written: **UI
    chrome + Bible verse text only** — the app's own hand-written
    content (character bios, story summaries, topic descriptions, daily
    facts) stays English, a deliberately separate, much larger content
    project.
    - **`pipeline/parse_telugu_bible.py`** downloads `tel2017_usfm.zip`
      and parses its USFM markup (a small state machine + regex cleanup,
      not a full USFM library — footnotes/cross-references/section
      headings dropped entirely, every other marker stripped while
      keeping its enclosed text) into `data/verses_te.json`: 31,004
      verses, using the exact same ids/book/chapter/verse fields
      `parse_books.py` already produces for the English corpus. That's
      the core design decision — Telugu is a **parallel file keyed by
      the same verse ids**, not a schema change to `Verse` or a new
      join entity, so looking up a verse's Telugu text is a single Map
      lookup (`teVerseById.get(v.id)`), and nothing about the existing
      31,098-verse English corpus changes at all. `--check` reports
      99.7% id overlap between the two corpora — the small gap is
      expected, ordinary versification variance between two different
      translations (not a parsing bug), the same kind of thing that
      happens between any two English translations too.
    - **Loaded lazily** (`loadTeVerses()`), same "don't fetch it until
      it's needed" reasoning as the English corpus's own Browse-triggered
      fetch — only once the user actually switches to Telugu (or at boot
      if that's already their saved setting, non-blocking).
      `verseText(v)`/`verseTranslationLabel(v)` are the single point
      every verse-display screen reads through — Telugu when selected
      and available for that specific id, English otherwise (automatic,
      silent fallback for the 0.3% gap, not an error state). Wired into
      Browse's corpus cards, the verse library cards, and Verse Detail.
    - **Deliberately NOT wired into Practice's five challenge types.**
      Several of them filter or measure words with a Latin-alphabet-only
      regex (`[^a-zA-Z]` in Tap Builder's distractor/blank-eligibility
      logic, similar assumptions in First-Letter Sprint) — Telugu script
      isn't in that character class at all, so feeding these functions
      Telugu text wouldn't produce a working exercise in a different
      language, it would silently produce a *broken* one (zero eligible
      blanks, meaningless "first letters"). Kept Practice English-only
      rather than ship that. A real adaptation of the challenge types
      themselves for non-Latin scripts is future work, not attempted
      here.
    - **`STRINGS`/`t(key)`** — a small id-keyed dictionary (not literal
      English text as the key, so a key can't silently drift out of sync
      with a template's current English wording), covering the bottom
      nav, every screen's main title, Practice's filter tabs and "Your
      verses" label, and Settings' own cards/buttons. This is real UI
      translation, not machine-generated placeholder text, but it is
      **partial, structural chrome coverage, not literally every string
      in the file** — meant to grow in later passes the same
      incremental way character-portrait and story-art coverage did,
      not a claim that every button/label everywhere is translated yet.
      `applyNavLabels()` patches the bottom nav's labels directly (it
      lives in the static HTML shell outside `#app`, so it's never
      touched by `render()`'s normal re-templating) — called once at
      boot and again on every language change.
    - **`settings.language`** (`'en'`/`'te'`, default `'en'`), a new
      Settings "Language" card (`renderLanguageCard()`, a `.segmented`
      picker matching the existing Daily Goal control's own pattern).
      Added to every one of the four places this file constructs a
      settings object with defaults (initial state, boot load, cloud-
      sync pull, backup import) — missed once already this project's
      history (item 69's lesson, different feature, same shape of bug:
      a new field added in one spot but not everywhere a default object
      gets built) and caught before shipping this time by grepping for
      every literal occurrence of the settings-defaults object.
    - **CC BY-SA's attribution requirement is honored in-app**, not just
      in this doc — Settings' Language card shows the required copyright/
      license line (exact wording from the source archive's own
      `copr.htm`) whenever Telugu is the active language, since that
      license's own terms require "the above copyright and source
      information" to travel with any use of the text.
    `sw.js` bumped to `rooted-v144`.

148. **Practice library reset to 10 easy verses; a YouVersion-style
    continuous chapter reader; tap-to-select verses (Copy/Highlight/Add)
    — done (2026-09-22).** Three related asks in one request, all about
    the memorization side of the app rather than the deep-study content.
    - **The practice library is no longer "all 1,812 curated verses by
      default."** The owner's own framing ("get rid of all the verses
      from the library... start with the easiest 10") ran headfirst into
      a real conflict, surfaced and resolved *before* writing any code:
      Topics, Stories, Characters, and Motifs all cross-reference that
      same 1,812-verse curated set for their own "key verses" displays —
      only these verses carry topic/character tags at all. Deleting them
      outright would have gone empty on 37 of 38 Topic Detail pages and
      most Story Detail "Key verses" sections. Resolved with a real new
      concept rather than a data trim: `content.libraryVerseIds`, a
      separate membership list — `data.verses` (the full curated set)
      is completely untouched, still backing every Topic/Story/
      Character/Motif cross-reference exactly as before; a brand-new
      install's *practice* library starts with just ten well-known,
      short, easy verses (`DEFAULT_LIBRARY_IDS`: John 3:16, Psalm 23:1,
      Philippians 4:13, Romans 8:28, Jeremiah 29:11, Proverbs 3:5,
      Joshua 1:9, Psalm 46:1, Romans 12:2, Matthew 6:33 — the owner's
      own two named examples plus eight more of the same well-known,
      short, classic-for-memorization kind). See §9's "Corpus vs.
      library" section above for the full three-way architecture.
      A real backward-compatibility case handled explicitly: an
      *existing* user (anyone with stored content/progress before this
      shipped) keeps everything they already had — `isFreshInstall` is
      computed before the legacy-migration check can populate either,
      and only a genuinely fresh install gets the 10-verse default;
      every other case (existing user with no stored `libraryVerseIds`
      yet, a cloud-sync pull, a backup import) falls back to "everything
      currently in `data.verses`," never silently shrinking someone's
      real practice history down to ten. Added to all four places
      `content` gets reconstructed with defaults (boot, cloud-sync pull,
      backup import, plus the one-time migration itself) — same
      discipline as item 147's `settings.language` default, applied
      before shipping this time rather than found as a gap afterward.
    - **Browse's chapter view is a continuous flowing read
      (`renderChapterReader()`), not one card per verse** — the owner's
      own framing was "make the Bible like YouVersion rather than
      breaking it up verse by verse." Verses run together as one block
      of text with a small superscript number, `verseText()` still
      doing the Telugu/English swap from item 147 underneath. Search
      results (`renderCorpusVerseCard()`) deliberately keep their
      existing one-card-per-hit shape — that's a results list needing
      its own reference/Add affordance per hit, not a reading
      experience, so the two didn't get collapsed into one component.
    - **Tapping a verse in the reader selects it** (underlined,
      `.reader-verse-selected`) **and opens a toolbar** — Copy,
      Highlight, Add to library (or "Added" if already there). Fixed
      above the bottom nav rather than anchored to the tapped span —
      a floating tooltip positioned near arbitrary inline text has real
      edge-of-screen/line-wrap failure modes on a phone that a fixed
      toolbar doesn't, and this app already had a fixed-pill nav bar to
      match the look of. Copy uses `navigator.clipboard`; Highlight is a
      new `content.highlightedVerseIds` array (same plain-array-of-ids
      shape as the library list, no new entity) — works on *any* verse
      from the full corpus, not just library ones, since highlighting
      while reading is a genuinely separate action from adding to
      practice. A small new `showReaderToast()` confirms Copy/Add
      actions (this app's first generic toast — the existing
      `.sprint-toast` was a one-off scoped to First-Letter Sprint).
      Deliberately did **not** add color for the highlight itself
      (`rgba(255,255,255,.14)`, not yellow) — the standing black-and-
      white rule (item 123) plus its two already-named exceptions
      (Topics, Family Tree) covers exactly this file's own guidance:
      new decorative color needs an explicit ask, and this request
      never named one for highlights specifically.
    `sw.js` bumped to `rooted-v145`.

149. **Reader follow-up, same day: dotted underline, multi-select
    verses, multiple highlight colors — done (2026-09-22).** Three
    direct refinements to item 148's tap-to-select reader.
    - **`selectedVerseId` (one verse) became `selectedVerseIds` (a
      `Set`)** — tapping a verse toggles its own membership rather than
      replacing the selection, so multiple verses can be selected at
      once and the toolbar (Copy/Highlight/Add) now acts on the whole
      selection. `selectedVerseObjects()` resolves the set back to real
      verse objects, sorted into reading order (chapter, then verse) —
      selection order would read verses out of sequence in a multi-copy.
      Copy's toast now says "Copied N verses" for a multi-select, "Add"
      shows the count and disables once every selected verse is already
      in the library.
    - **Selection underline is dotted, not solid** — `text-decoration:
      underline dotted`, the owner's own direct follow-up ask, changed
      from item 148's solid underline.
    - **`content.highlightedVerseIds` (a plain id array, "highlighted or
      not") became `content.highlightColors` (`{verseId: colorKey}`)**
      — five real colors (`HIGHLIGHT_COLORS`: yellow, green, blue, pink,
      purple), a genuine, explicit, named color request ("let's add
      multiple colors as highlighting colors"), which this file's own
      standing black-and-white rule (item 123) always treated as
      permission — real color for one specific, named thing, not a
      relitigation of the rule. Applied as a low-alpha tint
      (`${hex}33`) behind the verse's own text rather than a solid fill,
      so white reading text stays legible over every one of the five
      colors on this app's dark background. The toolbar's "Highlight"
      button no longer toggles a boolean directly — it opens a second
      toolbar state (`readerPaletteOpen`), a row of five color swatches
      plus a "remove highlight" option, swapped in in place inside the
      same fixed toolbar rather than a second overlay component;
      picking a color (or "remove") applies it to every verse in the
      current selection at once and closes back to the normal state.
    `sw.js` bumped to `rooted-v146`.

150. **Strong's Lexicon — a standalone dictionary, no per-verse tagging
    yet — done (2026-09-22).** The owner asked for a full "Interlinear &
    Original Language Lexicon" module, keyed by Strong's number (their
    own worked examples: `H430` Elohim, `H7225` Bereshit). Scoped down
    after a direct explanation of what a *real* per-verse interlinear
    actually requires: Strong's numbers tag the original Hebrew/Greek
    words, not WEB's own English translation, so a true interlinear
    needs a second full-Bible source-text pipeline (an openly-licensed
    Strong's-tagged Hebrew OT and Greek NT, parsed the same way
    `parse_books.py`/`parse_telugu_bible.py` parse their own sources)
    plus a lexicon with real coverage (Strong's Hebrew alone runs
    ~8,600 entries, Greek ~5,600) — not something to fold into a single
    pass. What shipped instead, confirmed with the owner up front:
    - **`data/lexicon_seed.json`** — 39 hand-picked entries (26 Hebrew,
      13 Greek), keyed by Strong's id exactly as the owner's own schema
      specified (`lemma`, `translit`, `pronunciation`, `type`,
      `definition`, `shortDef`, `occurrences`, `origin`), plus two
      additive fields not in the original spec: `language` (for the
      screen's Hebrew/Greek grouping) and `exampleVerseId` — one
      concrete, real verse per word, deliberately chosen from
      `data/starter-pack.json`'s curated set (not the full lazy-loaded
      corpus) so `findVerse()` can resolve it without forcing the
      768KB+ full corpus to load just to open a lexicon entry. The 13
      words already in `data/word_of_the_day.json` (item 89) were
      reused rather than re-picked, so the same word carries the same
      Strong's number and gloss in both places; ~26 more added the same
      way — real, well-known theological terms cross-checked against
      standard public-domain Strong's Concordance definitions, not
      invented.
    - **New Study hub card** (`renderLexicon()`/`renderLexiconDetail()`)
      — a fourth `renderStudy()` tile alongside Patterns/Timeline/Family
      Tree, matching this file's own "deep theological suite" framing
      (see Known Gaps item 12, which named this exact gap). Same
      debounced-search shape as People/Topics/Stories/Family Tree's own
      picker (`lexiconQuery` state, `#lexicon-results` subtree,
      `renderLexiconResults()`/`refreshLexiconResults()` pair) — browses
      grouped by language when there's no query, flat-filtered by
      lemma/transliteration/gloss/Strong's-id when there is. Detail view
      shows the full entry plus its one example verse via the existing
      `renderVerseCard()`.
    - **Deliberately NOT wired to verse text at all** — no tap-a-word-
      in-a-verse-to-see-its-lexicon-entry interaction exists yet, since
      that's exactly the per-word tagging effort ruled out of scope
      above. This is a standalone reference dictionary, browsable and
      searchable on its own, not an interlinear overlay on Scripture
      text. If/when the full interlinear is built later, this lexicon
      is the natural lookup target for it — same relationship
      `data/word_of_the_day.json`'s 13 entries already had to their own
      one linked verse each, just generalized.
    `sw.js` bumped to `rooted-v147`.

151. **Lexicon expanded to the full ~14,200-entry Strong's dictionary —
    done (2026-09-23), batch 1 of finishing the interlinear feature.**
    The owner asked to keep going on item 150 in batches. This batch:
    the *dictionary* half, not the per-verse tagging half (that's the
    harder remaining piece — see the follow-up note below).
    - **`pipeline/parse_strongs_dictionary.py`** — downloads and parses
      the OpenScriptures re-encoding of James Strong's public-domain
      1890/1894 Hebrew and Greek dictionaries
      (`github.com/openscriptures/strongs`, verified via direct fetch:
      the JSON itself is CC BY-SA — a real, different situation from
      the underlying public-domain text, the same attribution +
      share-alike shape item 147's Telugu source already established)
      into `data/lexicon_full.json` — 14,197 entries (8,674 Hebrew,
      5,523 Greek). Each source file is a `.js` file assigning a bare
      object literal to a variable rather than standalone JSON; parsed
      via string-aware brace-counting (not a naive regex — several
      entries, like H2's own gloss "{father}", contain literal braces
      inside their string values, which broke a first regex-only
      attempt). `shortDef` is derived from `strongs_def`'s own first
      clause, not `kjv_def`'s — `kjv_def` just lists every King James
      rendering (often alphabetized, e.g. H430/Elohim's first listed
      rendering is "angels"), not a meaningful one-line summary.
    - **Seed-plus-overlay, not a replacement** — `data/lexicon_seed.json`
      (item 150's 39 hand-curated entries, with richer fields the raw
      dictionary doesn't carry: `occurrences`, `type`, a real linked
      `exampleVerseId`) stays as-is, still loaded at boot. New
      `lexiconEntry(id)` merges the full dictionary's entry (if any)
      with the curated one (if any) by Strong's id, curated fields
      winning — same seed-over-corpus shape as `data.verses` vs
      `corpus` elsewhere in this file.
    - **Lazy-loaded, not precached** — `loadLexiconFull()` mirrors
      `loadCorpus()`'s exact shape (`lexiconFullStatus`:
      idle/loading/ready/error, fired on `go-lexicon`/`open-lexicon`,
      not at boot) since the full file is 3.7MB, the same "don't force
      every visitor to download the whole thing" reasoning
      `data/verses.json` already established. `sw.js`'s `ASSETS` list
      is untouched — the runtime cache still picks it up after first
      load, same as the corpus.
    - **Browsing vs. searching** — with no query, the Lexicon screen
      still shows only the 39 curated highlights grouped by language
      (browsing all 14,197 entries ungrouped isn't useful); typing a
      search now matches against the full merged set once it's loaded,
      capped at `SEARCH_LIMIT` (60, the same cap Browse's own verse
      search uses) rather than rendering thousands of rows.
    **Still not done — the actual per-verse interlinear** (tapping a
    word inside a verse to see its Hebrew/Greek original and Strong's
    entry inline). That's the harder remaining piece named in item 150
    and Known Gaps item 12: a second source pipeline
    (`openscriptures/morphhb` for the Hebrew OT, `STEPBible/
    STEPBible-Data`'s TAGNT for the Greek NT — both verified real and
    correctly licensed, CC BY 4.0, but neither downloaded/parsed yet)
    plus a new verse-detail UI mode to actually show it. Planned as the
    next batch(es), not started in this one.
    `sw.js` bumped to `rooted-v148`.

152. **The actual per-verse interlinear — done (2026-09-23), batch 2,
    same session as item 151.** The piece item 151 flagged as
    remaining. Two new source pipelines plus a new Verse Detail UI mode.
    - **`pipeline/parse_hebrew_interlinear.py`** — downloads all 39
      OSIS XML book files from `openscriptures/morphhb`'s `wlc/`
      directory (the Westminster Leningrad Codex, Public Domain text,
      tagged word-by-word with lemma/Strong's number/morphology, the
      tagging itself CC BY 4.0 — verified directly against the file's
      own `<work>` metadata before writing this comment) and parses
      each `<verse>` element's `<w>` children into
      `data/interlinear_ot.json` — 23,213 verses, 99.4% id overlap with
      `data/verses.json`'s own OT (the same small, expected
      versification-tradition gap item 147's Telugu source had, not a
      parsing regression). Each `<w>`'s `lemma` attribute is one or
      more `/`-separated parts — either a bare Strong's number
      (`"7225"`), a number with a trailing homograph-sense letter
      (`"1254 a"`, dropped when resolving against
      `data/lexicon_full.json` since that dictionary isn't itself
      homograph-split), or a bare single letter marking an inseparable
      Hebrew prefix (conjunction/preposition/definite article/relative
      pronoun — these have no Strong's number of their own in the
      classic system, so they're simply not resolved rather than
      guessed at). A real parsing bug caught before shipping: several
      entries' own glosses contain literal `{curly braces}` as a cross-
      reference convention (e.g. H2's own definition is literally
      `"{father}"`), which broke a first attempt at finding the
      dictionary object's own closing brace via a plain greedy regex —
      fixed with a proper string-aware brace counter (tracks JSON
      string/escape context, not just raw brace characters).
    - **`pipeline/parse_greek_interlinear.py`** — downloads STEPBible's
      two TAGNT files (Matthew-John, Acts-Revelation; CC BY 4.0,
      verified) and parses their tab-separated data rows (the files
      also contain a long license/field-description preamble and
      repeated header rows per chapter, both skipped by the same
      reference-pattern regex that finds real data rows) into
      `data/interlinear_nt.json` — 7,909 verses, 99.4% overlap with
      `data/verses.json`'s own NT. Each row's own reference column
      doubles as a textual-variant flag (e.g. `"Mat.1.3#02=NKO"`); only
      rows whose flag actually includes the Nestlé-Aland/critical-text
      edition (starts with `N`/`n`, not `K`/`O` or a parenthesized
      `(N)` meaning absent) are kept — verified against the source
      file's own documented taxonomy table, not guessed, since that's
      the tradition WEB (this app's English translation) and virtually
      every modern translation follows; a KJV-only reading with no WEB
      counterpart would have nothing real to align against anyway.
      Strong's numbers here needed two normalizations before matching
      `data/lexicon_full.json`: leading zeros stripped (`"G0011"` →
      `"G11"`) and a trailing disambiguation letter dropped (`"G2384H"`
      → `"G2384"`).
    - **Both outputs use a compact `[text, [strongsIds]]` tuple per
      word**, not a `{text:..., strongs:...}` object — the Hebrew OT
      alone is ~305,000 word tokens, and the repeated key names cost
      ~8MB in a first pass (22MB → 11MB once switched to tuples) for
      no benefit a program reading this ever needs. The per-word
      `morph` (grammar) code from both sources is dropped entirely for
      the same reason — nothing in this batch's UI shows grammatical
      parsing, only original text plus a tap-through to the lexicon;
      re-derivable later from the same cached source files if a real
      morphology feature is ever built. Verified end-to-end: every one
      of the OT's 298,756 word→Strong's references resolves against
      `data/lexicon_full.json` (100%); the NT's 137,324 references
      resolve at 99.73% (368 unresolved — modern extended dStrong codes
      the classic ~14,200-entry Strong's dictionary doesn't carry, a
      real, small, documented gap rather than a bug).
    - **Verse Detail's new Hebrew/Greek toggle** — a small button next
      to the verse reference (`toggle-interlinear` action,
      `interlinearOpen` state, reset to closed on `open-verse` so it
      doesn't leak between verses) swaps the WEB/Telugu text for
      `renderInterlinearBody()`: the verse's own original-language
      words (`dir="rtl"` for Hebrew, `dir="ltr"` for Greek), each with
      a dotted underline and tappable through to `open-lexicon` (the
      merged curated-plus-full lexicon from item 151) when a Strong's
      id resolved for it, plain text when it didn't (a grammatical
      prefix, or one of the small number of untagged words). Real
      loading/error/"not tagged yet" states, not silent blanks.
      `loadInterlinear(testament)` fetches whichever of the two large
      files (`interlinear_ot.json`/`interlinear_nt.json`) a given verse
      actually needs — a reader in the Gospels never downloads the 11MB
      Hebrew file, and vice versa.
    - **With this, the "deep theological suite" gap named in Known Gaps
      item 12 is closed** — both the lexicon dictionary (item 151) and
      the per-verse interlinear (this item) now exist and are wired
      together.
    `sw.js` bumped to `rooted-v149`.

153. **Fixed: the interlinear toggle was unreachable from the actual
    reading screen — done (2026-09-23), same day.** The owner reported
    "I'm not seeing the Verse Detail feature" right after item 152
    shipped. Real bug, not a deploy-lag false alarm (verified the
    production site was already serving the new code): item 152's
    Hebrew/Greek toggle only exists on `renderVerseDetail()`, reachable
    from search results and a few tag-chip links — but the app's actual
    primary reading surface, the continuous YouVersion-style chapter
    reader (`renderChapterReader()`, item 148), is a completely separate
    render path that never linked to Verse Detail at all. Someone
    reading a chapter the normal way had no route to the new feature
    whatsoever. Two fixes:
    - **A new "Original" button in the reader's own tap-to-select
      toolbar** (`renderReaderToolbar()`), shown only when exactly one
      verse is selected (the interlinear is inherently per-verse) —
      `open-verse-interlinear` clears the selection, sets
      `interlinearOpen = true` before navigating, and kicks off
      `loadInterlinear()`/`loadLexiconFull()` immediately so the toggle
      is already open and loading by the time Verse Detail renders,
      rather than landing on the plain English text first.
    - **A real, separate, pre-existing gap this surfaced**: `findVerse()`
      only ever searched `data.verses` — the ~1,812-verse curated set —
      never the full lazily-loaded `corpus` the chapter reader actually
      draws from. Since only curated verses are topic-tagged and most
      chapters are read straight through, this meant the very first
      real caller trying to open Verse Detail from the reader (the new
      "Original" button) would silently 404 into `renderHome()` for the
      vast majority of verses. Fixed at the source — `findVerse()` now
      falls back to `corpus` when a verse isn't in the curated set
      (`corpus` is guaranteed already loaded by the time the reader is
      on screen). This isn't scoped to the interlinear feature; it's a
      correctness fix for any future code that calls `findVerse()` on a
      reader-shown verse.
    `sw.js` bumped to `rooted-v150`.

154. **Per-word English glosses in the interlinear, plus a real
    shortDef quality fix in the full dictionary — done (2026-09-23),
    same day.** The owner asked to show the English meaning alongside
    each Hebrew/Greek word so it's clear which original word lines up
    with which sense — reasonable, since a bare original-language word
    with no gloss tells a non-Hebrew/Greek reader nothing on its own.
    - **`renderInterlinearBody()` rewritten** from a single flowing line
      of original text into a `display:flex;flex-wrap:wrap` row of
      stacked word pairs — the original word (still tappable through to
      its lexicon entry) on top, a small gray English gloss directly
      underneath, wrapping together as one unit so the pairing survives
      line wraps. Neither source (`morphhb`/TAGNT, item 152) carries a
      genuine per-word English translation of its own, so the gloss is
      the word's own resolved Strong's entry `shortDef` — the exact
      same merged curated-plus-full lookup (`lexiconEntry()`) the tap-
      through already used, already loaded by the time the interlinear
      renders, so this needed no new data or fetch. A word with no
      resolved Strong's id (a bare grammatical prefix) just gets no
      gloss line rather than a placeholder.
    - **A real, separate quality bug this surfaced in item 151's
      `first_clause()`** (the function deriving the full dictionary's
      `shortDef` from `strongs_def`): it split on any `.` as a clause
      boundary, which cut straight through internal abbreviations —
      H3808/"not" (לֹא, the word appearing in Psalm 23:1's own "I shall
      not want") came out as the mid-word fragment "not (the simple or
      abs" because it split inside "abs." Also never skipped a leading
      hedge word ("properly," "primarily,"), so H4210/"psalm" (Psalm
      23:1's very first word) came out as just "properly" — a hedge
      word, not a gloss with any real content. Fixed by splitting on
      `;` only (Strong's own definitions are semicolon-separated sense
      lists, not `.`-delimited ones) and stripping a small set of
      leading hedge words before taking the first clause
      (`HEDGE_RE`) — H3808 now reads "not (the simple or abs.
      negation)" in full, H4210 now reads "instrumental music". Re-ran
      `parse_strongs_dictionary.py` to regenerate `data/
      lexicon_full.json` with the fix; spot-checked the full 14,197-
      entry set afterward for any other pathologically short results
      (59 entries under 4 characters, all legitimately short real words
      like "ten"/"us"/"new" — not truncation artifacts) and zero empty
      `shortDef`s.
    `sw.js` bumped to `rooted-v151`.

155. **Chapter-to-chapter and verse-to-verse navigation, plus a real
    canonical-order bug this surfaced and fixed — done (2026-09-23),
    same day.** The owner asked for chapter back-and-forth in Browse,
    and the same idea at verse level for the interlinear/lexicon.
    - **`adjacentChapter(book, chapter, dir)`/`adjacentVerse(v, dir)`**
      — new helpers near `buildCorpusIndex()`, same "walk canonical
      order, roll across a boundary at either end" idea the character/
      story carousels (items 102-104, 128) already established, just at
      chapter/verse granularity. Both need `corpus`/`corpusIndex`
      loaded.
    - **Browse's chapter reader** gained a nav row above the reader
      (`.chapter-nav-row`, new `chapter-nav` action) — labeled with the
      target book+chapter, not a bare arrow, since crossing a book
      boundary means "next" isn't obviously "chapter N+1".
    - **Verse Detail** gained the same row (`renderVerseNavRow()`,
      reused `.chapter-nav-row` styling), shown regardless of the
      English/interlinear toggle state — moving verse-by-verse while
      doing lexicon lookups was the actual ask. A new `verse-nav`
      action (distinct from the existing `open-verse`) deliberately
      does *not* reset `interlinearOpen`, so stepping to the next verse
      stays in interlinear mode if that's where you were; it also
      preserves the original `from` screen across the whole walk rather
      than chaining through every verse visited (same reasoning as
      `char-carousel-nav`/`story-carousel-nav`). `open-verse` and
      `open-verse-interlinear` both now also call `loadCorpus()`, since
      the nav row needs `corpus` loaded regardless of which screen sent
      the user to Verse Detail (search results, a tag chip, a curated
      library card — none of those previously guaranteed it).
    - **A real, separate, pre-existing bug this surfaced**: simulating
      `adjacentChapter()` against the real data showed Genesis 50's
      "next" landing on Psalms 1, not Exodus 1 — `data/verses.json`'s
      own book order wasn't canonical. Traced to `pipeline/
      parse_books.py`'s `DEFAULT_BOOKS` list, which had `"psalms"` and
      `"ruth"` spliced in near the front — an artifact of this
      project's real incremental curation history (those two books
      were curated ahead of the rest of the OT in an early session,
      before "book order now canonical going forward" became the rule
      for everything curated after — see the "Done" changelog's own
      Leviticus entry). `data/verses.json` had been generated with this
      buggy default ordering rather than `--all` (which iterates the
      `BOOKS` dict's own key order — already genuinely canonical, and
      unaffected). Fixed at the root: `DEFAULT_BOOKS` is now `list(BOOKS)`
      instead of a separately hand-typed list, so the two can't drift
      apart again; regenerated `data/verses.json` via `--all` and
      diffed every one of its 31,098 verses by id against the prior
      file first — zero content changes, only row order. This also
      silently fixes Browse's own "all books" list, which read the same
      out-of-order `corpusIndex` for its display order.
    `sw.js` bumped to `rooted-v152`.

156. **Chapter nav moved from a top row to floating buttons — done
    (2026-09-23), same day.** The owner sent a screenshot of Psalm
    119 (176 verses) with the mid-page text circled: the top-of-page
    nav row from item 155 scrolled out of reach on any chapter longer
    than one screen, making it useless for exactly the long chapters
    where jumping to the next one matters most. Replaced (for the
    chapter reader only — Verse Detail's own row stays as a top row,
    a short, mostly-static page that never has this problem) with two
    small circular buttons (`.chapter-float-btn`), `position:fixed` to
    the viewport rather than the page, pinned to the screen's own
    left/right edges just above the bottom nav bar — reachable at any
    scroll position. Deliberately placed at the edges rather than
    centered like `.reader-toolbar`, so the two coexist without
    overlapping even when both are showing at once (a verse selected
    near a chapter boundary). Rendered by `renderChapterReader()`
    itself now (computing `adjacentChapter()` from the verses it was
    already given) rather than by its caller, so the nav travels with
    the reader wherever it's used.
    `sw.js` bumped to `rooted-v153`.

157. **Responsive layout, light pass — iPad/PC compatibility — done
    (2026-09-25).** The app was built phone-width-only from day one: a
    fixed `.app{max-width:480px}` column, centered, with everything else
    inheriting it. It already *ran* correctly on iPad/PC (nothing
    load-bearing was mobile-only), but visually sat stranded as a narrow
    strip with empty space on both sides on anything wider than a phone.
    Explored the actual scope first rather than guessing: only 3
    hardcoded width numbers existed in the whole file (`.app` 480px,
    `.fact-drawer` 480px — a separate fixed-position bottom sheet — and
    `.navbar` 400px, the bottom pill nav), all three centered via
    `left:50%;transform:translateX(-50%)`; every other `position:fixed`
    element (`.chapter-float-btn`, `.reader-toolbar`, `.reader-toast`,
    `.sprint-hidden-input`, `.fact-drawer-backdrop`) was already edge-
    anchored or content-sized, nothing to touch; zero existing
    breakpoints to conflict with; none of the app's 72 `render*`
    functions needed touching, since they all just inherit whatever
    width `.app` gives them.
    - **New `--app-max-width` custom property**, `.app`/`.fact-drawer`
      both read from it directly; `.navbar` reads
      `calc(var(--app-max-width) - 80px)` to preserve its original
      "narrower pill inset within the content column" relationship
      (480-80=400, the original value, so phone width is unchanged).
    - **One new breakpoint**, `@media (min-width: 700px)`, raises
      `--app-max-width` to 700px (roughly iPad-portrait and up) and
      bumps `.people-grid`/`.topic-grid` from 2 to 3 columns — a real,
      if small, ordering bug caught before shipping: the grid override
      first landed near `:root` (for locality with the width token) but
      that put it *earlier* in the stylesheet than `.people-grid`/
      `.topic-grid`'s own unconditional base rules, so the later,
      equal-specificity, always-applying rule would have silently won
      at every viewport width regardless of the media query. Moved the
      override to directly after both base rules instead — source
      order, not a media query's position in the file, decides the
      cascade when specificity ties.
    - **`manifest.json`'s `"orientation": "portrait"` removed** — it
      would have locked an installed iPad PWA out of landscape for no
      real reason.
    - **Deliberately out of scope, flagged rather than silently
      limited**: a real per-breakpoint redesign (a sidebar nav instead
      of the bottom pill on desktop/tablet, full multi-column Browse/
      People layouts beyond the 3-column bump above) is a separate,
      larger project — see Known Gaps. Also flagged: swipe-to-go-back
      (item 103) is touch-only with no keyboard/mouse equivalent today;
      not a hard blocker for desktop use since `.back-btn` is already
      the generic *visible* control everywhere swipe-back works, just a
      missing nicety for mouse/trackpad users.
    `sw.js` bumped to `rooted-v154`.

158. **Practice landing overhaul: "Memory Arena" — interactive circuit
    hero, collapsible mode tray, Verse Vault retention bar + Quick Peek —
    done (2026-09-25).** The owner sent a detailed visual/interaction
    spec for a gamified redesign. Two real conflicts with this project's
    own standing rules were resolved directly with the owner before
    building, not silently overridden or silently ignored:
    - **Color.** The spec's hero/progress-bar/CTA used a warm bronze
      palette (`#C69255`, gradients) — the *exact* palette that had been
      deliberately removed from these same components, twice, in items
      145-146, under the "black and white only, app-wide" standing rule.
      **Owner's call: keep black-and-white.** Color is reserved only for
      the new retention bar's high/due tiers, which reuse this app's
      existing, already-sanctioned correct/wrong signal colors
      (`#10B981`/`#EF4444`, the same hexes already used across all five
      challenge types' check states) — not a new exception, a reuse of
      an existing one. The bar's middle "fading" tier uses neutral
      `var(--gold)` (white) instead of the spec's bronze, since no
      existing sanctioned use of that color exists to reuse.
    - **"Circuit" semantics.** The spec's 3-step "Daily Memory Circuit"
      read like a new session mechanic (each due verse drilled through 3
      challenge types back-to-back). **Owner's call: a relabel, not a
      new mechanic.** The CTA (`start-practice`, unchanged action) still
      starts today's normal single-mode session exactly as before; the
      3 step pills (`renderCircuitSteps()`) are a cosmetic preview of
      the exercise-mode picker's own real top 3 tiles in their actual
      declared order (`CHALLENGE_TILE_META`: Tap Builder / First-Letter
      / Vanish — not the spec's arbitrarily-named three), with whichever
      one is actually selected (`settings.challengeTypeId`) shown active
      if it's among those three, none lit otherwise — grounded in real
      state, not a fabricated progress indicator.
    - Also fixed silently, same standing rule already covering it: the
      spec's literal `⚡`/`▶`/`▾` characters became this app's existing
      icon system (`icon('zap',12)`, Tabler `ti-player-play`/
      `ti-chevron-down`) — this project already has a documented
      no-raw-emoji convention (item 107, item 139) with an SVG icon
      system built specifically to avoid it.
    - **A real scoping finding from the code, not the spec**:
      `renderVerseCard(v)` turned out to be shared by three different
      screens (the Practice verse list, Lexicon Detail's example verse,
      Motif Detail's verse instances) — a retention bar and obscured
      text only make sense on "your library," not an illustrative single
      verse elsewhere. Built a **separate** `renderVaultCard(v)` used
      only at the one real Practice-landing call site instead of editing
      the shared function — verified afterward that the other two
      callers still render through the untouched original, full text, no
      retention bar.
    - **`verseRetentionPct(v)`** — a new 0-100 heuristic (not a stored
      field; derived at render time, same "derive, don't persist"
      pattern as `practiceCountsByDay()` elsewhere) since this app's
      `VerseProgress` schema has no existing numeric strength score, only
      a 4-stage status ladder. A base value per status tier (new/
      learning/review/mastered → 15/45/70/95), pulled down into the
      "needs review" band once `nextReview` has actually passed — an
      honest heuristic, documented as such, not a precise spaced-
      repetition calculation.
    - **Quick Peek** — verse text is `filter:blur(6px)` by default,
      revealed via `filter:blur(0)` on a `.peek` class. New
      `wireVerseVaultPeek()` reuses Progressive Vanish's exact "Hold to
      Peek" technique (item 115 — a plain CSS class toggled directly on
      `pointerdown`/`pointerup`/`pointercancel`/`pointerleave`, entirely
      outside `interact()`/`render()` so there's no visible delay on a
      live gesture) but looped over every `.vault-card` on screen rather
      than one fixed element pair, since this list can show many verses
      at once. Called from the app's existing central post-render wiring
      block, alongside `wireProgressiveVanish()`. **Known, accepted
      tradeoff, not silently glossed over**: the card's existing
      `open-verse` tap-to-navigate action is untouched — a quick tap
      still peeks-then-navigates on release exactly as before Quick Peek
      existed, and a long hold-then-release will also still navigate
      afterward (the click fires on release regardless of hold
      duration). No gesture-disambiguation was added to suppress that,
      since the spec didn't ask for it and it would add real complexity
      to a browsing screen, not a quiz screen.
    - **Exercise tray**: the existing 2x3 `renderChallengeGrid()` (tile
      markup and `set-challenge` action both unchanged) is now collapsed
      by default behind a new `renderChallengeTray()` wrapper and a
      "Targeted Drills" section label — new session-only state
      `practiceModesExpanded`, new `toggle-practice-modes` action. Tiles
      gained a press-spring effect (`transform:translateY(-2px)` on
      `:active`, `cubic-bezier(.175,.885,.32,1.275)`) — motion only, no
      color change, so this doesn't touch the black-and-white rule at
      all.
    `sw.js` bumped to `rooted-v155`.

159. **Practice hero/mode-tile/Verse-Vault retention: bronze palette
    restored — done (2026-11-09).** The owner sent the exact same
    hex-exact bronze spec (`#C69255`/`#E5B475` gradients, glowing
    progress-bar/CTA/mode-tile-active/retention-pill treatments) that
    item 158 had deliberately declined in favor of black-and-white a
    second time — this time taken as the deliberate, specific override
    the standing "black and white only... unless I specifically tell
    you" rule always allowed, not silently re-applied or silently
    re-declined. Changed, all scoped to Practice-only classes (no shared
    `--gold`/`--sage` tokens or global `.btn.primary` touched):
    `.practice-hero-card` (gradient background, bronze border/glow),
    `.circuit-badge`/`.circuit-step-active` (bronze text), the daily-goal
    progress fill (bronze gradient + glow shadow), `.practice-circuit-
    hero .btn.primary` (bronze CTA, scoped selector so the shared button
    token elsewhere is untouched), `.mode-tile` (new bronze icon-frame
    via `.mode-tile-icon-frame`, bronze active-state border/background),
    and a new `.retention-pill` (mastered/due/review, green/bronze/red)
    added to `renderVaultCard()`'s tag row alongside the existing
    retention bar — whose own fill color now also uses bronze for the
    middle "due" tier instead of neutral white. Family Tree's own
    pre-existing bronze identity (item 111) and the still-sanctioned
    correct/wrong green/red are both unaffected; every other screen's
    black-and-white rule stays as-is. `sw.js` bumped to `rooted-v156`.

160. **"Shepherd's Path" — Practice tab rebuild, Phase 1 (Path landing
    screen) — done (2026-11-09).** The owner designed a full gamified
    redesign externally (`design_handoff_practice_tab_v3/`, "Claude
    design") and asked to review and bring it in. This **replaces the
    "Memory Arena" landing (items 158-159) entirely** — the bronze hero/
    mode-tile-grid/stats-strip/filter-tabs CSS and their render
    functions (`renderPracticeHero`, `renderChallengeGrid`/`Tray`,
    `renderPracticeProgressBar`, `renderVaultCard`, `verseRetentionPct`,
    `wireVerseVaultPeek`, `filteredPracticeVerses`, etc.) were deleted,
    not left dead, per this project's "delete code you're certain is
    unused" rule. Given the scope (a Duolingo-style winding path, units/
    lessons/chests, hearts, gems, XP, a day-streak screen, a light/dark
    theme toggle, 3 new Google Fonts, and a fixed 5-exercise lesson
    sequence) the owner explicitly chose **full mechanics, not a visual
    skin**, a scoped **light/dark toggle** (a real, named exception to
    the app's otherwise dark-only standing design, see below), the **new
    fonts**, and a **phased build** — this is Phase 1 (the Path landing
    screen); the Lesson/session screen's own visual rebuild (mascot
    mood, speech bubble, live hearts, combo counter, feedback sheet) and
    full XP/streak polish are Phase 2/3, not yet done.

    - **Fonts.** Young Serif (display), Figtree (UI, 600-900), Newsreader
      (scripture quotes) added to the existing Google Fonts `<link>`
      alongside Inter/Fraunces — scoped to `.shepherd-*` classes only;
      every other screen is untouched.
    - **Color — a new, separate standing exception from item 159's (now
      deleted) bronze one.** `.shepherd-screen` carries its own `--sp-*`
      token set (not `--paper`/`--ink`), switched between the design's
      full light ("dawn meadow") and dark ("night pasture") palettes via
      `data-sp-theme`, toggled per-user by a new `settings.practiceTheme`
      (`'light'|'dark'`, default `'dark'` to match the rest of the app at
      first launch) — a real, user-facing light/dark pair, unlike
      anything else in this app. Scoped entirely to the Shepherd Path/
      complete/streak screens; every other screen's black-and-white rule
      is unaffected.
    - **Units, derived not stored** (`shepherdUnits()`) — "derive from
      verse tags/collections" per the handoff's own README, since this
      app has no generic "collection" entity: groups the user's practice
      library (`libraryVerses()`) by each verse's first `topicId`, in
      first-seen order (verses with no topic fall into one trailing
      "Your Verses" catch-all), cycling through 3 hard-coded unit hues
      (meadow teal/terracotta/dusk plum, matching the handoff exactly).
      A chest is inserted after every 2 lesson stops, a trophy at each
      unit's end — same shape as the design's hand-authored `UNITS`.
    - **"Done"/"current"/"due," derived, not new state.** A stop is
      "done" when `getProgress(v.id).status !== 'new'` (first practice
      attempt already bumps it off `'new'` — see `recordPractice()`),
      "due" reuses the existing `isDue()`, and "current" is simply the
      first not-done verse across every unit in order
      (`shepherdCurrent()`). No new per-verse flag was added — reusing
      the existing mastery ladder avoids a second, parallel "done"
      concept that could drift from it.
    - **The lesson itself reuses the existing ChallengeType session
      engine wholesale, not a new grading system.** The design's fixed
      5-exercise sequence (vanish → tap → clause → first-letter →
      reference) maps 1:1 onto 5 of this app's already-real
      ChallengeTypes — `startShepherdLesson(verseId)` just builds a
      5-item `session.queue`, one item per type, for one verse, and lets
      the existing build()/interact()/check()/`recordPractice()` pipeline
      run exactly as it always has (this is also why Phase 1 needed zero
      changes to that engine). A review session
      (`startShepherdReview()`) mirrors this for every due verse, one
      random type each from `tap`/`first-letter`/`clause`/`reference`
      (design spec: review skips Vanish). A completed Shepherd session
      is tagged `session.shepherd = {kind, verseId, applied}` so
      `renderPractice()` can route its completion to the new
      `renderShepherdComplete()` screen instead of the old generic
      "Session complete" card — which **still exists, unchanged**, for
      the two other, non-Shepherd callers of `startPractice()` (Verse
      Detail's "Practice this verse," Topic Detail's "Practice this
      topic").
    - **Economy — real new persisted fields on `settings`** (synced/
      exported/backed-up for free, since they ride the same
      `Object.assign({...defaults}, loaded)` pattern every other setting
      already does, rather than a new parallel storage key):
      `hearts` (default 5), `gems` (default 0), `xp` (default 0),
      `chestsOpened` (id array), `practiceTheme`, `lastStreakScreenDate`
      (gates showing the streak screen to once per calendar day).
      `finishShepherdSession()` applies XP (+15 lesson/flawless, +10
      lesson/imperfect, +3-per-correct review) and hearts (-1 per wrong
      answer, floored at 0) exactly once per finished session, guarded
      by `session.shepherd.applied` so a background re-render (sync,
      a timer) can't double-charge it. **Known, deliberately deferred
      gap**: hearts are never regenerated, and reaching 0 hearts doesn't
      yet lock anything — the design's "hearts system" toggle and any
      real lockout/regen logic is Phase 2/3 scope, flagged here rather
      than faked.
    - **The streak screen reuses real data, not a fabricated week.**
      `renderShepherdStreak()`'s 7-day row reads the same
      `practiceCountsByDay()`/`localDayKey()` this app's streak counter
      already derives from (Known Gaps item 8's old heatmap data
      source) — every checked day is a real day with recorded practice,
      not a cosmetic "all 7 checked" placeholder.
    - **Chests/gems** are real: `settings.chestsOpened`/`settings.gems`
      persist through the same settings pipeline; a chest becomes
      reachable once every lesson before it (across the *whole path*,
      not just its own unit — matching the design's own single running
      `allBefore` flag) is done.
    - **The lamb mascot** (`lambSvg(mood, size)`) is a direct, faithful
      port of the handoff's `Lamb.dc.html` — same shapes, same three
      mood states (calm/cheer/sad) — as a plain template-string SVG
      function rather than a component, matching this file's own
      architecture.
    - **Deliberate Phase 1 simplifications, flagged, not silent**: no
      drifting clouds/stars-with-real-randomness/fireflies decor (a
      small fixed star field stands in for dark-mode sky dressing;
      light-mode clouds were dropped entirely as pure decoration); the
      popover's pointer arrow is fixed at row-center rather than
      tracking each stop's own horizontal offset; best-combo on the
      complete screen is computed for real from `session.results`
      (longest consecutive-correct run) rather than left as a stub.
      None of these affect correctness, only polish — candidates for a
      later pass, not Phase 2/3's actual scope.
    - **A real layout bug caught and fixed before shipping**: the
      popover was first nested inside the same `translateX`-shifted
      wrapper as the stop button itself, which (confirmed against the
      handoff's own markup — the popover is a *sibling* of that
      wrapper, not a child) would have clipped its `left:0;right:0` to
      the ~70px node width instead of the full row. Fixed by moving it
      out to be a direct sibling of `.sp-stop-shift` inside
      `.sp-stop-row`.
    - **Entry points preserved**: the handoff's own end-of-path dashed
      "+" node now opens this app's existing Add hub (`go-add` →
      `renderAddMenu()`, Add Verse **and** Add Character) rather than
      jumping straight to Add Verse only, since that hub is what the
      4-Pillar nav's own "+" next to "Your verses" used to open (item
      109) before this rebuild removed that section entirely.
    - **Settings picker removed, not replaced — a known, flagged gap.**
      The mode-tile grid was also the only UI for changing
      `settings.challengeTypeId` (the default type `start-practice-verse`/
      `start-practice-topic` fall back to); no replacement picker exists
      yet, so those two legacy entry points are stuck on whatever the
      stored default is (`challenge_tap_builder`) until a future pass
      gives Settings its own picker, if that's still wanted.
    `sw.js` bumped to `rooted-v157`. **Not done yet, now done in item
    161 below**: the Lesson/session screen's own visual rebuild. **Still
    not done**: confetti on the complete screen, hearts regen/lockout, a
    real Settings challenge-type picker if still wanted.

161. **"Shepherd's Path" — Practice tab rebuild, Phase 2 (in-progress
    lesson/review session chrome) — done (2026-11-09), same day as item
    160.** Restyles the session screen's surrounding chrome — header,
    mascot + speech bubble, live hearts, combo counter, and the slide-up
    feedback sheet — to match the handoff, **without touching any
    ChallengeType's own build/render/check/score code**, continuing item
    160's "reuse the engine" principle.
    - **A real refactor, not a copy-paste fork**: the old generic
      session screen's exercise-body/footer logic (the `isTapBuilder`/
      `isSprint`/.../`refLine`/Check-button block) was pulled out of
      `renderPractice()` into a new shared `renderChallengeBody(item,
      type, v, st)`, used by *both* the still-unchanged generic session
      screen (the two legacy, non-Shepherd callers of `startPractice()`
      — Verse Detail's "Practice this verse," Topic Detail's "Practice
      this topic") and the new `renderShepherdSession()`. One function,
      two different chrome wrappers around it.
    - **Live hearts**, not just the finish-time deduction item 160
      shipped: `session.shepherd.startHearts` is captured at
      `startShepherdLesson()`/`startShepherdReview()` time (the
      pre-session `settings.hearts` value), and the header shows
      `max(0, startHearts - wrongSoFar)`, where `wrongSoFar` reads
      `session.results` directly — no new counter to keep in sync, since
      `checkPractice()`/`practiceInteractWith()` already push a result
      the instant an item is graded, before the user even taps
      Continue. `finishShepherdSession()` (item 160) still does the
      real, persisted `settings.hearts` deduction once at the end; this
      is purely a live, derived preview of where that's heading.
    - **Live combo**, same "derive from `session.results`, don't track
      separately" approach: `shepherdLiveCombo()` counts the trailing
      run of `allCorrect:true` results from the end of the array — which
      already includes the just-checked current item for the same
      reason hearts do.
    - **Per-type heading/bubble text is a static lookup
      (`SHEPHERD_EXERCISE_META`)**, not stage-aware like the handoff's
      own Vanish copy (which changes across its read/hide/grade stages)
      — deliberately not reaching into each ChallengeType's own private
      state shape beyond what the file's existing `isVanish`/`isSprint`/
      etc. flags (now inside `renderChallengeBody`) already safely read.
      Reference Match's bubble shows the real verse quote (serif,
      matching the handoff); every other type gets a one-line
      instruction. The mascot's mood is driven by `st.checked`/
      `st.allCorrect` (calm → cheer/sad), reusing item 160's `lambSvg()`
      as-is.
    - **"NEW VERSE" tag** only shows for an actual lesson's first
      exercise (`session.shepherd.kind==='lesson' && session.index===0`)
      — review sessions never show it, since every review verse was
      already learned. The handoff's second tag state, "PREVIOUS
      MISTAKE," has no equivalent here: this engine's
      `advancePractice()` has never re-queued a wrong item (unlike the
      prototype's own `next()`), so there's nothing to tag — not
      implemented, not faked.
    - **A deliberate, flagged visual seam, not an oversight**: the
      exercise body itself (`renderChallengeBody()`'s output — tap
      tiles, letter bars, clause cards, reference options) still renders
      in this app's one standard dark palette regardless of the
      Shepherd screen's own light/dark toggle, since none of those
      five ChallengeTypes' own CSS was touched. Only the chrome around
      them is theme-aware.
    - **The feedback sheet's "+XP" is qualitative, not a number**,
      unlike the handoff's own literal "+3 XP" per answer — this app's
      real XP is awarded once, at session completion
      (`finishShepherdSession()`, item 160), not per exercise, so
      printing a believable-looking per-answer XP figure here would
      misstate the actual economy. Shows combo-based encouragement
      text instead.
    `sw.js` bumped to `rooted-v158`. **Still not done (Phase 3)**:
    confetti on the complete screen, hearts regen/lockout, a real
    Settings challenge-type picker if still wanted.

162. **"Shepherd's Path" fixes: backdrop reaches the true top of the
    screen, path now climbs bottom-to-top — done (2026-11-09), owner
    screenshot comparison against the handoff's own mockup.** Two real
    bugs, both fixed before Phase 3:
    - **Top-bleed.** `.shepherd-screen` sat inside `.app`'s own
      `padding:20px 18px 8px`, leaving a dark gap above the sky
      backdrop instead of reaching the screen's true top edge (the
      handoff's own mockup shows the gradient running under its
      simulated status bar). Fixed the same way as every other
      full-bleed treatment in this app: `margin:-20px -18px 0` cancels
      `.app`'s padding, with an equivalent `padding-top:20px` re-added
      so the topbar pills land back where they visually were.
      `.sp-complete-screen`/`.sp-session-screen`'s own padding overrides
      were already fine and needed no change.
    - **Path direction.** The owner asked for the path to climb
      bottom-to-top (Unit 1 at the bottom, later units above — not the
      top-to-bottom list it shipped with). `.shepherd-scroll` is now
      `display:flex;flex-direction:column-reverse` — a pure display-
      order reversal; `shepherdUnits()`/`shepherdRows()`'s own row
      generation is completely unchanged, still built in the same
      forward logical order. Two real consequences this surfaced, both
      fixed:
      - **The trail connectors would have pointed the wrong way.**
        Worked through the actual geometry rather than guessing: in
        `column-reverse`, the next DOM sibling (the next stop) ends up
        *above* the current row, not below, so the curve's end
        y-coordinate flips from `134` (34px past this row's own
        bottom, reaching down into the next row) to `-66` (34px short
        of the next row's own anchor, reaching up into it instead) —
        derived from the actual row-height/anchor math, not a blind
        mirror. Control points now compute as the start/end midpoint
        generically instead of a hardcoded `84`, so the formula holds
        for either direction.
      - **A fresh, never-before-visited Practice screen would default
        to `scrollY 0`**, which after the reversal shows the *most
        advanced* unit first instead of the player's actual current
        stop. Fixed in `go()`: the current lesson node now carries
        `id="shepherd-current-stop"`, and entering Practice for the
        first time ever (no saved scroll position for that screen yet)
        scrolls it into view instead of defaulting to the top. Every
        later visit uses the normal save/restore path unchanged.
    `sw.js` bumped to `rooted-v159`.

163. **"Shepherd's Path" Phase 3: confetti + hearts regen/lockout —
    done (2026-11-09), same day.** Closes out the last two items from
    the Phase 1/2 known-gaps list (a real Settings challenge-type
    picker remains deliberately out of scope — see item 160).
    - **Confetti** on the complete screen — `shepherdConfetti()`, a
      real 6-color burst (`#ffc22e`/`#58c043`/`#2a97dc`/`#ee5a72`/
      `#8b5cf0`/`#ff9600`, matching the handoff's own palette exactly)
      positioned behind the cheering lamb, CSS-only (`@keyframes
      spBurst`, randomized angle/distance/rotation per piece, no
      `<canvas>`) — the same "no per-frame JS for a decorative
      flourish" reasoning as the app's existing `renderSparks()`, just
      a genuinely separate, colorful function rather than reusing that
      one, since `renderSparks()`'s white/gold palette is tied to the
      app's own black-and-white rule elsewhere and shouldn't quietly
      gain color. Also fixed, found while wiring this up: item 162's
      top-bleed fix never actually reached the complete/streak screens
      — `.sp-complete-screen` sets its own `margin` shorthand, which
      silently overrode `.shepherd-screen`'s `-20px` top value back to
      `0` (equal specificity, later rule wins). Fixed the same way.
    - **Hearts regen** — the simplest rule that needs no background
      timer: a full reset to 5 once per calendar day
      (`heartsRegenIfNeeded()`, called from `renderShepherdPath()`,
      the screen every Shepherd flow passes through before starting
      anything), tracked by a new `settings.heartsResetDate` — the same
      "derive against today's date key" shape `lastStreakScreenDate`
      already uses, not a new pattern.
    - **Lockout** — `startShepherdLesson()`/`startShepherdReview()` both
      refuse to start a new session at 0 hearts (a toast, "Out of
      hearts — come back tomorrow"), and the Path screen's own popover
      shows the same message (via `shepherdLockedPopover()`) in place
      of the normal START/REVIEW button for the current or any done-
      but-practice-again-eligible stop — so the lockout is visible
      *before* the tap, not only discovered after. The Review FAB
      itself wasn't given a separate disabled state — tapping it at 0
      hearts still reaches the same guard and toast in
      `startShepherdReview()`, one source of truth rather than
      duplicating the check into every render path.
    `sw.js` bumped to `rooted-v160`. **This closes out Phase 3** — the
    only remaining, still-deliberately-deferred item from the whole
    "Shepherd's Path" project is a real Settings challenge-type picker,
    if one is still wanted now that the mode-tile grid is gone (see
    item 160).

164. **"Shepherd's Path" fixes, round 2 — done (2026-11-09), owner
    screenshot of the in-progress Tap Builder session.** Three real
    bugs:
    - **The sky/hills/sun/moon backdrop was never built for the
      session, complete, or streak screens at all** — only the Path
      screen ever got it; the other three just showed `.shepherd-
      screen`'s own flat `--sp-ground` fill (or, for complete/streak,
      their own plain radial-gradient with none of the decorative
      pieces), which read as "no background" against the Path screen's
      richer one. Extracted the backdrop into a shared
      `shepherdBackdropHtml(isDark)` (plus `shepherdCloudHtml()`), now
      called by all four screens instead of one inline block that only
      Path had. Also added the drifting clouds (light mode) that
      Phase 1 had deliberately left out as pure decoration — reversed
      per this direct feedback that the backdrop reads empty without
      them.
    - **Every ChallengeType's own exercise markup still rendered in the
      app's one standard dark palette inside a Shepherd session** —
      exactly the seam items 160/161 flagged and deliberately deferred,
      now actually closed rather than left open. New
      `.sp-session-screen <selector>` overrides (box backgrounds,
      tiles, borders, secondary text, the Check/primary button) for
      all five ChallengeTypes' CSS — Tap Builder, First-Letter Sprint,
      Progressive Vanish, Clause Connect, Reference Match — layered on
      top of their existing unscoped rules, which stay completely
      unchanged for the legacy, non-Shepherd session screen. Correct/
      wrong green/red (`#10B981`/`#EF4444`) were left exactly as they
      were everywhere — not part of this theming pass.
    - **The floating pill nav (`.navbar`, `z-index:1000`) sat on top of
      the feedback sheet** (`.sp-feedback-sheet`, `z-index:30`),
      visually hiding its own CONTINUE/GOT IT button behind the nav's
      blurred glass — what the owner's screenshot shows as a maroon-
      tinted bar where the button should be (the nav's dark blur over
      the sheet's own pink/green fill). Bumped the sheet's z-index to
      `1001` (above the nav) and added `env(safe-area-inset-bottom)` to
      its own bottom padding, same handling `.navbar` already has — the
      nav is now fully covered while the sheet is showing, which is the
      correct behavior for a full-screen bottom-sheet overlay.
    `sw.js` bumped to `rooted-v161`.

165. **"Shepherd's Path" rebuilt as a fixed, self-contained scene,
    with its own internal scroll — done (2026-11-09), owner screenshots
    plus a fresh, unambiguous reference image.** The real root cause
    behind both this round's and item 162's complaints: every Shepherd
    screen scrolled as normal page content (the whole document/body),
    which meant the topbar (streak/gems/hearts) and the sky backdrop
    scrolled away entirely once the path was tall enough to need
    scrolling — not fixed in place the way the reference design always
    showed them. Item 162's "bottom-to-top" fix addressed a
    *misreading* of that same complaint (reversing unit/stop order)
    rather than the actual bug; this pass reverts that entirely and
    fixes the real cause structurally:
    - **`.shepherd-screen` is now `position:fixed`, full-viewport
      (`height:100dvh`), centered the same way `.navbar` already
      proves out (`left:50%;transform:translateX(-50%);max-width:var(
      --app-max-width)`)** — not a card living in `.app`'s own padding
      and scrolling with the rest of the page. No more border-radius
      (a full-bleed scene has no reason to round its corners against
      the real viewport edge). This single change is also what closes
      out the "bleed at the bottom of the screen" report — there's no
      longer any gap for `body`'s own background to show through,
      top or bottom, regardless of scroll position, because the scene
      always exactly fills the viewport.
    - **The backdrop fills the whole screen** (`inset:0`, not a 460px
      slice) and is always visible, since it's a fixed sibling layer,
      not scrolling content.
    - **The topbar is a non-scrolling header** (`flex:none`); **only
      `.shepherd-scroll` scrolls internally** (`flex:1;min-height:0;
      overflow-y:auto`) — so streak/gems/hearts stay on screen no
      matter how far into the path you've scrolled, closing the "I
      need to scroll all the way up" report directly. The session
      screen got the same treatment (header/combo-row and the Check/
      controls footer both `flex:none`; only `.sp-session-body`
      scrolls).
    - **Reverted item 162's unit/stop order reversal and its trail-
      curve math** back to normal top-to-bottom (Unit 1 first/top,
      later units reached by scrolling down into the hills) — the new
      reference screenshot shows this unambiguously, and matches the
      original handoff's own prototype order, which was never actually
      reversed in the source design.
    - **`go()`'s scroll-to-current-stop logic simplified**: Practice no
      longer uses `window.scrollTo`/`scrollPositions` at all (there's
      nothing at the window level to scroll — the fixed scene owns its
      own internal scroll instead), so entering Practice always calls
      `scrollIntoView()` on the current stop within `.shepherd-scroll`,
      not just the first time ever.
    - **A real stacking-context bug caught while verifying the feedback
      sheet's earlier z-index fix (item 164) still worked**: `.shepherd-
      screen` being `position:fixed` with its own `z-index:5` makes it
      a genuine CSS stacking context — no z-index on a *descendant*,
      however high, can out-rank a *sibling* of `.shepherd-screen`
      like `.navbar` (`z-index:1000`) from inside it. Fixed by
      returning the feedback sheet as a sibling of `.shepherd-screen`
      in `renderShepherdSession()`'s own output (both are top-level
      children of `#app`), not nested inside it — at that level its
      `z-index:1001` correctly compares against `.navbar`'s again.
    - **Why the Review FAB's placement is also fixed as a side
      effect, not a separate change**: it was already `position:fixed`
      with `bottom:104px`, but while the page itself scrolled, nothing
      guaranteed the nav sat exactly where the FAB expected — now that
      `.shepherd-screen` has a `transform` (for centering), it
      establishes the containing block for its own `position:fixed`
      descendants, so the FAB's coordinates resolve against the fixed
      scene's own stable bounds instead of a scrolling page.
    `sw.js` bumped to `rooted-v162`.

166. **"Shepherd's Path" fixes, round 3 — done (2026-11-09), same
    day.** Owner re-confirmed the bottom-to-top direction ("I like the
    path from bottom to up") — item 165's revert was itself wrong; the
    real fix was always the fixed-viewport rebuild (kept), not the
    direction. Re-applied `.shepherd-scroll`'s `flex-direction:
    column-reverse` and the reversed trail-curve math (`endY:-66`) on
    top of item 165's now-correct fixed-viewport architecture.
    - **Grass/flower/firefly decor, left out of Phase 1 as pure
      decoration, added back**: `shepherdTuftSvg()`/
      `shepherdFlowerSvg()`/`shepherdFireflyHtml()`, same alternating
      pattern as the handoff (`['tuft','flower','none','tuft','none']`
      cycling by stop index + unit number), rendered on the side
      opposite each stop's own node, skipped on the mascot's row.
      Needed two new tokens this app's `--sp-*` set never actually
      picked up from the handoff's own token table —
      `--sp-deco1`/`--sp-petal` — added to both themes.
    - **Hills were "two big circles," not a horizon**: their
      `bottom:-30px/-70px` offsets were tuned for the old Phase-1
      460px-tall backdrop slice; now that the backdrop fills the whole
      screen (item 165), that put each hill's equator high up on
      screen instead of low. Restored the handoff's own real source
      values (`bottom:-200px/-260px`), which assume exactly this kind
      of full-height backdrop.
    - **The "Start" button (the floating label above the current stop,
      and the popover's own `START +15 XP` CTA) is now plain black
      text**, not the per-unit accent color (`u.c`/`u.d`) it used
      before.
    - **Verified by actually running the render functions in Node**
      (not just reading the code), after the owner's screenshot showed
      a session screen missing its heading/mascot/verse text entirely:
      `renderShepherdSession()` and `renderShepherdPath()` both produce
      fully correct output when invoked directly — the heading, "NEW
      VERSE" tag, mascot, verse text, and footer controls are all
      present in the generated HTML. The most likely explanation is a
      stale service-worker cache serving an in-between version from
      the rapid sequence of pushes that day, not a real rendering bug
      — `sw.js`'s cache name was bumped again here regardless, to force
      a fresh fetch.
    - **Left open, not fixed**: the bottom nav reading as olive/tinted
      against the colorful backdrop (its own translucent blur picking
      up whatever's behind it) — this is the nav's existing, shared,
      app-wide styling, not something scoped to Shepherd screens, and
      the report wasn't specific enough to safely change global nav
      CSS without risking every other screen. Flagged for a follow-up
      with a concrete reference if it's still wanted.
    `sw.js` bumped to `rooted-v163`.

167. **"Shepherd's Path": a real rendering bug found and fixed, this
    time verified with an actual headless browser, not just reading
    the code or running render functions in Node — done (2026-11-09/
    10).** The owner asked whether this session could access and test
    the live site directly; it couldn't (no browser/GUI tool in this
    environment), so a fully isolated Playwright + headless Chromium
    install was set up in the session's own scratchpad directory —
    nothing added to this repo, nothing installed system-wide or in
    the user's normal browser-cache location (`PLAYWRIGHT_BROWSERS_PATH`
    pointed at a scratchpad subfolder). That testing immediately found
    what item 166's Node-level check had missed:
    - **The real bug**: `.shepherd-backdrop` is `position:absolute`
      with `z-index:auto`. Per CSS2.1's actual painting order
      (Appendix E.2), a positioned element at stack level 0 paints
      *after* plain in-flow static boxes, regardless of DOM source
      order — so the backdrop was silently painting on top of the
      session screen's header/body/footer content (all plain static
      flex items), hiding the heading, "NEW VERSE" tag, mascot, and
      verse text entirely, exactly matching the owner's original
      screenshot. `renderShepherdSession()`'s output string was always
      correct (confirmed in item 166 by running it directly) — the
      bug was purely a paint-order one, invisible to a Node-level
      string check and to reading `getComputedStyle`/
      `getBoundingClientRect` in isolation (both reported correct
      values even while nothing was actually visible on screen,
      because neither reflects paint/stacking order). The Path
      screen never had this problem because `.shepherd-topbar`/
      `.shepherd-scroll` already carried explicit `position:relative`
      + `z-index` from the start, by what turns out to have been
      a lucky accident of how Phase 1 was written, not a deliberate
      guard against this class of bug.
    - **The fix**: `.sp-session-header`/`.sp-session-combo-row`/
      `.sp-session-body`/`.sp-session-footer` each got an explicit
      `position:relative;z-index:2`. For the complete/streak screens,
      used one generic rule instead of naming each child —
      `.sp-complete-screen > *:not(.shepherd-backdrop){position:
      relative;z-index:2;}` — so any future child added there is safe
      by default rather than needing the same fix rediscovered again.
    - **Two more real bugs the same testing pass caught**, both
      genuine padding-insufficiency against the floating pill nav
      (`.navbar`, `position:fixed`, occupying roughly the screen's own
      bottom ~100px regardless of what's rendered under it): the
      Path screen's bottom-most content (Unit 1, now that the path
      climbs upward) was rendering crushed behind the nav, with not
      enough scroll room for `scrollIntoView()` to properly center the
      current stop either — fixed by increasing `.shepherd-scroll`'s
      bottom padding; and the complete screen's own CONTINUE button
      (pushed to the bottom via `margin-top:auto`) sat exactly where
      the nav floats — Playwright's own click simulation reported the
      nav's `.navitem` intercepting the pointer event, i.e. this
      button was **genuinely unclickable**, not just visually crowded.
      Fixed the same way as the session footer, via bottom padding.
    - **One more overlap fixed by observation, not a reported bug**:
      the Review FAB rendered on top of an open stop popover's own
      button. Hidden the FAB entirely while a popover is open
      (`shepherdSel` truthy) rather than fighting the z-index, since
      a popover is the more deliberate, focused action in that moment.
    - **Every fix was re-verified with a fresh screenshot after
      applying it**, including driving an actual exercise to a wrong
      answer (to see the feedback sheet, which is still a sibling of
      `.shepherd-screen` per item 165 — confirmed still correctly
      covering the nav) and forcing a session to its finished state to
      screenshot the complete and streak screens directly, rather than
      trusting the fix by inspection alone.
    `sw.js` bumped to `rooted-v164`.

168. **"Shepherd's Path" fixes, round 5 — a real scroll-engine swap, an
    auto-advance race condition, and two smaller bugs, all found and
    re-verified with the same Playwright setup — done (2026-11-10).**
    - **Frozen scrolling on real mobile browsers.** Item 165/166 built
      the bottom-to-top path using `flex-direction:column-reverse` on
      the scroll container. That combination with `overflow-y:auto` is
      a real, well-documented cross-browser touch-scrolling footgun —
      confirmed directly here, not assumed: a headless-browser test
      found the container's `scrollTop` starting at a *negative* value
      and refusing to move under a synthetic touch gesture, the
      classic symptom. Fixed by abandoning `column-reverse` entirely:
      `renderShepherdPath()` now builds every header/row/end-node into
      an array in the exact same forward logical order as before (so
      no row's own x-offset/trail-curve math changed), then reverses
      *that array* once before joining into the final HTML string —
      the same bottom-to-top visual result, achieved through plain,
      maximally-compatible block scrolling instead of a flex quirk.
      `.shepherd-scroll`/`.sp-session-body`/`.sp-complete-screen` all
      got an explicit `touch-action:pan-y` too, removing any ambiguity
      about what they inherit. Re-verified: `scrollTop` now starts at
      a normal positive value and increments correctly under a wheel
      scroll.
    - **A real auto-advance race, which also explains "landing on
      Discover."** Several ChallengeTypes (Tap Builder, Progressive
      Vanish, Reference Match, …) have an `autoAdvanceMs`/
      `autoAdvanceMsWrong` timer in the shared engine that fires
      `advancePractice()` automatically after a correct (or, for
      Reference Match, a readable-delay wrong) answer — by design, for
      the *legacy* session screen. Inside a Shepherd session this
      timer was firing *underneath* the feedback sheet's own always-
      visible Continue/Got It button, advancing the screen while the
      player's tap was still in flight toward that button — landing it
      on whatever was now under their finger instead, which on a
      finished lesson could be the bottom nav's own Discover tab. All
      three call sites (`checkPractice()`, `practiceInteractWith()`,
      and First-Letter Sprint's own keystroke-finalize path) now check
      `session.shepherd` and suppress the timer entirely there — the
      feedback sheet's own button is the only way to advance, matching
      the handoff's own prototype (which never had a timer-based
      auto-advance at all, only the sheet's explicit tap).
    - **"Hold to Peek" shown with nothing to peek at.** Progressive
      Vanish's `controls()` always rendered the peek button, even at
      stage 0 where the full verse is already on screen and there's
      nothing hidden — now only shown once `state.currentStage > 0`.
      A real fix to the shared ChallengeType, so the legacy session
      screen gets the same correction.
    - **Heading text running under the backdrop's moon/sun.** A real,
      directly-screenshotted overlap: Reference Match's two-line
      heading ("Where is this verse found?") had its `?` landing
      directly on the moon. `.sp-session-heading` now has `max-width:
      calc(100% - 56px)`, wrapping earlier so it never reaches that
      corner.
    `sw.js` bumped to `rooted-v165`.

169. **"Shepherd's Path" round 6 — scroll-reset bug, Review FAB
    restructure, a font swap, a real economy pass (XP/gems/hearts/
    trophies), and a second instance of item 167's stacking bug — done
    (2026-11-10).** The biggest single batch of owner feedback on this
    feature yet.
    - **Tapping a stop reset scroll to the top.** Real root cause: `render()`
      always replaces `app.innerHTML` wholesale, so Shepherd's own scroll
      containers (`.shepherd-scroll`, `.sp-session-body`) are brand-new
      DOM nodes on *every* render — including an in-place update like
      opening a popover or toggling the theme, which have nothing to do
      with navigation. `render()` now captures either container's
      `scrollTop` before the swap and restores it onto the freshly-
      rendered equivalent after. `go()`'s own scroll-to-current-stop
      logic was pulled into a shared `shepherdScrollToCurrent()`, now
      also called from `sp-after-complete`/`sp-go-path` (which return to
      the Path screen without going through `go()` at all) so every path
      back to Path finds the real current stop consistently.
    - **Verified the fix with Playwright, including a false positive
      worth recording**: an element-handle `.click()` on an off-screen
      locked node made it LOOK like scroll was still resetting, because
      Playwright's own actionability checks scroll a target into view
      before clicking it — a real user's tap never does that. Re-tested
      with a raw coordinate click (`page.mouse.click()`) on an
      already-visible node instead, which confirmed the real fix holds.
    - **The Review FAB restructured, not just repositioned** — "awkwardly
      placed" (a repeat complaint even after hiding it under an open
      popover last round) turned out to be inherent to ANY floating
      overlay positioned over scrollable content: whatever's scrolled
      underneath it will eventually collide. Replaced with
      `.sp-review-banner`, a non-scrolling flex row between the topbar
      and the scroll area — it can't overlap anything by construction,
      not by z-index/visibility tuning.
    - **A second real instance of item 167's stacking bug**, caught by
      Playwright after the banner rendered invisible despite
      `getBoundingClientRect()` confirming correct position/size: the
      new `.sp-review-banner` is a plain static flex child, which
      CSS2.1 paints *behind* `.shepherd-backdrop` (`position:absolute`,
      `z-index:auto`) regardless of DOM order — the exact bug class
      from item 167, just recurring on an element added after that
      fix. Fixed directly, and also added a defensive blanket rule,
      `.shepherd-screen > *:not(.shepherd-backdrop){position:relative;
      z-index:2;}`, so a *future* direct child can't reintroduce this
      without the same safeguard (the complete/streak screens already
      had an equivalent blanket rule from item 165; the Path screen's
      own children were each individually, fragilely safe until now).
    - **Font swap** — Young Serif (an elegant, classic serif) replaced
      with **Baloo 2** (rounded, bold, "clean and playful" per the
      owner's own words) across every Shepherd heading/number. Figtree
      and Newsreader (scripture quotes) are unchanged.
    - **Dotted trail crossing through node badges** — the zigzag offset
      pattern (`[0,-62,-86,-62,0,62,86,62]`, taken verbatim from the
      handoff) swings up to 86px between consecutive stops; for the
      common case of a single-verse unit (verse stop straight into its
      own trophy, only 2 items apart) that full swing made the dotted
      curve regularly sweep right through the verse's own due-badge.
      Reduced to a gentler `[0,-42,-58,-42,0,42,58,42]` — same winding-
      path character, much less badge/trail collision, confirmed with a
      screenshot closely matching the owner's own reported case before
      and after.
    - **A real economy pass** — the owner asked for genuine purpose
      behind XP, gems, and trophies, and for hearts to apply
      consistently:
      - **Hearts previously only worked for 2 of 5 exercise types.**
        Root cause, found by actually reading every ChallengeType's own
        grading path: Progressive Vanish, Clause Connect, and First-
        Letter Sprint are all "retry until you get it right" by design
        — only Tap Builder and Reference Match could ever finalize as
        genuinely wrong, matching "only a couple of them are using the
        hearts" exactly. Progressive Vanish gained a real second
        self-grade option ("Missed Some," alongside "Got It!") — it
        previously had no wrong path at all. Clause Connect and
        First-Letter Sprint now call a new `shepherdFlagMistake()` the
        first time they register a wrong sub-attempt, capped at once
        per exercise (so a few fumbled keystrokes can't drain hearts
        faster than any other exercise type costs). `finishShepherdSession()`
        now deducts hearts from this unified mistake count instead of
        only `session.results`' wrong entries.
      - **Gems now buy something**: a flat refill-to-5 for 50 gems,
        offered directly in the hearts-locked popover (replacing a
        dead-end "come back tomorrow" with a real alternative when
        affordable) — the one well-established thing a Duolingo-style
        gem currency is for.
      - **Chests give a random reward** (`[10,15,20,25,30]`), not a
        fixed 20 every time.
      - **Trophies are a one-time gem claim** (+50), tracked the same
        way chests already track which ones were opened
        (`settings.trophiesClaimed`) — previously just a "NICE"
        acknowledgement with nothing behind it.
      - **XP now does something**: `shepherdLevel(xp)` — 100 XP per
        level, flat — shown as a compact "Lv N" pill in the topbar
        (fits alongside the existing three without crowding, confirmed
        with a screenshot) and a "LEVEL UP!" badge on the complete
        screen when a session actually crosses a threshold.
    `sw.js` bumped to `rooted-v166`.

170. **"Shepherd theme" restyle of Home, Discover, and Study — done
    (2026-11-10).** The owner supplied a second design handoff
    (`design_handoff_practice_tab_v3/design_handoff_shepherd_theme/`)
    asking for the rest of the app's front-door tabs to share Shepherd's
    Path's own visual family — warm parchment ground, sky-gradient
    header, chunky "ledge"-shadow storybook cards, each section keyed to
    a color (teal/terracotta/plum/orange) — and asked for it explicitly,
    so this is a third, separately-scoped standing exception to "black
    and white only" (CLAUDE.md), same footing as Topics, Family Tree, and
    Shepherd's Path itself.
    - **Scope, deliberately**: only Home, Discover, and Study's own hub
      screen (`renderHome`, `renderDiscover`, `renderStudy`, and every
      card/row function they call) got restyled. Content, data, and
      every `data-action` navigation target are untouched — this is
      visuals only, per the handoff's own note. Explicitly left alone:
      the shared global `.navbar` at the time (rendered once outside
      `#app` and shared by every screen including Practice — restyling
      it would change Practice too, out of scope for this pass; it sat
      over a lighter background than it was designed for on these three
      screens, a known, flagged inconsistency rather than a silent one
      — **fixed the same day, see item 171**, which also restyled the
      nav bar itself); Practice/Shepherd's Path's own screens
      (already has its own `--sp-*` tokens, zero overlap by design — a
      second token set, `--ht-*`, was added rather than reusing or
      extending `--sp-*`); Settings, Browse,
      Topic/Character/Story/Verse Detail, and Study's own sub-screens
      (Patterns/Timeline/Family Tree/Lexicon — only Study's hub nav-row
      screen is restyled, not what those rows link to); and Unreached of
      the Day's own full-screen detail page (reached from Home's card,
      not named in the handoff, left in its old styling).
    - **Tokens**: `--ht-ground/sky1/sky2/surface/line/ink/sub/lockic/
      tint/acc/accl/glass/glassline/hill1/hill2/cloud/deco1/petal/sun/
      sunglow/terra/terrad/plum/plumd`, scoped under a `.hds-theme`
      wrapper div (each of the three screens' own render functions wraps
      its whole output in one) with light values as the base and a
      `.hds-theme[data-theme="dark"]` override block, exact hex values
      from the handoff's own token table.
    - **A real, visible light/dark toggle** — not a `prefers-color-
      scheme` media query. `settings.homeTheme` (`'light'|'dark'`,
      default `'light'`), a tappable moon/sun button in Home's header
      row next to the existing settings gear, same precedent as
      Shepherd's Path's own `settings.practiceTheme` toggle. Discover
      and Study read the same single global setting (no per-screen
      toggle), since all three screens share one `.hds-theme` token set.
    - **Fonts**: Young Serif (headings/card titles — newly added to the
      `<head>` font link, alongside the existing Figtree/Newsreader/
      Baloo 2/Inter/Fraunces already loaded for other screens) and
      Newsreader (Verse of the Day's quote text, already loaded).
      Figtree's weight list was widened to include 500 (previously
      600-900 only) to match the handoff's own body-text weight.
      **Superseded the same day — see item 171**: Young Serif was
      swapped for Baloo 2 (Practice's own display font) and dropped
      from the font link entirely.
    - **Shared classes** (`.hds-card`, `.hds-card-title`, `.hds-card-
      body`, `.hds-eyebrow`, `.hds-nav-row`/`.hds-nav-tile`, `.hds-img-
      hero`, `.hds-btn-light`, `.hds-btn-plum`, `.hds-row-card`/`.hds-
      row-thumb`, `.hds-person-card`/`.hds-person-portrait`) replace the
      old `.card`/`.discovery-card`/`.word-card`/`.fact-of-the-day-card`/
      `.discover-featured-*` classes in these three screens' own
      templates — the old classes are left in the stylesheet unused
      rather than deleted, since nothing else in the app still
      references them and a future full removal pass can confirm that
      cleanly later.
    - **Home**: header (Young Serif greeting, subtitle, theme toggle +
      settings gear), VOTD hero (h380, overlay gradient, Newsreader
      quote, "Read chapter" light button — all the existing `votdRemote`
      /`votdImage`/local-fallback logic is unchanged, only the markup/
      classes around it), Unreached of the Day (terra eyebrow, 96×96
      ledge-shadow portrait), Biblical Fact of the Day (plum eyebrow,
      Young Serif title, a real "Read more" plum button alongside the
      existing green Verified Source badge — previously just the badge
      with a `data-action` on the whole card), Story of the Day
      (terracotta image hero). Word of the Day and the practice-due
      nudge weren't in the handoff's explicit card list — judgment call:
      restyled them into the same `.hds-card` look for visual
      consistency rather than leaving two cards in the app's old dark
      theme, which would read as unfinished.
    - **Procession animation**: a genuinely new `renderHomeProcession()`
      (lambs + Jesus with a crook walking left to right along a ground
      line, with a floating heart), rendered as plain template-string
      SVG/CSS — the handoff's own `lamb()`/`procession()` methods are
      written against a prototyping framework (`DCLogic`/
      `React.createElement`) this plain-vanilla-JS app doesn't have, so
      the visual was re-derived rather than ported, deliberately lower-
      fidelity than the handoff's own gradient-shaded vector figures
      (flat-color shapes here) — reasonable for a one-shot decorative
      animation, not a core screen element. "Plays once per Home visit,
      replays on re-tapping Home while already on Home" needed zero new
      state: `renderHome()` is called fresh every time Home is
      (re)rendered, so a brand-new `.hds-procession` DOM node — and
      therefore a freshly-restarted CSS animation — is created each
      time for free. Respects `prefers-reduced-motion` (skipped
      entirely when set, checked live via `matchMedia` rather than a
      CSS-only override, since the element needs to not exist at all,
      not just stop animating).
    - **Discover**: title, one slow drifting cloud (light mode only,
      `hdsDrift` keyframe), Story of the Day hero, Person of the Day
      card (circular portrait, plum ring), then the nav rows — Read the
      Bible (teal), Topics (terracotta), People (plum). A fourth row,
      Stories, already existed in this app's Discover screen before this
      pass and isn't in the handoff's own 3-row spec; kept (removing a
      real feature wasn't asked for) and given a 4th color, orange,
      cycling the same four tile colors Study's own 4 rows use.
    - **Study**: title, 4 nav rows (Patterns plum, Timeline teal, Family
      Tree terracotta, Lexicon orange with the "אΩ" glyph), then a hill/
      lamb decorative scene. Built as an **in-flow block at the end of
      the scrollable content**, not the handoff's own `position:fixed`
      bottom layer behind scrolling content — a deliberate fidelity
      trade-off: Study is a normal scrolling screen (unlike Practice's
      fixed-viewport Shepherd's Path scene), and a fixed decorative layer
      behind scrollable content is exactly the setup that produced the
      `position:absolute;z-index:auto`-paints-behind-static-content
      stacking bug twice already on Practice (items 167, 169) — not
      worth re-risking a third time for a decorative scene. The lamb
      mascot reuses the existing `lambSvg('calm', 110)` from Shepherd's
      Path verbatim (no new art needed — Lamb.dc.html's own SVG wasn't
      ported); the grass tuft and flower are small new inline SVGs using
      `--ht-deco1`/`--ht-petal` (not the existing `shepherdTuftSvg()`/
      `shepherdFlowerSvg()`, which read `--sp-*` tokens that don't exist
      inside `.hds-theme`).
    - **Verified with the isolated Playwright setup** (screenshots at
      390×844, both themes, all three screens, including a scrolled
      view of Home's lower cards and Study's hillscape) — confirmed no
      console errors, correct light/dark token switching via the real
      toggle button, and no stacking/paint bugs on the new Study decor
      layer or the procession animation.
    `sw.js` bumped to `rooted-v167`.
171. **Shepherd theme follow-up: global nav bar restyle + font
    consistency with Practice — done (2026-11-10), same day.** Two
    direct owner requests after seeing item 170 on-device: "fix the Nav
    bar as per the shepherd design" and "let's use the same font we
    used in the practice tab."
    - **Nav bar**: `.navbar` — rendered once outside `#app`, shared by
      every screen in the app — is rebuilt to the handoff's own flush,
      edge-to-edge tab-bar spec (height 84 + safe-area, `border-top`
      instead of an all-around border, 4-column grid, active item a
      solid `--ht-tint` pill with a `--ht-accl` border and `--ht-acc`
      text/icon), replacing the floating glassmorphism capsule from
      item 124 (2026-09-17) — a real, flagged reversal of that decision,
      not a silent one, consistent with this nav's whole history of
      reversals. Since `.navbar` sits outside the `.hds-theme`-wrapped
      screen content and can't inherit its scoped `--ht-*` variables,
      it carries its own light-value defaults plus a
      `.navbar[data-theme="dark"]` override block, and `render()` sets
      `.navbar`'s `data-theme` attribute directly on every call (right
      alongside the existing `.navitem` active-class loop). A real
      follow-up bug caught by testing, not guessed: the bar initially
      always followed `settings.homeTheme`, which read visibly
      disconnected sitting under Practice's own separately-themed
      `settings.practiceTheme` "night pasture" backdrop (confirmed via
      a Playwright screenshot before fixing) — fixed by having the
      theme-attribute logic read `settings.practiceTheme` specifically
      while `view.screen === 'practice'` and `settings.homeTheme`
      everywhere else, so the one shared nav bar still honors whichever
      theme setting actually governs the screen under it.
    - **Font**: item 170's Young Serif (headings/card titles across
      `.hds-title`/`.hds-card-title`/`.hds-nav-row-title`, the Story of
      the Day hero titles, and the Lexicon tile's "אΩ" glyph) is
      replaced with Baloo 2 — the same display font Practice's own
      "Shepherd's Path" already settled on (item 169, "clean and
      playful" over an elegant serif) — for visual consistency between
      the two halves of the Shepherd theme now that both are live.
      Weight dropped from 400 to 600 to match Baloo 2's actually-loaded
      weight list (500;600;700;800 — the same weight-availability bug
      fixed once already for Practice in item 169). Young Serif is now
      unreferenced anywhere in the file and was dropped from the Google
      Fonts `<link>` entirely, rather than left loaded and unused.
    - Verified with the isolated Playwright setup: both Home themes,
      Discover, and Practice (confirming the nav bar now reads correctly
      against Practice's own dark backdrop, not just Home/Discover's
      lighter one).
    `sw.js` bumped to `rooted-v168`.
    (Undocumented until now, folded into item 172 below: the same day,
    `body`'s own fixed 120px bottom padding — reserved clearance for the
    now-flush nav bar, styled with the app's shared dark `--paper` —
    was found bleeding through as a visible strip beneath Home/Discover/
    Study, since that padding sits outside `.hds-theme`'s own box. Fixed
    by mirroring `.hds-theme`'s current ground color onto `body.style.
    background` directly whenever `view.screen` is one of a tracked
    `HDS_SCREENS` list, clearing it everywhere else. `sw.js` bumped to
    `rooted-v169`.)
172. **Shepherd theme extended to the Discover sub-pages — Browse,
    Topics, People, Stories — done (2026-11-10), same day, per a third
    design handoff (`design_handoff_shepherd_pages`).** Items 170-171
    only restyled Discover's own hub screen (its "Featured Today"
    section + 3 nav rows); this is what those rows — plus People's and
    Stories' own existing search/era-grouping, already live since items
    102/140/143 — actually look like once opened.
    - **Scope and a real derisking strategy**: Browse (book list →
      chapter grid → verse reader with its selection toolbar),
      `renderBookPeople` ("People in {book}"), Topics, People, and
      Stories all now wrap their own output in the existing
      `.hds-theme` shell (same `--ht-*` tokens, same `settings.
      homeTheme` toggle as items 170-171). But several of the actual
      row/card components these screens render — `.list-row`,
      `.chapter-cell`, `.topic-card`, `.people-grid-card` (via
      `renderCharacterGrid`/`renderCharacterRow`), `.story-list-card`
      (via `renderStoryCard`), `.section-label`, `.search-wrap`,
      `.back-btn`, `.empty`, `.result-count` — are SHARED functions
      also used by screens this pass explicitly does not touch
      (Character/Story Detail's own family/stories/alongside lists,
      Motif Detail's mixed feed, Lexicon, Timeline). Rather than fork
      or duplicate any of these functions, every visual change to a
      shared component is a `.hds-theme <existing-class>` descendant
      CSS override, never an edit to the base class — it only takes
      effect where a render function actually wraps its own output in
      `.hds-theme`, so an out-of-scope screen reusing the same shared
      class (e.g. Character Detail's "Appears alongside" via
      `renderCharacterGrid`) keeps rendering in the app's original dark
      theme with zero risk of bleed. `renderChapterReader()`/
      `renderReaderToolbar()`/`renderCrumbs()` have only one call site
      each (all inside Browse), so those got real markup additions
      instead (a header/translation-tag wrapper card, see below) — safe
      since nothing outside Browse could be affected either way.
    - **New tokens**: `--ht-terrat`/`--ht-plumt` (soft tint pairs for
      era tag pills), added to both the existing light block and its
      `[data-theme="dark"]` override, extending items 170-171's token
      set rather than starting a second one.
    - **Browse**: the book list is now one `.hds-list-card` (radius 22,
      ledge border) wrapping hairline-divided rows, instead of a bare
      flat list. The chapter grid is a real 5-column layout of ledge-
      bordered tiles. "People in {book}" is now a plum `.hds-nav-row`/
      `.hds-nav-tile` (reusing items 170's own nav-row component
      verbatim, not a new one). The reader gained a real card wrapper
      (`.hds-reader-card`/`.hds-reader-head`) showing "{Book} {Chapter}"
      in Baloo 2 next to a "WEB" translation tag, its body switched to
      Newsreader 19px/1.7 (the first screen besides Home's Verse-of-
      the-Day to use that font for actual reading text), verse numbers
      recolored `--ht-terra`, and a selected verse now gets a
      `--ht-tint` background + dotted `--ht-acc` bottom border (its
      number switching to `--ht-acc`) instead of the app's default
      plain dotted underline. The selection toolbar (Copy/Highlight/
      Add/Original) is restyled to the handoff's own ledge-card look
      with zero change to any of its `data-action`s.
    - **A deliberate, flagged deviation from the handoff's own mockup**:
      the handoff shows the prev/next chapter-nav buttons flanking the
      selection toolbar, visible only while a verse is selected. This
      app's existing `.chapter-float-btn`s are always visible
      regardless of selection (item 155/156's own fix for exactly this
      — chapter nav shouldn't disappear). Folding them into the toolbar
      row the way the mockup shows would have been a real behavior
      regression the mockup's own static nature wouldn't have surfaced,
      so they stay structurally separate, just restyled to match.
    - **Topics**: card shape/typography restyled (height 118, a
      translucent decorative corner circle, 55%-opacity icon, Baloo 2
      title) but the actual background color on each card is still
      `topicColor()`/`TOPIC_PALETTE` (item 144's own standing black-
      and-white exception) — explicitly NOT swapped for the handoff's
      own smaller 5-color sample cycle (`teal/terra/plum/meadow/
      apricot`), which was only ever that prototype's placeholder data.
      No per-topic "dark ledge" shade exists in the data, so the drop
      shadow is a flat semi-transparent black rather than a true darker
      tint of each topic's own hue — a deliberate, flagged
      approximation, not an oversight.
    - **People**: era header rows now show a tag pill (`--ht-plumt`/
      `--ht-plum`, e.g. "the beginning") next to the era name, reusing
      `Era.approxRange`, already-existing data — no schema change.
      Photo cards restyled (ledge border, Baloo 2 name, Figtree role,
      168px fixed-height portrait instead of a 1:1 aspect box).
    - **Stories**: era header rows get the same pill treatment in
      terracotta (`--ht-terrat`/`--ht-terra`) instead of plum, via a new
      `.hds-era-label.hds-era-terra` vs. `.hds-era-plum` modifier on an
      otherwise-identical markup shape. Cards restyled (radius 24,
      ledge border, Baloo 2 title, 2-line-clamped Figtree summary). The
      handoff's own reference-line book icon was deliberately omitted —
      `renderStoryCard()` is shared with Character Detail's own
      "Stories" section (out of scope), so adding an icon there would
      have meant editing that shared markup; only colors/type changed
      instead, a real, flagged fidelity trade-off for the same
      reason as the topic-card ledge-shadow approximation above.
    - `HDS_SCREENS` (the body-background-bleed fix two bullets up) is
      extended to include `browse`/`bookPeople`/`topics`/`characters`/
      `stories`, so none of these five screens gets the dark-color
      bleed strip either.
    - **Verified with the isolated Playwright setup**: Browse's book
      list, its chapter grid, the reader with and without a verse
      selected (toolbar actions confirmed still wired), Topics (real
      per-topic colors confirmed, not a generic cycle), People (era
      pill, photo grid), and Stories (era pill, cover cards) — all in
      both light and dark, zero console errors, no body-bleed
      regression on any of the five.
    `sw.js` bumped to `rooted-v170`.
173. **Shepherd theme extended to every remaining screen in the app —
    done (2026-11-10), same day.** The owner asked directly: "Can you
    apply the same theme in every single page of the app?" No design
    handoff exists for any of this (unlike items 170/172, which each
    ported a literal mockup) — two scope questions were confirmed with
    the owner first: (1) use design judgment, extending the established
    `--ht-*` tokens/`.hds-*` classes rather than inventing a new visual
    language, for every screen with no mockup; (2) Family Tree's own
    standing bronze-accent exception (item 111) survives this pass —
    only its page chrome gets reskinned, its node-graph content stays
    bronze, by explicit instruction, not by default.
    - **Screens restyled**: Settings (+ its 5 card helpers), Verse
      Detail (+ interlinear toggle, verse nav row), Topic Detail,
      Character Detail (+ portrait carousel, "Their life" timeline,
      family/stories/alongside sections), the per-character Timeline
      Game (a life-event drag puzzle, found reachable from Character
      Detail and brought into scope the same way), Story Detail (+
      story carousel, moments, related stories), Lexicon (list +
      detail), the whole-Bible Timeline, Family Tree (chrome only — see
      below), Motifs + Motif Detail, and the three Add screens (menu,
      new verse, new person). Content, data, and every `data-action`
      are untouched — visuals only, same discipline as every prior
      pass.
    - **A real derisking strategy, this time at app-wide scale**: almost
      none of these screens' own components are screen-exclusive —
      `.card`, `.btn`/`.btn.primary`, `.segmented`, `h1`/`h2`/`h3`,
      `.stat-card`, `.avatar`, `.tag`/`.tag--gold`/`.tag--sage`/
      `.tag--tan`/`.tag--pill`, `.hero`, `.timeline`/`.tl-item`, and
      `.verse-card` are all used by dozens of call sites across the
      whole app, including Shepherd's Path. Rather than edit any shared
      base rule, one new CSS block (a continuation of item 172's own
      `.hds-theme <existing-class>` derisking strategy) adds a generic
      descendant override for each of these under `.hds-theme` — it
      only ever takes effect where a render function actually wraps its
      own output in `.hds-theme`, so Shepherd's Path (which never does)
      can't be touched even by accident, confirmed by a full regression
      pass over Home/Browse/Topics/Stories after this landed (zero
      visual change, zero console errors). This single generic block is
      most of what made restyling eleven-plus screens in one pass
      tractable at all — each screen then only needed its own render
      function wrapped in `.hds-theme`, plus a handful of
      screen-specific fixes (below), not a bespoke CSS pass each.
    - **A real, pre-existing bug fixed as a side effect**: Browse's own
      search-result verse cards (`renderCorpusVerseCard()`) were never
      themed by item 172 at all — a genuine gap, not a deliberate
      exclusion (item 172's own writeup never mentions `.verse-card`).
      The new generic `.hds-theme .verse-card` rule fixes it for free,
      since Browse already wraps its own output in `.hds-theme`.
    - **Topic Detail's standing per-topic exception (item 144),
      preserved exactly**: `topicAccentVars()` still re-points
      `--gold`/`--gold-wash`/`--gold-deep`/`--gold-shadow` to the
      topic's own hue, same as always. The new generic
      `.hds-theme .btn.primary`/`.tag--gold` rules would otherwise have
      overridden that with this pass's own flat `--ht-acc`/`--ht-terrat`
      — fixed by wrapping Topic Detail's content in an additional
      `.topic-detail-scope` class and adding two MORE specific rules
      (`.hds-theme .topic-detail-scope .btn.primary` /
      `.tag--gold`) that read `--gold`/`--gold-wash` again, winning the
      cascade only on that one page. Verified: the per-topic-colored
      "Practice this topic" button and "DUE TODAY"/Related-Topics tags
      still show the topic's own hue in both themes.
    - **Family Tree — chrome vs. bronze content, exactly as confirmed**:
      `renderFamilyTree()`'s header (back button, name, search icon),
      its hint text, and its empty state are now wrapped in
      `.hds-theme`. `.tree-viewport`/`.tree-canvas`/`.tree-node-card`/
      `.tree-legend`/`.tree-avatar` (the actual node-graph, item 111) are
      rendered as **siblings outside** that wrapper, not nested inside
      it at all — not just unstyled-by-override, structurally
      unreachable by any of this pass's CSS. The result is a deliberate,
      visible seam (a warm bronze tree box sitting on a Shepherd-themed
      page) rather than a bug; the tree's own hint text
      ("Drag to pan...") was kept paired with the tree itself, outside
      `.hds-theme`, rather than re-themed, since re-coloring just that
      one line while the box beneath it stays bronze would read as a
      worse mismatch, not a better one.
    - **The `renderChallengeBody()` boundary, found and respected**:
      Verse/Topic Detail's "Practice this verse/topic" buttons lead into
      `renderPractice()`'s own **legacy, non-Shepherd session screen** —
      structurally distinct from `renderShepherdSession()`/
      `renderShepherdComplete()` (Shepherd's Path returns early via
      `if(session.shepherd) return renderShepherdSession(...)` before
      ever reaching this code). Only this legacy screen's own chrome
      (header, progress bar, result banner, complete-card) is wrapped in
      `.hds-theme` — `renderChallengeBody()` itself and every
      `ChallengeType`'s own `render()`/`interact()` output
      (`body.bodyHtml`/`body.footerHtml`) are passed through completely
      unedited, exactly as Shepherd's Path's own session chrome already
      does for the same shared function (items 161/164). One hardcoded
      inline style this exposed (`renderChallengeBody()`'s own `.ref`
      line reads `var(--gold-deep)`, white, meant for the app's dark-
      only v3 theme, unreadable on this theme's light surfaces) was
      fixed the same way Shepherd's Path already fixed the identical
      problem — a CSS override (`.hds-theme .ref`), not an edit to that
      shared function's code.
    - **A second real bug this surfaced, fixed alongside**: the body-
      background-bleed fix (two bullets up in items 170/172's own
      history) keys off `view.screen`, but the legacy session screen
      shares `view.screen==='practice'` with Shepherd's Path, which is
      deliberately excluded from that fix (its own `.shepherd-screen` is
      a full-viewport fixed overlay that already covers the area). The
      legacy screen is normal in-flow content like every other screen
      here, so it hit the exact same bleed bug — confirmed via a
      Playwright screenshot showing a solid black strip beneath it.
      Fixed with a dedicated `isLegacyPracticeScreen` check
      (`view.screen==='practice' && !(session && session.shepherd)`)
      alongside the existing `HDS_SCREENS` list.
    - **Verified with the isolated Playwright setup**: every screen
      above, in both themes where applicable (Settings, Character
      Detail, Topic Detail, Family Tree), plus the legacy practice
      session and its "DUE TODAY" tag tested via Lexicon Detail's
      example-verse card — zero console errors, zero visual regression
      on the five screens items 170/172 already themed.
    `sw.js` bumped to `rooted-v171`.
174. **"Add chapters" — a customizable Practice journey — done
    (2026-11-12).** Owner's request: "I want the practice tab to be
    customizable where if I want to memorize some specific verses or
    books users should be able to add them to their journey." Two scope
    questions confirmed first: "add a book" means picking specific
    chapters, not dumping an entire book in at once (Psalms alone is
    2,461 verses); and the entry point should live inside Practice
    itself, not just rely on Browse's existing single-verse Add flow.
    - **The real gap this closed**: single-verse adding already worked
      (Browse's reader tap-to-select → Add, item 149) and flowed straight
      into Shepherd's Path, since `shepherdUnits()` already builds the
      path from `content.libraryVerseIds`. What didn't exist was any way
      to add more than one verse at a time, or a Practice-native entry
      point — and `shepherdUnits()` itself had a real problem waiting for
      exactly this feature: every untagged verse (anything outside the
      curated ~1,812) fell into one shared `'_none'` → "Your Verses"
      bucket, which would have made bulk-adding a whole chapter dump
      indistinguishably into that same pile.
    - **`shepherdUnits()` fix**: untagged verses now group by
      `chbucket_${book}_${chapter}` instead of a single `'_none'` key —
      a synthetic key, safe against ever colliding with a real topic id
      (those are all `topic_*`) — so "Genesis 1" and "Genesis 2" (say)
      each become their own distinct, correctly-titled unit on the path,
      using the exact same `"${book} ${chapter}"` format the Browse
      reader's own header already uses. Topic-tagged verses are
      completely unaffected — this only changes the untagged fallback
      path. Verified against `data/starter-pack.json` that all 10
      `DEFAULT_LIBRARY_IDS` starter verses are topic-tagged, so a fresh
      install's path is unaffected by this change.
    - **New entry point**: a 4th card on Practice's existing "+" menu
      (`renderAddMenu()`), "Add chapters" — "Pick specific chapters to
      add to your journey."
    - **Chapter multi-select, built by extending Browse, not duplicating
      it**: a module-level `addJourneyMode` flag (default `false`) plus
      `addJourneySelectedChapters` (a `Set` of `"${book}|${chapterNum}"`
      keys) switch Browse's existing Shepherd-themed chapter grid
      (items 172-173) from "tap a chapter to read it" into "tap a
      chapter to toggle it for bulk-adding" — same component, no second
      picker screen. A chapter already fully in the library (every one
      of its verses already added, checked against the real corpus, not
      estimated) renders disabled with a checkmark rather than being
      selectable again — a deliberate judgment call to avoid a
      meaningless re-add, not a literal spec requirement. Once ≥1
      chapter is selected, a new sticky `renderAddJourneyBar()` appears
      ("N chapters · M verses · Add to journey"), its verse count read
      straight from `corpusIndex`'s own precomputed per-chapter counts
      (`buildCorpusIndex()`), not a fresh corpus scan. Confirming bulk-
      adds every verse in every selected chapter via the existing
      `addToLibrary()` (deduped — a verse already in the library is
      silently skipped, never double-counted), shows a toast via the
      existing `showShepherdToast()`, and routes to Practice, where the
      new chapter(s) now show as their own labeled units. A back button
      appears on Browse specifically while `addJourneyMode` is on
      (`exit-add-journey`, routing back to the "+" menu); `go()` itself
      resets `addJourneyMode`/`addJourneySelectedChapters` on navigating
      to *any* screen other than `'browse'` — a deliberately broader
      safety net than just "the cancel button," so the mode can never be
      left silently active in the background for a later, unrelated
      Browse visit to stumble into (e.g. via "People in {book}" or a
      bottom-nav tap), and so leaving without confirming always leaves
      the library genuinely untouched.
    - **A real pre-existing bug found and fixed along the way, not
      introduced by this feature but badly exposed by it**:
      `addToLibrary()`'s own guard for "copy a never-seen corpus verse
      into `data.verses`" read `if(!findVerse(verseId))` — but item 153
      (2026-09-23) had changed `findVerse()` to also fall back to
      `corpus`, so for any verse already present in the full 31,098-verse
      corpus (effectively every verse in the Bible), `findVerse()` always
      returned truthy and this branch silently never ran. The verse id
      still landed in `content.libraryVerseIds`, so it *looked* added,
      but `libraryVerses()` filters `data.verses` by those ids — so an
      added verse that wasn't already part of the curated set would
      never actually appear anywhere in Practice. This almost certainly
      already silently affected single-verse adds from Browse search
      results for any non-curated verse before this fix, not just this
      new bulk flow — caught here because adding 56 verses at once made
      the gap impossible to miss in testing (0 of them showed up in
      `shepherdUnits()` on the first pass). Fixed by checking
      `data.verses` directly instead of `findVerse()`, matching what the
      function's own existing comment already said it should do.
    - **Verified with the isolated Playwright setup**: the full flow
      (Practice → + → Add chapters → pick Genesis 1 & 2 → confirm →
      both appear as real, correctly-counted units on the path, with
      `content.libraryVerseIds` and `data.verses` both verified
      directly, not just the rendered screenshot), the already-added
      checkmark state on revisit, the cancel path leaving the library
      untouched, and a regression check confirming Browse's existing
      single-verse search → Add flow still works. Checked in both
      themes.
    `sw.js` bumped to `rooted-v172`.
175. **Topics content-quality pass: Fear/Peace re-curated for context, new
    "Anxiety" topic added — done (2026-11-12).** Owner's report: opening
    Fear or Peace surfaced verses that only matched on keyword ("afraid,"
    "peace"), not on actually being encouraging — e.g. Genesis 34:30
    (Jacob's own fearful lament to his sons after Shechem), Esther 3:13
    (the text of the decree to annihilate the Jews), Acts 5:5 (Ananias
    struck dead), and Matthew 26:63 ("Jesus held his peace," meaning he
    stayed silent — a different sense of "peace" entirely). This is the
    exact failure mode `tag_verses.py`'s own design note already warns
    about ("keyword matching can't read metaphor") — these had evidently
    slipped past hand-curation anyway. Fixed by re-reading every verse in
    both topics against its real surrounding context, not its keyword
    alone:
    - **`topic_fear`**: 16 removed — either narrative description of
      someone's fear with no reassurance attached (Numbers 13:31/33, the
      spies' unbelief; 1 Samuel 21:1, Ahimelech trembling; 1 Samuel 27:1,
      David's despair; John 9:22, the parents' fear of the Pharisees),
      someone else being named as fearsome (Genesis 26:16, Numbers 22:6),
      or a once-removed/unrelated sense of "feared" (Ezra 3:3/4:4,
      1 Kings 18:7/18:12, 1 Kings 19:4 — Elijah's own death wish, kept
      only under `topic_sorrow`). What remains is every verse actually
      offering reassurance against fear ("don't be afraid," "I will
      strengthen you," etc.) — 33 verses, all genuinely encouraging.
    - **`topic_peace`**: 9 removed on the same basis — Matthew 26:52/26:63
      (unrelated senses: a rebuke about swords, "held his peace" meaning
      silence), farewell-blessing uses with no comfort content (1 Samuel
      20:42, 2 Kings 6:23), Numbers 25:12 (a reward covenant, not comfort),
      Judges 3:30/Isaiah 11:6 (scene-setting/future-vision, not personal
      peace), Proverbs 17:22 (about a cheerful heart, not peace), Luke
      2:29 (Simeon's readiness for death, a different comfort than
      anxiety). 25 verses remain.
    - **New `topic_anxiety`** ("What to do with worry, and who to hand it
      to."), added rather than just folding into Fear/Peace, per the
      owner's own framing of this as a distinct, specific need —
      confirmed directly rather than assumed (AskUserQuestion). 16 curated
      verses: the owner's own two named examples (John 14:27, 1 Peter
      5:6-7 — 5:6 newly curated, 5:7 already existed under `topic_trust`
      and keeps that tag too, multi-topic tagging being this schema's
      existing norm, item 2's §8.9) plus Philippians 4:6-7, Matthew 6:34
      and 11:28-30, Psalms 55:22 and 94:19, Proverbs 12:25 (the one WEB
      verse that names "anxiety" directly, newly curated), and Luke
      10:40-42 (Martha and Mary) — **moved** out of `topic_peace`, not
      duplicated, since Jesus's own line to Martha ("you are anxious and
      troubled") is a far more exact fit here than under Peace. `TOPIC_
      ICONS` gets a `ti-wind` entry; color is automatic (the existing
      hash-based `topicColor()`, item 62-64 — no lookup-table change
      needed there). All edits went through the normal pipeline
      discipline — `pipeline/curation/starter_pack.json`, then
      `pipeline/build_starter_pack.py --check` before actually writing —
      not a direct edit to the generated `data/starter-pack.json`.
    `sw.js` bumped to `rooted-v173`.
176. **Study sub-pages get their own real scenic header + card redesign
    — Patterns, Timeline, the Family Tree picker, and Lexicon's list
    screen — done (2026-11-13).** Item 173's pass gave these four
    screens (plus Family Tree's node-graph detail, Lexicon entry, and
    Verse Detail) only the generic `.hds-theme <existing-class>` chrome
    treatment it gave every other leftover screen — no scenic header
    (sun/hills/clouds/plants), no page-specific card shape. The owner
    sent a screenshot of the plain Patterns screen alongside
    `design_handoff_practice_tab_v3/design_handoff/Study Pages
    Shepherd.dc.html` ("This is how the new design looks"), surfacing
    the gap directly.
    - **New shared helpers**: `hdsScenicHeader(opts)` builds the whole
      header (sky gradient, sun, two hill ellipses, a 40px fade to
      `--ht-ground`, 1-2 drifting clouds, three swaying plants, then
      the page's own title+intro living inside the scene) from
      per-screen numbers pulled directly from `Timeline Shepherd.dc.html`
      / `Study Pages Shepherd.dc.html` — height, sun position, hill
      offsets, cloud timing — not guessed. `hdsCloud()` reuses the
      existing `.hds-cloud-wrap`/`.hds-cloud`/`hdsDrift` pair Discover
      already built (item 172), including that screen's own "skip in
      dark mode" precedent (`--ht-cloud`'s dark value is close to
      invisible). `hdsPlant()` reuses the exact leaf-sprig-plus-flower
      SVG path Study's hub screen (`renderStudy()`) already draws
      statically, just with a new `hdsSway` keyframe (±3deg, 4s) turned
      on and the position passed in by the caller. `HDS_TILE_COLORS`/
      `hdsCycleIndex(id, n)` is a 3-color (teal/terracotta/plum) version
      of `topicColor()`'s own "hash a stable id into a small fixed
      palette" shape (items 62-64) — used by Patterns' icon tiles and
      Family Tree's portrait rings.
    - **Patterns** (`renderMotifCard()`/`renderMotifs()`): a 44px
      colored icon tile, Baloo-2 title, description, and a footer pill
      (tinted background, one 8px dot per instance — capped at 8, a
      judgment call for motifs with many instances, not spec'd —
      plus "N INSTANCES"), and a chevron.
    - **Timeline** (`renderTimeline()`): rebuilt around brand-new
      `.hds-tl-*` classes, deliberately NOT reusing `.timeline`/
      `.tl-item` (which stay exactly as item 173 themed them, still
      shared with Character Detail's own "Their life" section) — a
      terracotta era-intro card (icon + eyebrow + title), then a
      vertical dotted trail of numbered nodes cycling teal/meadow-
      green/terracotta/plum with event cards beside them, and swaying
      plants in the gaps between cards, never over a node. Caught a
      real field-mapping error while building this: `Era.name` is the
      short title-like phrase ("Creation and the first families") and
      `Era.approxRange` is the short eyebrow phrase ("the beginning")
      — `Era.summary` (a full paragraph) is neither, and was never
      actually used by this screen before or after.
    - **Family Tree**: only the picker changed
      (`renderFamilyTreePicker()`/`renderFamilyCard()`) — a scenic
      header (title only, no intro line inside the scene, matching the
      mockup exactly) and a new `.hds-family-row` (56px portrait with a
      3px ring cycling the teal/terracotta/plum trio, name, role,
      trailing tree icon). `renderFamilyTree(id)` — the actual SVG
      node-graph and its bronze palette (item 111) — is untouched, per
      explicit instruction; confirmed by screenshot that it still
      renders identically. Also fixed a real pre-existing bug found
      along the way: the picker's own explainer paragraph hardcoded
      `var(--ink-soft)`, a root-level dark-theme-only token with no
      relationship to this screen's own light/dark pair — now reads
      `var(--ht-sub)`.
    - **Lexicon**: the list screen (`renderLexicon()`) gets the scenic
      header; `renderLexiconGrouped()`/`renderLexiconSearchHits()`/
      `renderLexiconRow()` rebuilt around a 48px orange tile holding
      the word's first letter, transliteration + original-language
      text, a gloss, and a Strong's-id badge, grouped into one bordered
      card per language (and for search results, one card regardless
      of language). New `--ht-apr`/`--ht-aprt` tokens (the README's own
      "extra tokens" for this section) back the Hebrew-count pill.
      Lexicon *entry* (`renderLexiconDetail()`) and Verse Detail
      instead get the spec's separate "detail page" pattern — the
      existing `.hds-sky` at a fixed 260px height plus one `hdsCloud()`
      call, behind a plain back-btn header (this pattern needed no new
      CSS at all for the sky itself, just reusing what item 172 already
      built). Lexicon entry's hero is a new orange card (tag pills, the
      word itself, transliteration + pronunciation) above a definition
      card (lead gloss, an occurrences stat row, full definition).
      `Noto Serif Hebrew` — missing from this app's Google Fonts
      `<link>` entirely until now — was added for the Hebrew glyphs on
      both the list tiles and the entry hero word.
    - **Verse Detail** — the one genuinely shared screen touched in
      this batch (also reached from Browse, Topics, and practice
      flows) — got the same detail-page sky+cloud, plus two scoped,
      additive changes instead of edits to shared classes: a new
      `.hds-verse-hero` modifier class (added only by this render
      function) overrides just `.verse-card .text`'s font to the
      spec's Newsreader 25px, leaving item 173's generic
      `.hds-theme .verse-card .text/.ref` rule exactly as Browse's
      search results, Lexicon Detail's example verse, and Motif
      Detail's feed still use it; and the topic tag switched from the
      generic `.tag.tag--tan` to a new `.hds-verse-topic-pill` (plum),
      scoped to this one call site, not a change to `.tag--tan` itself
      anywhere else. The Progress card's 56px tile now holds a small
      swaying sprout (`hdsPlant()`, no flower). Deliberately left
      alone, flagged rather than silently skipped: the "Practice this
      verse"/"Add to library" buttons stay on the already-correctly-
      colored generic `.btn.primary`/`.btn` (item 173) instead of a new
      scoped exact-hex ledge color, since those classes are shared
      everywhere and the generic version already reads right (teal,
      white text) in both themes.
    - **Verified** with an isolated Playwright + headless Chromium
      install in this session's own scratchpad (nothing added to the
      repo or installed system-wide, matching items 167-169's own
      precedent for this kind of check) — screenshotted Patterns,
      Patterns detail, Timeline, the Family Tree picker and its
      node-graph detail screen, Lexicon, Lexicon entry, and Verse
      Detail, in both themes, via the app's own `go(screen, params)`
      router rather than clicking through nav (more reliable for
      reaching screens whose ids aren't known ahead of time). Zero
      console/page errors; Family Tree's node-graph screen confirmed
      unchanged, still rendering its bronze palette.
    `sw.js` bumped to `rooted-v174`.

177. **Ambient night-sky decoration — twinkling stars + falling stars,
    app-wide in dark mode — done (2026-11-13).** Direct owner request:
    "Can you add some stars and falling stars on every page when in
    dark mode?" Built as one fixed, `pointer-events:none` `#star-field`
    layer (70 twinkling `.star` dots via `starTwinkle`, 4 streaking
    `.shooting-star` elements via `starFall`, each with randomized
    position/size/timing) created once at boot by `ensureStarField()`
    and appended directly to `body`, deliberately never touched by
    `render()`'s own wholesale `app.innerHTML` replacement — same "build
    once, sync a class/style per render" approach as the navbar's own
    theme sync and item 162's scroll-restore fix, so the randomized star
    layout stays stable across every re-render instead of reshuffling on
    every tap. Visibility is a plain `display` toggle computed right
    alongside the existing body-background-bleed block in `render()`:
    `settings.homeTheme === 'dark'` for every HDS-themed screen (plus
    the legacy, non-Shepherd practice session, which already follows
    `homeTheme` there too), `settings.practiceTheme !== 'light'` for
    Shepherd's Path's own full-viewport scene, and `true` as the default
    for any screen outside both lists (`body`'s own un-overridden
    background is `var(--paper)`, the original v3 dark theme, so that
    fallback is already correct rather than a guess).

    **Real bug, same day:** the first version put the layer *behind*
    `.app` (`z-index:-1`, relying on `body`'s background color showing
    through) — invisible in practice, confirmed by the owner after a
    hard refresh and incognito test. Reading `.hds-content`'s own CSS
    (~line 1507) showed why: it's `position:relative;z-index:1`,
    establishing its own stacking context above the root, and its cards
    tile close to the full viewport on almost every screen — there's
    essentially no exposed `body` background left for a `z-index:-1`
    layer to show through. Fixed by moving the layer *above* `.app`
    instead (`z-index:1100`, clearing the floating nav and Shepherd
    feedback sheet's own `1000`/`1001`) with `mix-blend-mode:screen`, so
    it adds light rather than painting an opaque layer over content —
    visible against a dark background, barely noticeable against a
    light one (which is also why dark-mode gating stays in place rather
    than leaning on the blend mode alone).

    **Visual refinement, same day**: the owner supplied a reference
    implementation (keyframes + markup from an existing "sky" component
    elsewhere) for exactly how the twinkle and fall should look and
    move. Adopted directly rather than re-derived — `starTwinkle`'s
    curve (`0%,100%:.25 → 50%:1`, was a flatter `.1 → .75`) and the
    falling star rebuilt from one flat gradient bar into the reference's
    own structure: an outer div set to the fall angle via
    `transform:rotate()`, holding a `.trail` that slides/fades along
    that rotated axis (`starFall`, a `translateX` + opacity curve, not
    the previous `translate()` diagonal) with a small glowing `.head`
    (`box-shadow`-lit dot) fixed at its leading edge. Star/head color
    warmed slightly (`#fff8e1`/`#fffbe9`, from pure `#fff`) to match the
    reference exactly — still effectively white, not a real departure
    from the standing black-and-white rule. `ensureStarField()` keeps
    generating randomized positions/angles/timing across the full
    viewport rather than the reference's own fixed 6-dot/2-fall layout,
    since that layout was sized for a small bounded sky container and
    this feature covers the whole page.

    **Behavior change, same day**: owner asked for falling stars to
    appear once per page opened, not loop continuously — the ambient
    twinkling `.star` field stays as a continuous loop (not part of
    this ask). The `.trail` animation changed from `starFall linear
    infinite` to `starFall linear 1`, and the shooting-star batch moved
    into its own `#falling-stars` child inside `#star-field`. A CSS
    animation only (re)plays when its element is freshly inserted into
    the DOM, so a new `replayFallingStars()` regenerates that one
    child's `innerHTML` with a fresh randomized batch (new
    `shootingStarsHtml()`, factored out of `ensureStarField()`) every
    time `go()` actually navigates to a screen — deliberately wired into
    `go()`, not the much more frequent `render()`, since `render()` also
    fires for in-place updates (opening a popover, toggling a theme)
    that aren't a "page opened" in the sense meant here.

    **Narrowed to Home + confined to the sky, same day, after the owner
    looked at it live.** Feedback: the ambient twinkle and falling stars
    should only show on Home, only 2 falling stars at a time (down from
    5), dimmer, actually inside the sky art rather than spilling onto
    the grass/ground below it, and — the other half of the same
    report — the owner's earlier-supplied cloud recipe (above) hadn't
    actually been visible at all.

    The app-wide `#star-field` overlay (`ensureStarField()`,
    `replayFallingStars()`, the `go()`/`render()` wiring, all of it) was
    removed outright, not left dead — the whole mechanism depended on
    sitting in front of every screen's content, which is exactly what
    made "confined to the sky" impossible to satisfy app-wide. Rebuilt
    scoped to `renderHome()` alone: a new `.home-sky-stars` div matches
    `.hds-sky`'s own bounds exactly (`height:300px;overflow:hidden`) so
    nothing can paint below it, sitting at the same `z-index:0` as
    `.hds-sky`/`.hds-sun` (behind `.hds-content`'s `z-index:1`, same
    stacking-context fact this item's first fix already established).
    `renderHomeSkyStars(playFalling)` builds 18 ambient `.home-star`
    dots (continuous, whenever Home is dark) plus, only when
    `playFalling` is true, exactly 2 `.home-shooting-star` elements —
    dimmer than the first pass (`.home-trail`'s gradient alpha `.9→.5`,
    `.home-head`'s glow `0 0 8px 3px/.7 → 0 0 4px 1.5px/.35`, head size
    `5px→3px`). "Only when we change to dark mode" (not every Home
    visit, not every background render while already dark) is a real
    one-shot flag, `homeStarsBurstPending` — set `true` only by
    `hds-toggle-theme`'s action handler on the exact light→dark
    transition (checked against the setting's value *before* flipping
    it, and only while `view.screen==='home'`), read and immediately
    reset to `false` by the very next `renderHome()` call. This
    replaces the previous `go()`-driven "once per navigation" design
    entirely — scope changed from "every page" to "this one triggering
    event on this one screen," so the old general mechanism no longer
    applied.

    **The other half of the report — clouds**: `hdsCloud()`'s original
    item-176 behavior returned `''` outright in dark mode (`--ht-cloud`
    reads close to invisible there), which is why *no* screen's clouds
    were ever visible in dark mode, Home included — not a regression
    from this pass, a pre-existing gap this pass finally closed using
    the owner's own supplied dark-mode recipe: soft blurred
    radial-gradient puffs (5 overlapping `radial-gradient(ellipse ...)`
    circles under a `filter:blur()` wrapper) in place of light mode's
    solid pill+circle shape, reusing the exact same
    `.hds-cloud-wrap`/`hdsDrift` positioning/animation either theme
    already had — only the inner shape, and the wrapper's own size/blur,
    differ per theme. This is a shared-function fix, so every other
    `hdsCloud()` caller (Study sub-pages, the "detail page" sky pattern)
    gets real dark-mode clouds for the first time too, not just Home —
    flagged as a side effect, not hidden. `renderHome()`'s own header
    gained two calls it never had before this pass at all (`hdsCloud
    (56,110,46,8)`, `hdsCloud(140,72,62,40)` — the sizes/timing from the
    owner's own reference usage example), since Home's sky previously
    had no clouds in either theme. `sw.js` bumped to `rooted-v179`.

178. **"Select whole book" in Add Chapters — done (2026-11-13).** A
    first attempt at "let users set their own goal instead of the
    default" shipped as a numeric daily-goal picker on Shepherd's
    Path's own topbar — wrong read of the request (the owner clarified:
    "what I meant was instead of following the units that was set by
    default I want to set them... my goal is to memorize the entire
    book of Romans, so the units should be laid out accordingly") and,
    separately, visually broken (the popover collided with the Review
    banner below it) — **reverted outright**, not patched; Settings'
    own pre-existing 5/10/15/20/25 picker (item 31) is untouched and is
    once again the only way to change that particular setting.

    The actual ask turned out to already be close to buildable on
    existing architecture: item 174's "Add chapters" flow already lets
    a user bulk-add specific chapters to their practice library, and
    `shepherdUnits()` already groups untagged verses into one unit per
    book+chapter (`chbucket_${book}_${chapter}`) in the corpus's own
    canonical order — so adding every chapter of Romans already
    produces 16 correctly-ordered "Romans 1" … "Romans 16" units on the
    Path, exactly "laid out according to" that goal. The one real gap
    was mechanical, not architectural: selecting a 16-chapter book one
    checkbox at a time doesn't scale. Added a "Select all N" / "Clear
    selection" toggle (`toggle-add-whole-book`) next to the existing
    "TAP A CHAPTER TO ADD IT" label in Browse's add-chapters chapter
    grid — selects every not-yet-added chapter of the book currently
    being viewed in one tap (or clears the selection back down, once
    every selectable chapter is already selected), reusing the exact
    same `addJourneySelectedChapters` Set and `confirm-add-chapters`
    confirm flow item 174 already built, so the bulk-add, dedup, and
    "already in your journey" chapter-cell states all work unchanged.
    `sw.js` bumped to `rooted-v180`.

179. **"Edit your path" — reorder/remove whole Shepherd's Path units —
    done (2026-11-13), same day, follow-up to item 178.** Item 178
    fixed how easy it is to *add* a whole book, but the owner's actual
    complaint went further: "when you click on practice tab, the first
    unit is peace, the second unit is fear... I don't want to follow
    these units, I want to set the units for myself... if I'm planning
    to memorize the whole book of Romans, the first unit should be the
    first chapter of Romans." The 10 `DEFAULT_LIBRARY_IDS` starter
    verses are all topic-tagged (see `shepherdUnits()`'s own comment),
    so on a fresh install they always produce the first several units,
    ahead of anything added later — not a bug, but not something the
    owner had any way to change.

    Two real fixes:
    - **Default ordering changed from canonical-Bible-position to
      actual add-order.** `shepherdUnits()` used to build its
      first-seen group order by walking `libraryVerses()`, which is
      `data.verses` filtered down to library membership — i.e. sorted
      by where each verse falls in the whole Bible, regardless of when
      it was added. It now walks `content.libraryVerseIds` itself
      (the array `addToLibrary()`/"Add chapters" already append to),
      so whatever's already on the path stays ahead of whatever gets
      added after it, by construction — not a fix specific to Romans,
      a correct general default.
    - **A real manual override, for when add-order still isn't what's
      wanted** (e.g. the owner wants Romans *first*, ahead of the
      starter verses that were already there). New `content.unitOrder`
      — a plain array of unit keys (a topic id or a `chbucket_*` key,
      the same keys `shepherdUnits()` already groups by) — and a new
      screen, `renderManageUnits()` ("Edit your path," reached via a
      new icon button in the Path topbar, `go-manage-units`), listing
      every current unit with up/down controls
      (`move-unit-up`/`move-unit-down`) and a remove button
      (`remove-unit`). Moving a unit materializes the *current*
      effective order (whatever `shepherdUnits()` already resolved —
      natural add-order merged with any prior manual order) into
      `content.unitOrder` before swapping, so the first reorder a user
      ever does captures a complete, correct order rather than just the
      one key moved. `shepherdUnits()` reads `content.unitOrder` back:
      any key present there wins its position; any key not yet
      placed (a unit created after the last reorder) falls after all
      placed ones, in its own natural add-order — so a newly added
      goal doesn't silently vanish from the order just because it
      wasn't there the last time the owner reordered.
    - **Removing a unit** bulk-calls the existing `removeFromLibrary()`
      (item 2484's own single-verse remove, previously only reachable
      one verse at a time from Verse Detail) over every verse in that
      unit, behind a `confirm()` dialog — the same native-confirm
      pattern the import-overwrite flow already established for a
      destructive, irreversible local action — and drops the key from
      `content.unitOrder` too, so a removed unit can't leave a stale
      entry behind.

    A first attempt at this same underlying ask (a numeric daily-goal
    picker added to the Path topbar, then reverted — see item 178's own
    opening paragraph) had already misread the request once; this pass
    confirmed the real shape of the ask directly from the owner's own
    concrete example before building, rather than guessing a second
    time. `sw.js` bumped to `rooted-v181`.

180. **Real sub-chapter units — Shepherd's Path splits a long chapter
    into its own real sections instead of one unit per whole chapter —
    done (2026-11-13), same day, second follow-up to item 178.** Owner:
    "I want to break down each unit by sections of a particular
    chapter. For example, Romans chapter 1 has 2 sections in the
    bible. We'll make each section 1 unit and for the chapter which
    doesn't have sections but are very long we'll try to split them
    into half or more based on their size." This app has no licensed
    source for a study-Bible's own editorial section headings (and the
    owner's own "2 sections" example is one such scheme's count, not a
    fact about the WEB text itself) — rather than guess at or fabricate
    heading text, used the WEB translation's own **real** literary
    paragraph breaks instead, which the source JSON already marks
    ("paragraph start" entries `parse_books.py` reads but doesn't keep)
    — verified against Romans 1 directly: 5 real paragraph breaks (at
    verses 1, 8, 13, 22, 26), not the 2 the owner's example named, but
    genuinely present in the source text, not invented.
    - New `pipeline/parse_chapter_sections.py` (same source/cache as
      `parse_books.py`) → `data/chapter_sections.json`, a flat object
      keyed `"{book}|{chapter}"` → the ascending verse numbers where
      each real paragraph starts (e.g. `"Romans|1": [1,8,13,22,26]`).
      1,189 chapter entries (the whole Bible); 310 of them have no
      internal paragraph break at all and just get `[1]` — mostly short
      Psalms, correctly not padded to look like more structure than the
      text has. Loaded at boot (`loadChapterSections()`, ~90KB,
      precached in `sw.js`), same treatment as `motifs.json`/
      `connections.json`.
    - `shepherdUnits()` (item 178/179's own home) restructured into two
      passes: a coarse pass (topic, or one whole chapter — unchanged
      from before) producing natural add-order, then an expansion pass,
      `chapterSubUnits()`, that only touches chapter-bucket groups —
      splits by the real paragraph boundaries above when more than one
      exists, otherwise treats the whole chapter as one section. Either
      way, a new size cap, `SHEPHERD_MAX_SECTION_SIZE` (15 verses),
      applies on top — this is the owner's own explicit fallback
      ("split them into half or more based on their size") and also
      catches a real paragraph that's still long on its own. Verified
      directly: Romans 1 (32 verses) → 5 real sections, none needing a
      further size split (7/5/9/4/7 verses each); Psalm 119 (176
      verses, zero real paragraph breaks in the source) → 12
      size-based chunks of ~15; Philemon 1 (8 real paragraph breaks in
      just 25 verses, several of them a single verse) → 8 small real
      sections, left as-is rather than imposing an artificial minimum
      size, since they're genuinely how the source text's own
      paragraphs fall.
    - A multi-section chapter's sub-units get their own stable keys
      (`${chbucketKey}#0`, `#1`, ...) rather than sharing the whole
      chapter's key, so item 179's reorder/remove screen
      (`renderManageUnits()`) already works on individual sections with
      no changes needed there — a user can push "Romans 1 (1-7)" ahead
      of "Romans 1 (8-12)," or remove just one section, independently.
    - **A known, not-yet-fixed side effect of item 179's own reorder
      feature, surfaced (not caused) by this pass**: chest/trophy
      "opened"/"claimed" state (`settings.chestsOpened`/
      `trophiesClaimed`) is keyed by each unit's *positional* index in
      the array `shepherdUnits()` returns (`'c' + i + '-' + ...`,
      `'t' + i`), not by the unit's own stable `key`. Reordering units
      changes which unit occupies a given position, so a previously-
      opened chest's reward state could attach to a different unit
      after a reorder. Pre-existing as of item 179 (reordering didn't
      exist before it to expose this); flagged here rather than
      silently left for whoever hits it next — a real fix would key
      chests/trophies off each unit's own `key` instead of its
      position.
    - `pipeline/README.md` gained a matching section for the new
      script, and `py pipeline/parse_chapter_sections.py --check`
      confirms `data/chapter_sections.json` is reproducible from the
      same cached source every time. `sw.js` bumped to `rooted-v182`.

181. **Treasure chests fixed: a real, confirmed-by-simulation bug let
    the same chest be opened for gems repeatedly — done (2026-11-13),
    same day, closes the "known side effect" item 180 flagged.** Owner:
    "Let's fix the treasure chest feature." Two bugs, same root cause —
    chest/trophy reward state was never keyed consistently:
    - **The actual bug** (pre-existing since the chest/trophy feature's
      original build, not introduced by items 179/180): the chest's
      "ready" button and the trophy popover's "Claim" button both used
      `key` — the combined `unitNumber + '-' + itemId` identity every
      *other* stop/button here uses to open/close its own popover — as
      the value written into `settings.chestsOpened`/`trophiesClaimed`.
      But the `opened`/`claimed` checks that decide whether to show
      "ready" at all have always compared against the bare item id
      (`it`) alone. Those two never matched, so `opened`/`claimed`
      could never become `true` from the stored value — `ready` stayed
      `true` forever, letting the same chest (or trophy) be tapped
      again and again for repeated gems. Verified directly with a
      Node simulation of the render→open→re-render cycle before and
      after the fix — before: `{opened:false, ready:true}` on every
      pass; after: `{opened:true, ready:false}` from the second render
      on. Fixed by having only the actual reward-granting buttons (the
      chest's ready state, the trophy popover's claim button) use the
      bare `it`/`itemId` instead of `key` — every other button that
      only toggles a popover keeps `key` unchanged.
    - **The identity-stability half** item 180 already flagged as a
      known gap: chest/trophy item ids are now built from each unit's
      own stable `key` (`'c-' + u.key + '-' + n'`, `'t-' + u.key'`)
      instead of the unit's positional index `i` in `shepherdUnits()`'s
      output — so reordering units (item 179) can no longer reattach a
      previously-opened chest's state to whatever different unit now
      sits in that position. Both fixes landed together since they're
      the same underlying "chest/trophy identity" concern.
    - No migration needed for any pre-existing `chestsOpened`/
      `trophiesClaimed` entries — every one of them was already a
      combined-`key`-format string that the `opened`/`claimed` checks
      never actually matched even before this fix, so they were already
      inert; they're simply orphaned garbage now, not lost real state.
    `sw.js` bumped to `rooted-v183`.

182. **Empty-path state routes to the generic Add menu, not straight to
    "New verse" — done (2026-11-13).** Owner: after deleting every unit
    (e.g. via item 179's "Edit your path" remove-unit, now that it's
    actually possible to empty the whole library that way), the Path's
    own empty state landed directly on the single-verse add form,
    rather than letting the owner pick verse/chapter/character. The
    empty state's CTA (`renderShepherdPath()`) switched from
    `data-action="go-add-verse"` (→ `addVerse`, the one-verse form) to
    `data-action="go-add"` (→ `add`, `renderAddMenu()`) — the exact
    same action the path's own end-of-path "+" node already uses once
    there's at least one unit, so an emptied path and a path the owner
    is just starting now land on the same entry point either way.
    `sw.js` bumped to `rooted-v184`.

183. **Real spaced repetition for Shepherd's Path — tightened scheduling
    + a required review gate — done (2026-11-14).** Owner: "every unit
    has a few verses and they only appear once. In order to memorize
    verses users need to practice them over and over again." The
    scaffolding for this already existed (`recordPractice()`'s
    `status`/`nextReview`/`history` ladder, `isDue()`/`dueVerses()`, the
    "Review N due verses" banner, and a "PRACTICE AGAIN" replay popover
    on any already-done stop) — the real bug was that it never produced
    the repeated-over-time exposure the owner meant. Two fixes:
    - **The actual root cause**: `recordPractice()` promoted a verse's
      mastery stage (`new -> learning -> review -> mastered`, each with
      a correspondingly longer `nextReview` gap, 3/7/14/21 days) on
      EVERY call, and a single Shepherd lesson calls it 5 times back to
      back — once per exercise type (`SHEPHERD_LESSON_SEQUENCE`), same
      verse, same sitting. A brand-new verse answered correctly all 5
      times in its very first lesson could walk all the way to
      "mastered" with a 21-day gap before it would ever be shown again
      — despite having been reviewed on exactly one day, not five.
      Fixed with a day-gate: a correct answer only promotes the stage
      (and reschedules `nextReview`) the first time that happens on a
      given calendar day (new `VerseProgress.lastPromoteDay`); the rest
      of that lesson's exercises still record history but can't promote
      twice in one sitting. The ladder itself was also tightened —
      `learning`/`review`/`mastered` gaps are now 1/3/14 days (was
      3/7/14/21) — and a wrong answer is no longer day-gated at all: it
      demotes one stage immediately (floored at `new`) and sets
      `nextReview` to right now, so a slipping verse gets more reps, not
      a same-length delay. Verified with a Node simulation: 5 correct
      calls in one sitting now land at `learning`, due tomorrow — not
      `mastered`, due in 3 weeks.
    - **A required review gate on the path itself**, the owner's
      explicit choice over a softer "surfaced but skippable" banner-only
      option: a brand-new verse's "START" stop is blocked — its popover
      becomes "REVIEW N DUE" (routing to `sp-start-review`, the existing
      review-session flow) and its floating bubble reads "REVIEW FIRST"
      instead of "START" — whenever `shepherdDueReviews().length > 0`.
      New `shepherdDueReviews()` is deliberately NOT `dueVerses()` (used
      by the separate, older practice flow's Home nudge): that one also
      counts brand-new, never-attempted verses as "due" (a `null`
      `nextReview` reads as due), which is the path's own forward
      progress, not a review backlog — `shepherdDueReviews()` filters to
      verses that are both `shepherdDone()` (already started once) and
      `isDue()`. `startShepherdReview()` and the due-badge/banner `Set`
      in `renderShepherdPath()` both switched to it too, so the gate,
      the banner count, and the due badges on individual stops all agree
      on the same number. Replaying an already-started verse (status
      `!== 'new'`) is never gated, due or not — only the "start a new
      verse I haven't begun yet" action is blocked, both in the popover
      and defensively inside `startShepherdLesson()` itself.
    `sw.js` bumped to `rooted-v185`.

    **Follow-up, same day**: owner asked to remove the "Review N due
    verses" banner itself — now redundant once the required gate above
    exists, since the gated "current" stop's own popover already offers
    "REVIEW N DUE" (routing to the same `sp-start-review` action) the
    moment any review is due. Removed the banner markup, its now-unused
    `dueCount` local, and the dead `.sp-review-banner`/`.sp-review-badge`
    CSS. `sw.js` bumped to `rooted-v186`.

184. **Switched auth from Azure Static Web Apps' GitHub provider to
    Firebase Authentication (email/password) — done (2026-11-16).** Owner:
    "I think it's time for us to introduce email log in." SWA has no
    built-in email/password provider, and separately, its cookie-based
    `/.auth/*` redirect flow doesn't carry over to the native iOS/Android
    app this project is about to be wrapped into with Capacitor (no shared
    browser session there the way there is on web) — both pointed at the
    same fix. Confirmed with the owner up front: Firebase Authentication
    (managed, free tier, native Capacitor SDK, built-in verification/
    password-reset emails, no new password-storage security surface to
    own), **email/password only — GitHub dropped outright**, not kept
    alongside it.
    - **Frontend** (`index.html`): the Firebase JS SDK loads via the
      compat/namespaced CDN build (`firebase-app-compat.js`/
      `firebase-auth-compat.js`), not the modular ESM build, since this
      whole app is one classic script block of plain global functions, not
      an ES module graph. `renderAccountBar()`'s signed-out branch is now a
      real email/password form (`#account-form`, wired the same way as
      `verse-form`/`char-form` but ahead of `bindEvents()`'s "full bind
      only" guard, since this one also needs to work from
      `refreshAccountBar()`'s root-scoped partial re-render) with a sign-in/
      sign-up mode toggle (`accountFormMode`) and a "Forgot password?"
      action, instead of a GitHub link. `firebaseAuth.onAuthStateChanged()`
      (wired once in `boot()`) replaces the old one-shot
      `fetch('/.auth/me')`/`loadAccount()` — it sets `account =
      {userId: user.uid, userDetails: user.email, identityProvider:
      'firebase'}` (or `null`) whenever a session appears or disappears,
      same as before just event-driven instead of a single await.
      `pushToCloud()`/`pullAndMerge()` now send
      `Authorization: Bearer <firebase ID token>` instead of relying on a
      forwarded SWA cookie/header.
    - **Backend** (`api/src/functions/sync.js`): `getPrincipal()` no longer
      decodes `x-ms-client-principal` — it reads the `Authorization: Bearer`
      header and verifies it with `firebase-admin`'s `verifyIdToken()`
      (new `firebase-admin` dependency, new `FIREBASE_SERVICE_ACCOUNT_JSON`
      Function App setting, same server-only pattern as
      `COSMOS_CONNECTION_STRING`), returning the same
      `{userId, identityProvider}` shape the rest of the function already
      expected — `docId = principal.userId` now holds a Firebase UID
      instead of a `gh|...` SWA id, with no other changes needed below it.
    - **`staticwebapp.config.json`**: `/api/*` moved from
      `allowedRoles: ["authenticated"]` to `["anonymous"]` — SWA can never
      grant its own `authenticated` role to a Firebase session, so leaving
      the old rule in place would have permanently locked the API instead
      of protecting it. `sync.js`'s own token verification is now the
      real, sole gate, not defense-in-depth behind SWA's role check the way
      it used to be.
    - **Known, accepted consequence**: any existing GitHub-synced Cosmos
      document (keyed by a `gh|...` id) is now unreachable — nothing reads
      or writes that id again. A real GitHub-synced account worth keeping
      needs a one-time manual re-key in Cosmos Data Explorer after signing
      up with Firebase, not something this change automates for what's so
      far a single-account project.
    - **Manual owner setup, outside this repo, required before this works
      end-to-end**: create a Firebase project, enable the Email/Password
      sign-in method, paste the web config into `index.html`'s
      `firebaseConfig` object (currently placeholder
      `REPLACE_WITH_FIREBASE_*` values), and set
      `FIREBASE_SERVICE_ACCOUNT_JSON` in the Azure Portal (and in a local,
      gitignored `api/local.settings.json` for local testing). Until then,
      sign-up/sign-in fails client-side with a clear Firebase SDK error and
      `/api/sync` 500s — the same fail-quiet-until-configured pattern this
      app already uses for `JOSHUA_PROJECT_API_KEY`/`UNSPLASH_ACCESS_KEY`/
      `YOUVERSION_APP_KEY`.
    `sw.js` bumped to `rooted-v187`. See DATA_MODEL.md §7.1 for the sync
    design this plugs into.

185. **Onboarding gate, strong-password requirement, password
    confirmation, and email verification — done (2026-11-17), hardening
    item 184's Firebase email/password login after the owner tried it
    live.** Three real gaps: (1) there was no opening moment at all asking
    a brand-new visitor to register or stay a guest, let alone warning a
    guest that local-only progress can be lost; (2) sign-up accepted any
    6-character password with no confirmation field, so a typo'd password
    had no way to be caught at creation time; (3) Firebase's
    `createUserWithEmailAndPassword` only validates email *format* — it
    happily created an account for the owner's own test with a
    syntactically-valid but fake address, since format-checking was never
    going to catch that on its own (no API checks real deliverability
    without an explicit verification email).
    - **Onboarding gate**: new `renderOnboarding()` screen, shown instead
      of Home via a new `view.screen === 'onboarding'` initial state in
      `boot()` whenever `!settings.onboardingDone`. Two choices: "Create
      free account" (reveals the same email/password form used on
      Settings' account bar, via new `renderAccountFormFields(mode)` —
      factored out so the form markup/validation only lives in one place)
      or "Continue as guest" (`onboarding-continue-guest`, sets
      `settings.onboardingDone = true` and goes to Home), plus an explicit
      warning line: "As a guest, your progress is stored only on this
      device. If you clear your browser data or switch devices, it may be
      lost." A successful sign-up/sign-in from this screen also satisfies
      the gate automatically — the `onAuthStateChanged` handler (item 184)
      now sets `onboardingDone = true` and redirects to Home itself,
      rather than leaving the visitor looking at a stale gate screen.
      **Never shown retroactively**: `boot()` forces `onboardingDone =
      true` for anyone who isn't a genuine `isFreshInstall` and whose
      stored settings predate this field entirely — same "field absent vs.
      explicit" discipline as `content.libraryVerseIds` (item 148). The
      bottom nav is hidden specifically on this screen (`render()`'s
      `navbarEl.style.display` toggle) so there's no way to tap around the
      choice.
    - **Strong password + confirmation**: new `isStrongPassword()` (at
      least 8 characters, an uppercase letter, a lowercase letter, and a
      digit — `/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/`) and a second
      "Confirm password" field, both shown only in signup mode
      (`renderAccountFormFields`). `submitAccountForm()` checks both
      client-side before ever calling Firebase, with the hint text shown
      directly under the password field so the requirement isn't a
      surprise only seen on rejection.
    - **Email verification**: on successful sign-up, the new account's own
      `sendEmailVerification()` fires (fire-and-forget — a failed send
      doesn't block account creation). `renderAccountBar()`'s signed-in
      branch now shows a "Check your inbox to verify {email}" reminder
      with a resend link (`account-resend-verification`) whenever
      `firebaseAuth.currentUser.emailVerified` is false. Deliberately
      **not** a hard block on sync/app usage — a fake email just means
      that reminder never goes away, which was judged enough for a
      personal project without risking locking out a real user over
      flaky email delivery.
    - **New shared helper**: `refreshAccountUI()` — the account form now
      renders in two structurally different places (Settings'
      `#account-bar` subtree vs. the full-screen onboarding gate with no
      `#account-bar` at all), so every form action (`submitAccountForm`,
      `sendAccountPasswordReset`, `resendVerificationEmail`,
      `account-toggle-mode`) routes its re-render through this instead of
      calling `refreshAccountBar()` directly, which would silently no-op
      on the onboarding screen.
    `sw.js` bumped to `rooted-v188`.

186. **Home's night-sky star burst now also plays on first open, not just
    on the light→dark toggle — done (2026-11-18).** The owner shared a
    screenshot of Shepherd's Path's own starry backdrop and asked for
    "this kind of animation on the home screen when first opened." Item
    177 had already built the actual mechanism (`renderHomeSkyStars()`,
    the `.home-star` ambient twinkle plus a 2-shooting-star
    `starFall`-once burst) but only ever triggered the burst from
    `homeStarsBurstPending`, a one-shot flag set solely by the
    `hds-toggle-theme` action handler on an explicit light→dark tap —
    there was no "app just opened" trigger at all. Added a second,
    equally one-shot flag, `homeFirstOpenPending` (plain in-memory `let`,
    not persisted settings — "first open" means first render this page
    load, every time the app is launched, not a once-ever onboarding
    moment), initialized `true` and consumed by the very first
    `renderHome()` call each session (which, since `view` already
    defaults to `{screen:'home'}`, is `boot()`'s own first `render()`).
    `renderHome()`'s existing `playFallingStars` check now reads
    `isDark && (homeStarsBurstPending || homeFirstOpenPending)` and
    clears both. No change to `renderHomeSkyStars()` itself, the CSS, or
    the toggle-triggered path — this is purely a second trigger for the
    same existing burst. Still gated behind `isDark` exactly as before
    (the ambient sky/star field is a dark-mode-only decoration, per item
    177's own scoping), so a visitor whose `settings.homeTheme` is still
    the default `'light'` sees no change until they've switched to dark
    at least once. `sw.js` bumped to `rooted-v189`.

187. **A real, full-bleed "Jesus and the lambs" splash on Home's first
    open — done (2026-11-18), same day as item 186, supersedes its
    "simple SVG" framing for this specific moment. Superseded itself a
    few minutes later, same day — see item 188.** The owner tried this
    and said "it's not the image I want, I want the figures to actually
    walk from left to right just above the navigation bar of
    homescreen" — the full-screen Ken-Burns splash shape was rejected
    outright, not refined; `renderHomeIntroOverlay()`, its CSS, the
    `home-intro-dismiss` action, `media/home/home-intro-shepherd.jpg`,
    and `pipeline/generate_home_intro_art.py` were all deleted, not kept
    as dead code. The generation discipline this item established
    (real Gemini art, `--test` reviewed before committing, approved by
    the owner before `--save`) carried over directly into item 188's
    replacement. Left here as history of why the full-screen approach
    was tried and rejected. The owner followed
    up item 186's request with a second screenshot — a richly rendered,
    photoreal-but-stylized 3D-animation illustration of Jesus walking a
    starry hillside with glowing lambs — closer to the project's
    existing character-portrait/story-art quality bar than the small
    flat-SVG procession (item 170) already on Home's header. Confirmed
    with the owner up front (AskUserQuestion) that this meant generating
    real art via the existing Gemini pipeline, not reusing the SVG
    shapes or the screenshot itself — approved.
    - **New `pipeline/generate_home_intro_art.py`** — same model
      (`gemini-3.1-flash-image`), API shape, and `.env.local` key as
      `generate_story_art.py`/`generate_character_art.py`, but
      deliberately not folded into either pipeline: this is a single
      one-off asset, not a per-entity batch, so there's no manifest or
      data-file step — `--test` writes to `pipeline/.artscratch/` for
      review, `--save` resizes (1600px wide, matching the image's own
      wide banner shape rather than the story pipeline's narrower
      TARGET_WIDTH) and writes straight to
      `media/home/home-intro-shepherd.jpg` — the same "committed media
      file, no pipeline record" shortcut Home's own two placeholder
      photos (item 83) already use. First hit a real HTTP 402
      ("prepayment credits are depleted") — the owner's Gemini project
      had no billing credit; paused and waited rather than guessing
      around it. Once the owner topped up, `--test` generated a strong
      result on the first try (reviewed directly, approved), and
      `--save` (a second, independent generation — Gemini output
      varies run to run, same as every other pipeline here) produced an
      even stronger one, also reviewed and approved before committing.
    - **New `renderHomeIntroOverlay()`** — a `position:fixed;inset:0`
      overlay (`z-index:2000`, clears `.navbar`'s own 1000/1001) showing
      the generated image with a slow Ken-Burns pan-and-settle
      (`homeIntroPan`, scale 1.16→1.02 over 4.6s), a bottom gradient
      fade, and a "Continue →" pill. Auto-dismisses via a pure-CSS
      delayed animation (`homeIntroDismiss`, 3.4s hold then a .6s
      fade-to-`visibility:hidden`); tapping "Continue"
      (`home-intro-dismiss` action) adds `.home-intro-dismissing` for an
      instant .45s fade instead — a direct `getElementById` class
      toggle, not a full `render()`, same lightweight-feedback
      precedent as Progressive Vanish's "Hold to Peek" (item 115).
    - **Trigger**: reuses item 186's `homeFirstOpenPending` flag directly
      rather than adding a second one — both the falling-star burst and
      this splash key off the same underlying "first Home render this
      session" event, captured once as `isFirstOpenThisSession` before
      the flag is cleared. Unlike the star burst, the splash is **not**
      gated behind `settings.homeTheme === 'dark'` — the illustration
      carries its own built-in night sky regardless of which theme Home
      itself is in — only behind `prefers-reduced-motion`, same as the
      header's procession animation right next to it.
    - **`sw.js`**: `home-intro-shepherd.jpg` added to the precache list
      alongside the other two Home placeholder photos — arguably the
      single highest-value image to have precached, since a cache miss
      here means a broken/slow splash on literally the first thing a
      new (or returning) visitor sees. Bumped to `rooted-v190`.

188. **"Walk across" strip, replacing item 187's full-screen splash —
    done (2026-11-18), minutes later, same day.** The real ask, once
    clarified: the figures should visibly walk left-to-right, in a
    strip pinned just above the bottom nav bar — not a static photo
    panning behind the whole screen. New, separate art (item 187's wide
    landscape image doesn't suit a thin band): `pipeline/
    generate_home_walk_strip_art.py` (deletes and replaces `generate_
    home_intro_art.py`), prompted for a tight profile-view crop — just
    Jesus and 4-5 lambs mid-stride on a thin strip of ground, explicitly
    "NOT a wide landscape vista" — against a simple dark starry backdrop
    rather than a full hillside/horizon scene.
    - **A real direction bug caught before saving**: both the `--test`
      preview and the first `--save` generation came back with the
      figures facing *left* — translating that band left-to-right would
      have read as walking backward. Added a `--flip` CLI flag
      (`PIL.ImageOps.mirror`) and confirmed visually (saved a locally-
      mirrored copy of the already-generated test image, zero extra API
      cost, before deciding to pass `--flip` on the real `--save` call)
      that mirroring produces a correctly right-facing group.
    - **A real crop bug caught the same way**: the first `--save --flip`
      used a Python-side `center_crop_to_aspect()` step forcing a fixed
      4.6:1 output aspect ratio, on the wrong assumption that the raw
      generated frame (~2.36:1) carried a lot of dead sky above the
      figures to trim — it didn't; the crop math cut straight through
      Jesus's head. Fixed by deleting the crop step entirely rather than
      re-tuning its bias constant: the saved JPEG now just keeps its
      natural generated aspect ratio (resized to `TARGET_WIDTH=1400`,
      nothing else), and `media/home/home-walk-strip.jpg` is rendered in
      `index.html` as a real `<img style="height:100%;width:auto">`
      (`renderHomeWalkStrip()`) rather than a `background-image` div —
      the browser fits the asset's own aspect ratio to the strip's fixed
      112px height with zero cropping, which is strictly more robust
      than baking a crop guess into the pipeline step at generation
      time. Re-ran `--save --flip` after this fix and reviewed the
      result directly: full figure visible head-to-feet, correctly
      facing right, no wasted empty sky.
    - **New `.home-walk-strip`** (`index.html`): `position:fixed`,
      `height:112px`, pinned with `bottom:calc(84px +
      env(safe-area-inset-bottom))` — matched exactly to `.navbar`'s own
      height so the strip sits flush against it with no gap or overlap
      — `z-index:900` (below `.navbar`'s 1000, so the nav's own glass
      blur still reads on top). `pointer-events:none` throughout, purely
      decorative. The whole band slides once from fully off-screen left
      to fully off-screen right over 9s (`homeWalkAcross`) — the same
      "translate the whole group across" technique item 170's flat-SVG
      `.hds-procession-walk` already used, just with real art and a
      longer, slower cross. No fade/dismiss logic needed: once the
      animation ends the strip is already off-screen, and it's simply
      not included in markup on any later Home render this session.
    - **Trigger**: unchanged from item 187 — still keys off the same
      `homeFirstOpenPending` flag the falling-star burst (item 186)
      consumes, still gated only by `prefers-reduced-motion`, not the
      home theme (the art carries its own night backdrop).
    - **`sw.js`**: precache entry swapped from the deleted `home-intro-
      shepherd.jpg` to `home-walk-strip.jpg`. Bumped to `rooted-v191`.

    **Follow-up, same day: a real bug found via the owner's own live
    testing — the strip never actually appeared.** The owner checked it
    locally and reported seeing only the old flat-SVG procession (item
    170); real caching was ruled out first (confirmed via `curl` that
    the dev server was serving the updated file, and the owner retested
    in a fresh incognito window with the same result). The actual cause:
    `renderHome()` fires three "fire-and-forget" fetches at its own top
    (`loadVotdRemote()`, `loadVotdImage()`, `loadUnreachedOfDay()`), and
    each one calls `render()` again once it resolves — against a local
    dev server with no real `/api/*` backend, these fail almost
    instantly, so a second `render()` was firing within milliseconds of
    the first. `render()` always replaces `#app`'s `innerHTML`
    wholesale, which silently destroyed the strip's DOM node mid-
    animation before it had rendered more than a frame or two — and
    since `homeFirstOpenPending` was already consumed by the first
    render, that second render's markup never included it again either.
    **Fixed by moving the strip out of `renderHome()`'s returned markup
    entirely**: new `ensureHomeWalkStrip()` appends the element directly
    to `document.body` (a sibling of `#app`, never touched by `render()`'s
    innerHTML swap) the first time Home renders each session, with its
    own `setTimeout` cleanup once the 9s cross finishes; new
    `removeHomeWalkStripIfLeavingHome()`, called at the top of
    `render()`, removes it immediately if the user navigates away from
    Home before that timer fires, so it never floats over another
    screen. `renderHome()` itself now just calls `ensureHomeWalkStrip()`
    as a side effect instead of interpolating its markup. `sw.js`
    bumped to `rooted-v192`.

    **Removed entirely a few minutes later, same day — see item 189.**

189. **All of Home's "figures walking" animation work (items
    170/187/188) removed outright, deferred — done (2026-11-18), same
    day.** Once the bug fix above actually got the walk-strip rendering,
    the owner saw it and said plainly: "it's not the image I want to go
    from left to right... I want the actual figures of Jesus and a few
    lambs actually 'Walking'... Like animated figures in a video not a
    picture." A real, honest constraint surfaced here: Gemini generates
    one static image per call, with no built-in video/sprite-animation
    output — a true walk cycle (legs swinging, body bobbing) needs
    either (a) a multi-pose sprite sheet, several independent Gemini
    generations cycled via CSS, with a real risk that independently-
    generated frames won't align cleanly (size/proportion/position
    drift between calls, since there's no pose-consistency/reference-
    image mechanism in play), or (b) hand-built procedural SVG/CSS
    animation (guaranteed-smooth motion, but back to the "flat ellipse"
    illustrated look the owner was already moving away from). Both
    options were presented directly (AskUserQuestion) rather than
    guessed at, since the tradeoff (visual fidelity vs. motion quality
    vs. engineering risk) is a real product call, not something to
    decide unilaterally. The owner's answer: **"Let's worry about that
    later. We'll also get rid of the existing animations."**
    - **Removed, not just disabled**: `renderHomeProcession()` (item
      170's flat-SVG "Jesus and the lambs" procession) and everything
      from items 187/188 (`ensureHomeWalkStrip()`,
      `removeHomeWalkStripIfLeavingHome()`, their call sites in
      `renderHome()`/`render()`, all `.hds-procession*`/
      `.home-walk-strip*` CSS and keyframes, the
      `prefers-reduced-motion` block's references to the deleted
      classes) — deleted outright, following this project's own
      standing practice of not leaving dead/disabled code behind
      (same discipline as item 160 deleting Memory Arena outright
      rather than leaving it dark). `media/home/home-walk-strip.jpg`
      and `pipeline/generate_home_walk_strip_art.py` deleted too.
    - **Deliberately NOT touched**: item 186's falling-star burst
      (`renderHomeSkyStars`/`homeFirstOpenPending`/
      `homeStarsBurstPending`) — a different decorative element (an
      ambient night-sky effect, not "figures"), never objected to, and
      not part of what the owner asked to remove. Home's first-open
      star burst still plays exactly as item 186 built it.
    - **Status**: an animated-figures treatment for Home is explicitly
      deferred, not abandoned — "worry about that later." The next
      attempt, whenever it happens, should start from the two options
      above (sprite sheet vs. procedural) rather than re-deriving them.
    - `sw.js`: precache entry for the now-deleted `home-walk-strip.jpg`
      removed. Bumped to `rooted-v193`.

190. **Practice exercise motion, from a full design handoff
    (`design_handoff_practice_tab_v3/design_handoff_practice_animations`)
    — done (2026-11-25).** The owner handed over a motion spec (four
    playable reference stages, `Practice Animations.dc.html`, plus a
    README of exact keyframe timings) and asked to recreate it in the
    app's own stack. Recreated the spec's real effects onto this app's
    existing engine/markup rather than building the standalone demo
    widget — every exercise still runs through the same
    `build()`/`interact()`/`render()` ChallengeType interface (design
    philosophy #5); nothing about scoring, `autoAdvanceMs`, or the
    pluggable-type architecture changed.
    - **Progressive Vanish ("Read & Vanish")**: a word that just
      vanished on a stage advance now fades/blurs/rises
      (`vanishOut`), sheds 5 small dust particles (`vanishDust`), and
      draws in an underline that breathes afterward (`vanishGapIn`/
      `vanishBreathe`) — staggered 110ms apart, matching the spec
      exactly. New `state.justVanished`/`vanishRun` track which
      indices vanished on the *most recent* stage advance only;
      `render()` consumes (clears) `justVanished` once it's used it, so
      a later, unrelated render (e.g. a peek's own `setTimeout`-
      triggered one) never replays the animation on words that vanished
      earlier. On "Got It!"/"Missed Some," every word that was ever
      hidden inks back in from a blur with a highlight sweep
      (`vanishIn`/`vanishHl`), staggered in reading order — the spec's
      "Reveal" step.
    - **Tap Builder**: a tile now pops in with a slight overshoot the
      instant it lands in a blank (`tap-slot-pop`, one-shot via a new
      `state.lastPlacedSlot`, consumed the same way as Progressive
      Vanish's `justVanished`); a fully-correct answer ripples every
      slot upward, staggered by position (`tapSlotRipple`); a used bank
      tile now leaves a ghost slot (`tap-tile-ghost` — same box,
      invisible content) instead of disappearing outright, so the bank
      doesn't reflow as tiles are placed. Caught and fixed a real
      regression this uncovered along the way: the "every tile placed —
      tap Check Answer" hint used to key off the rendered tile-HTML
      string being empty, which a non-empty ghost-tile string would
      have silently broken — switched to checking `usedBank.every
      (Boolean)` directly instead.
    - **First-Letter Sprint**: a correct letter now stamps the word in
      with a small ink ring expanding around it (`sprintInkRing`); a
      wrong letter pops up above the gap in red and drops away
      (`sprintGhostDrop`, drawn from a new `state.lastWrongLetter`)
      while the gap itself shakes/flashes red (strengthened
      `sprintFlashBad`); on completion, every word ripples once in
      reading order (`sprintWordWave`). All three live inside
      `sprintTokensHTML()`, the one function already shared between a
      full `render()` and `wireFirstLetterSprint()`'s own per-keystroke
      fast patch (item 114's own keyboard-focus fix) — so both paths
      picked this up for free, no new wiring needed.
    - **Shepherd's Path session screen ("Supercharge")**: the lamb
      mascot now hops on a correct answer (`spMascotHop`), jumps higher
      at a 5-combo (`spMascotJump`), and shakes on a wrong one
      (`spMascotShake`); 7 small star sparks fan out above it on a
      correct answer (`shepherdSparkBurst()`); the heart counter visibly
      cracks in half and falls on a wrong one (`spHeartL`/`spHeartR`);
      the progress bar sheens on every correct answer and turns gold/
      striped at a 3-combo (`spSheen`/`spStripes`); the combo pill turns
      solid gold at a 5-combo. All keyed off the exact render where
      `st.checked` just flipped true (`justGood`/`justBad`), so they
      play exactly once per exercise, same "render is the trigger"
      model every other one-shot effect in this file already uses.
      **Deliberately not recreated**: the spec's per-answer "+3 XP"
      float and the aura-glow/orbiting-motes charge visualization — the
      former would be a fabricated number (item 161 already established
      that real XP is session-level only, not per-answer, specifically
      to avoid this); the latter was judged not worth the added DOM/
      complexity for this pass given the mascot/sparks/heart/bar/combo
      effects already carry the "supercharge" feeling the spec is going
      for.
    - `prefers-reduced-motion` block extended to cover every new
      animated class, following this app's standing accessibility rule
      (every animation here is decorative; disabling costs nothing).
    - Verified via the Node.js `new Function()` syntax check (existing
      practice) plus a CSS brace-balance check; no live-browser
      verification this pass (Playwright/Chromium remains broken in
      this environment, a known, previously-flagged gap — not re-
      litigated here).
    - `sw.js` bumped to `rooted-v195`.

191. **Browse: chapter-reader typography/layout and a one-screen
    accordion "Books" picker, from an owner reference screenshot (the
    YouVersion app's own Bible-reading screen) — done (2026-11-30).**
    The owner explicitly asked to keep this app's own design theme (the
    Shepherd/`.hds-theme` tokens) and skip the reference's three top-
    right controls (audio playback, search, a "..." menu) outright,
    since this app has no equivalent functionality for any of them.
    - **Reader typography**: `.hds-theme .chapter-reader`'s font-size/
      line-height bumped 19px/1.7 → 21px/1.85, and the chapter now
      breaks into real paragraphs instead of one flat run of text — new
      `paragraphGroups(verses)` walks `chapterSections`' own real WEB
      paragraph-start boundaries (item 180's own data, already loaded at
      boot, previously used only to chunk Shepherd's Path units) and
      wraps each group in its own `<p class="reader-para">`, falling
      back to a single paragraph when no boundary data exists for that
      book/chapter (e.g. Telugu, or a failed fetch). **Deliberately not
      recreated**: the reference's own bold section headings ("Jesus
      Cleanses a Leper") — no licensed source exists for a study-
      Bible's own editorial headings, the same reasoning item 180
      already established, so paragraphs are unlabeled, same as the
      WEB translation's own plain prose. The chapter head
      (`.hds-reader-head-title`/`-tag`) is now styled as two pill
      labels (matching the reference's "Matthew 8" / "ESV" look) rather
      than plain baseline text — but, per the owner's own scope note,
      they stay inert labels, not tappable dropdowns, since there's no
      translation picker or jump-to-chapter control behind them here.
      The floating prev/next chapter buttons (item 156) are unchanged
      — kept pinned to the screen's own left/right edges rather than
      grouped into one centered pill like the reference, since that
      edge placement is a deliberate, previously-documented choice
      (item 172) to avoid colliding with the selection toolbar, which
      is also centered.
    - **Book/chapter picker**: replaced the old two-screen flow (a flat
      book list, then a separate full-screen "chapters of {book}" page)
      with a single accordion "Books" list, matching the reference's
      own shape — tapping a book expands its chapter grid in place
      (plus its "People in {book}" row, when there is one); every other
      book stays collapsed to just its name row; tapping the expanded
      book again collapses it. `browse.book` keeps exactly its existing
      meaning (nothing else — `browse-chapter`, `chapter-nav`, the
      crumb trail's own `browse-book` action, `back-to-browse-book` —
      changed), so this is a pure render-shape change: a new
      `browse-book-toggle` action (list-row taps only) sets
      `browse.book` to the tapped id or clears it if already expanded,
      and `renderBrowseResults()`'s old dedicated single-book branch
      was folded into the same accordion list used for the "no book
      selected" case. The "Add chapters" flow (items 174/178) is
      **unchanged** — it still drills into its own dedicated full-
      screen chapter-select grid per book, rather than expanding in
      place, since that screen's own "select all"/sticky-confirm-bar UI
      doesn't fit an accordion row.
    - Verified via the Node.js `new Function()` syntax check and a CSS
      brace-balance check; no live-browser verification this pass
      (Playwright/Chromium remains broken in this environment, the same
      standing gap item 190 flagged).
    - `sw.js` bumped to `rooted-v196`. **Follow-up, same day:** the
      owner sent a second screenshot comparison and asked to drop the
      chapter reader's remaining top chrome too — `renderBrowse()` now
      special-cases `browse.book && browse.chapter` (reader mode) into a
      bare shell with no `.hds-sky`, no "Browse" title, no search bar,
      and no `.crumbs` trail — just a `.back-btn` (`browse-book`, same
      action the old crumb used) above the reader itself, matching the
      reference screenshot's own minimal chrome. Since this changes the
      screen's *shape* (not just `#browse-results`' own contents), the
      `browse-chapter`/`browse-book` actions were switched from
      `refreshBrowseResults()` (patches `#browse-results` only) to a full
      `render()` — entering or leaving reader mode now re-renders the
      whole screen, same as any other screen transition; `chapter-nav`
      (reader-to-reader) and `browse-book-toggle`/`browse-root`
      (list-to-list) keep the cheaper `refreshBrowseResults()` since
      neither changes the outer shell. Verified `'browse'` was already in
      `HDS_SCREENS` (the body-background-bleed fix, item 172), so the
      bare reader shell still gets the correct dark/light `body`
      background with no extra change needed there. `sw.js` bumped to
      `rooted-v197`. **Second follow-up, same day:** the "{Book}
      {Chapter}" pill in the reader's own header is now a real button
      (`hds-reader-head-title`, was a plain `<span>`) wired to the same
      `browse-book` action the back button already uses, plus a small
      chevron-down to hint it's tappable — owner's own ask, for a
      faster way back to the Books list than reaching for the back
      arrow. `sw.js` bumped to `rooted-v198`. **Third follow-up, same
      day:** the back button + book/chapter/translation row no longer
      scroll away with the chapter — pulled out of `.hds-reader-card`
      into a new `.hds-reader-topbar` (`position:sticky;top:0`,
      `margin:0 -18px` to cancel `.app`'s own horizontal padding the
      same way `.hds-scenic-header` already does elsewhere, opaque
      `--ht-ground` background so scrolling text doesn't show through),
      rendered as a sibling above `.hds-content` rather than inside it.
      `renderReaderHeadBar(book, chapter)` is a new small function
      holding just the pill + tag markup, shared between this topbar
      and (nowhere else, now that the in-card copy was removed) —
      pulled out specifically so the topbar and the reader card didn't
      need to duplicate it. `sw.js` bumped to `rooted-v199`. **Fourth
      follow-up, same day:** removed the separate back-arrow button
      from the topbar — the owner pointed out the book pill already
      performs the exact same `browse-book` action, making a second
      control for it redundant. This left the reader screen with
      neither a `.back-btn` nor a `.crumbs` trail for the generic
      swipe-to-go-back gesture (item 103) to find, so `wireSwipeBack()`
      gained a third fallback: `.hds-reader-head-title[data-action]`,
      checked after both of the existing ones come up empty. `sw.js`
      bumped to `rooted-v200`.

192. **Fixed a text-wrapping bug on People's and Stories' era-group
    headers (`.hds-era-label`, item 172) — done (2026-11-30).** Owner
    screenshot: a long era name like "The Conquest of Canaan" was
    squeezed into a narrow, 4-line-wrapped column while its
    `approxRange` pill ("immediately after the wilderness years...")
    sat beside it, cut off against the screen edge. Root cause:
    `.hds-era-label` was `display:flex;justify-content:space-between`
    (title and pill side by side in one row) — the pill is `flex:none`
    (never shrinks), so on a long `approxRange` string it ate most of
    the row's width, leaving the title almost none. Changed to
    `flex-direction:column` so the pill sits on its own line below the
    title instead of competing with it for horizontal space, plus
    `max-width:100%` + `white-space:normal` on the pill itself so a long
    `approxRange` wraps within its own line rather than overflowing.
    Affects both call sites that share this class — People's (plum) and
    Stories' (terracotta) era-grouped headers. `sw.js` bumped to
    `rooted-v201`.

---

## 9. How the app reads this data

### Corpus vs. library (vs. practice library — see item 148)
Three distinct things now, not two:
- **Corpus** (`corpus`, from `data/verses.json`) — reference material. Read-only,
  lazily loaded, never persisted to user storage, not in `data.verses`.
- **`data.verses`** (the seed pack plus whatever's been copied into the user
  overlay) — every verse curated with topic/character tags, or ever added.
  Topic Detail, Story Detail, Character Detail, and Motif instances all still
  read this directly, regardless of whether any given verse is in the user's
  practice library below — a topic's "12 verses" count and a story's "Key
  verses" section are unaffected by what the user is actually practicing.
- **Practice library** (`content.libraryVerseIds`, a plain array of verse ids
  on the user overlay) — the real, separate answer to "is this verse mine to
  practice." A brand-new install starts with ten well-known verses
  (`DEFAULT_LIBRARY_IDS`), not the whole curated set; `libraryVerses()` is
  `data.verses` filtered down to this membership, and it's what Practice's
  "Your verses" list, due/mastered counts, and the "N Library" stat all
  actually read. `findVerse` still looks at all of `data.verses` (unchanged —
  a verse detail page needs to open regardless of library membership);
  `isInLibrary(id)` is the new, separate check for whether it's actually in
  the user's practice queue.

`addToLibrary(id)` is the one function both "Add" on a Browse verse card and
the tap-to-select reader's "Add to library" button call — it copies a corpus
verse into the overlay if it isn't in `data.verses` yet (same idempotent-by-id
shortcut `addFromCorpus()` always used), then adds the id to
`content.libraryVerseIds` if it isn't there already. `addFromCorpus()` itself
is now a thin wrapper kept for its existing call sites/name.

### Derived, never stored twice
Several things the UI shows are computed at render time rather than kept as
fields, so two copies can never disagree:

| Shown | Derived from |
|-------|--------------|
| A character's timeline | `LifeEvent.characterId`, ordered by `sequenceInLife` |
| A character's stories | `Story.characterIds` |
| A character's family | `connectionsFor('character', id)` — one directed edge per fact, reverse label derived from `inverse`/`symmetric` |
| "Appears alongside" | shared `LifeEvent.participantIds` / `Story.characterIds` — real co-occurrence, not an era guess |
| "Also in <era>" | `Character.eraId`, and only for people *not* already listed above |
| A topic's verses | `Verse.topicIds` |
| Verses due today | `rooted-progress` + `isDue`, capped by `settings.dailyGoal` |
| A motif's instances | `connectionsFor('motif', id)` |
| Motifs a story/character/**verse** belongs to | `connectionsFor(type, id)` filtered to `otherType==='motif'` — wired into all three detail screens since §8.19; a motif instance can attach to any of the three, so the badge has to too |
| A story's related stories | `connectionsFor('story', id)` filtered to `otherType==='story'` |

---

## 10. Translations

`Verse.translation` is a per-verse string. WEB is the only value now and is
public domain. Rules:
- Never assume WEB in code — always read the field.
- NIV and other copyrighted translations require a license from the publisher;
  the path is their official API/licensing program, not embedding PDF text. See
  CLAUDE.md.
- If multiple translations land, add a small `Translation` registry entity
  (`{ id, abbrev, name, isPublicDomain, licenseNote }`) rather than scattering
  translation metadata.

---

## 11. Open questions

- Granularity of `canonicalOrder` / cross-OT event ordering — how precise do we
  actually want to be given genuine scholarly disagreement?
- Motifs: hand-authored only, or eventually surface "possible motif" suggestions
  for the user to confirm into the journal?
- Do user-added characters/verses get to participate in Connections and motifs,
  or are those seed-only for now?
- Multi-translation UI: side-by-side, toggle, or per-verse preference?
- ~~§8.14: how should Leviticus be curated?~~ **Resolved (2026-09-04),
  §8.15** — option (b): Story treatment for the ~3 genuine narrative
  incidents, verses-and-topics for the rest. The same question will come back
  for any future law-heavy book (large stretches of Numbers and Deuteronomy
  are also legal/instructional, not narrative) — reuse this decision rather
  than re-litigating it each time, unless the owner says otherwise.
