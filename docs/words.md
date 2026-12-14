# Words: one model for what a learner knows

Status: design, for review. Applies to KelmaSync, the Immersion API, the kelmaimmersion.com
panel, the Immersion app, the Kelma Language Learning Extension and Kelma Review (its Words
view).

## Why

Today a learner's words live apart from the cards they describe, in the Immersion API's own
store, one entry per written form:

```
"häusern": { learnStatus, formOf: "haus", cardId, ankiState, ankiIvl, ankiSyncedAt, meaning, linkedManually, linkedDeck }
```

That shape causes most of the trouble with words:

- **Copied card state.** `ankiState`/`ankiIvl` are copies of the card's state, refreshed now
  and then from KelmaSync, so a word's colour lags behind its reviews.
- **A copied collection.** The linker searches a second copy of every card's text (the card
  mirror) with its own sync jobs, size cap and deck exclusions, though KelmaSync holds the
  cards.
- **Forms as one flat pointer.** A form has one `formOf` and one `cardId`. A word can't
  belong to two cards; linking with forms copies the card into every form; marking a form by
  hand cuts it off from its word; relinking can turn a word into a form of its own form.
- **Forms generated per learner.** Auto Forms asks an AI model for "haus"'s forms again for
  every learner who saves it, and its answers aren't checked.
- **Two lemma counts.** A dictionary lemmatizer for six languages, `formOf` for the rest; they
  agree within 10–20%.
- **The same rules copied** byte for byte into four or five code bases (word keys, merging,
  new-lemma dots), held together by shared fixtures, and still drifting.
- **Arabic spellings.** Keys drop the short vowels, shadda and hamza seats, so كَتَبَ and كَتَّبَ,
  عِلْم and عَلَم, أَنْ and آن are one word everywhere, and an annotated card can't say which
  word it means.
- **Polling.** Screens learn of changes by reloading the whole list (every 5 minutes, on
  focus, through a browser storage signal).
- **Three models.** A Kelma account's word list; the extension without one reading words out
  of Kelma's note fields; Anki imports guessing words with AI.

## Principles

1. **Language data is global; a learner's data is theirs.** What a word's forms are is the
   same for everyone: it comes from the [Kelma lexicon](https://github.com/jdmc43/kelma-lexicon),
   versioned, open (CC BY-SA), never copied per learner. A learner stores only what is theirs:
   the words they marked, the notes that teach a word, their own meanings, their corrections.
2. **A learner's words live with their collection**, in KelmaSync. Every Kelma account already
   has a KelmaSync user, created on demand, free plans included.
3. **State is worked out, never copied.** A word's state comes from the live cards of the notes
   linked to it, and the learner's own mark when it is newer.
4. **One implementation of the rules**: one JavaScript package where state is worked out in
   JavaScript (the Immersion API, the extension without Kelma), and its Kotlin port in Kelma
   Review, both checked against one set of fixtures.
5. **Changes are pushed, not polled**: a snapshot and a cursor, then changes after the cursor.

## The lexicon

Per language, one gzipped JSON net (`kelma-lemma-net` v1): lemmas with their forms and
grammatical tags, frequent names, and the language's lookup rules. A dialect's net names its
base language (Darija → Modern Standard Arabic) and falls back on it with a measured factor.
Every lookup says how sure it is (0–1). Arabic-script nets keep one lemma per vowelled
headword (عَلِمَ, عَلَّمَ, عِلْم, عَلَم under the key علم), and `sameWord(a, b)` says whether two
spellings are one word (true, false, or "maybe" with a confidence).

### Lemma identity

A lemma's id is its language and its headword as the net writes it (Arabic script: vowelled),
with its part of speech only when two lemmas of the net share that headword:

```
de:Haus      ar:عَلَّمَ      ary:شْرَب      ar:أَنَّ:conj   ar:أَنَّ:verb
```

When a later lexicon version renames or merges a lemma, its release carries an alias table
(old id → new id); whoever works state out applies it when it loads the version.

A word the lexicon doesn't know becomes the learner's own lemma (`user:<language>:<word>`),
with forms they give it.

### Delivery

- Versioned files on a CDN (`…/kelma-lexicon@<version>/nets/<code>.json.gz`), 0.3–2.5 MB.
- Whoever works state out loads the nets it needs: the Immersion API in memory; the extension
  without Kelma and Kelma Review once per language, cached (they work offline with it).
- Each release of a client or server pins a lexicon version; the version is part of every
  snapshot, so a client knows when to fetch a newer one.

## The learner's data

Five tables, in KelmaSync (PostgreSQL), and in Kelma Review's database, synced like notes and
cards (`sync_*` rows and a local outbox). Every row belongs to a user and a language. A link to
a note that is deleted goes when the deletion is recorded.

| Table | Row | Meaning |
|---|---|---|
| `word_marks` | lemma id, state (`new`, `learning`, `known`, `ignored`), changed at | The learner said so (marked in the word panel, ignored). |
| `word_links` | lemma id, note guid, how (`card-maker`, `linker`, `import`, `auto`), linked at | This note teaches this word. Many to many: a word can have several notes, a note several words. A note, not a card: its reverse card is the same note. |
| `word_forms` | form, lemma id, `add` or `remove` | The learner's corrections to the lexicon: a form it lacks, a form that isn't this word's. |
| `user_lemmas` | lemma id, headword, part of speech, forms | Words the lexicon doesn't have. |
| `word_meanings` | lemma id, meaning, source (`you`, `kelma`) | The learner's meaning for a word (Auto Meaning writes `kelma`; theirs wins). |

Writes are operations with a client operation id (idempotent, as review operations are):
`mark`, `unmark`, `link`, `unlink`, `addForm`, `removeForm`, `addLemma`, `setMeaning`.

### Data and state: who works out what

KelmaSync stores and syncs data; it works nothing out. A word's state is worked out by
whoever uses the data, always with the same code (`@kelma/words`, below):

```
Kelma Review ─────────────────────────────▶ KelmaSync      (its synced copy; works state out itself, offline)
kelmaimmersion.com ┐
the Immersion app  ├──▶ Immersion API ────▶ KelmaSync      (the API works state out for all three)
the extension      ┘    (signed in to Kelma)
the extension, without Kelma ─────────────▶ its own store, and cards from KelmaSync, KelmaConnect
                                            or AnkiConnect (works state out itself)
```

**KelmaSync returns data only.** `GET /words/data?language=…` returns, with a cursor:
marks, links, form corrections, the learner's own lemmas, meanings, and the schedule of every
card of a linked note (note guid, card id, phase, scheduled days, suspended, last review).
`GET /words/data/changes?language=…&since=<cursor>` returns the rows that changed since,
cards included when a review, suspension, deletion or move changed them (the projection
knows). `POST /words/ops` takes the operations above. No states, no lexicon.

**State, worked out from that data** (`@kelma/words`):

1. A card's stage is Kelma Review's: *Unreviewed* (no schedule), *In Review* (in its steps),
   *Memorizing* (in review, under 21 days apart), *Stable* (21 days or more). Suspended cards
   don't count.
2. A lemma's state is the furthest stage among the cards of its linked notes, unless the
   learner's mark is newer than those cards' last review (then the mark), or the mark is
   *ignored* (always the mark). No mark and no linked note: not the learner's word.
3. A written word takes the state of its lemma: the lexicon (and the learner's corrections)
   give its candidate lemmas; the learner's candidate wins (the one with a state); how sure
   that is comes with it (the lexicon's confidence: plain Arabic شرب can be شْرَب or شرّب).
4. A word whose lemma isn't the learner's gets the new-lemma dot.

**The Immersion API works state out for the Immersion apps,** so the web panel, the app and
the signed-in extension show exactly the same thing and carry no rules of their own. It keeps
each learner's data from KelmaSync (snapshot, then changes), loads the lexicon, and answers:

| Endpoint | Answer |
|---|---|
| `GET /words/states?language=…` | every lemma of the learner's with its state, and a cursor |
| `POST /words/resolve` (a subtitle file's id, a text, or lines) | each line's words (their spans), each word's candidate lemmas, the learner's, its state, how sure, and whether it gets a new-lemma dot |
| `GET /words/states/changes?since=…` | lemma states that changed (a review, a mark, a link), from KelmaSync's data changes |
| `GET /words/explain?language=…&word=…` | why a word has its state: its lemma, its mark, its notes and their cards |
| `POST /words/ops` | passed to KelmaSync; the answer carries the lemmas' new states |

The apps render: a word's lemma (from `resolve`) looks up that lemma's state (from `states`),
and a change only updates the state map. When the learner acts (marks a word, accepts a card),
the app sets that lemma's state at once and the answer confirms it. The Immersion app keeps the
last `resolve` and `states` for a video, so it shows colours offline and queues operations.

## The rules package

`@kelma/words` (JavaScript, Apache 2.0, with the lexicon's loader):

- word keys (as today), Arabic spelling comparison and `sameWord`;
- the lexicon loader: `lookup`, `formsOf`, `lemmaOf`, `isName`, dialect fallback;
- a line's words: splitting subtitle text into words (Arabic clitics, Romanian hyphens,
  Chinese and Japanese segmentation later), each with its candidate lemmas;
- a word's state from the learner's data (the rules above);
- the new-lemma dots (a word whose lemma isn't the learner's).

It runs in the Immersion API and the extension without Kelma, and, ported to Kotlin, in Kelma
Review: the places that work state out. The Immersion apps carry none of it; the copied files
(word keys, new-lemma keys, known-word merging) leave them. Fixtures shared with the Kotlin
port keep the two the same.

## Who does what

| | Data | Works out state | Shows |
|---|---|---|---|
| **KelmaSync** | owns the tables and the cards; serves data and changes; searches notes for the linker (its own SQL; the card mirror goes away) | — | — |
| **Immersion API** | keeps each learner's data from KelmaSync; Card Maker creates the note and its link in one step; Auto Meaning | for kelmaimmersion.com, the Immersion app and the signed-in extension (`@kelma/words`, the lexicon) | — |
| **kelmaimmersion.com, the Immersion app, the extension signed in to Kelma** | — | — | `resolve` + `states` from the API; operations through it |
| **The extension without Kelma** | its own store (the same tables); card schedules from a KelmaSync server, KelmaConnect (Kelma Review on the computer) or AnkiConnect (Anki) | itself (`@kelma/words`) | the same views |
| **Kelma Review** | its synced tables; operations through its outbox | itself, offline (Kotlin port) | the Words view (below) |
| **KelmaConnect** | serves Kelma Review's word tables and the same operations | — | — |

What goes away: per-word copies of card state and its refresh, the card mirror and its jobs,
per-learner Auto Forms, AI word guessing for imported decks (links from the lexicon instead;
AI only for what it doesn't know), the copied rule files, list polling.

## Moving existing data

For each learner and language, from the current store:

| Current entry | Becomes |
|---|---|
| a word with a real card | a `word_links` row: its lemma (lexicon), the card's note |
| a word marked without a card (`manual`) | a `word_marks` row |
| `ignore` | a `word_marks` row, `ignored` |
| a form linked by the learner (`linkedManually`) that the lexicon gives another lemma | a `word_forms` correction |
| a form added by Auto Forms | nothing: the lexicon has it (or, if it doesn't, a `word_forms` row marked `kelma`) |
| a word the lexicon doesn't know | a `user_lemmas` row |
| `meaning` | a `word_meanings` row |

The move runs per account and can run again (operations are idempotent). Until every client
has switched, the Immersion API keeps its current word endpoints, answered from the new tables
(the old per-form shape built from snapshot + lexicon), so older app versions keep working.

## Order of work

Each step ships on rolling first and is checked there before production.

1. **`@kelma/words` and the lexicon loader**, with fixtures. Nothing changes for learners.
2. **KelmaSync**: the tables (one migration), operations, data and changes (cards of linked
   notes included), note search. Tested against a copy of a real collection.
3. **The Immersion API**: the learner's data from KelmaSync, states, `resolve`, changes,
   `explain`; the migration tool; its current word endpoints answered from the new model.
4. **Clients**: kelmaimmersion.com and the extension, then the Immersion app (store release).
5. **Kelma Review**: the word tables and their sync, the Kotlin port, the Words view, links
   from Browse and the editor; KelmaConnect's words endpoints (store release).
6. **Removal**: the old store's writes, the card mirror, state refresh, Auto Forms, polling.

## Kelma Review: the Words view

Kelma Review gains a **Words** view: on desktop a tab between Browse and Options; on phones an
item under Stats in the Decks screen's menu (the bottom bar keeps its five tabs). Mockups:
[desktop](words/words-desktop-classic.jpg) ([Olive](words/words-desktop-olive.jpg)),
[phone](words/words-phones-classic.jpg) ([Olive](words/words-phones-olive.jpg)).

- **A language at a time** (the languages set on the decks): the words with the four-stage bar
  (*Unreviewed*, *In Review*, *Memorizing*, *Stable*: the deck colours), and **coverage**: how
  much of the language's everyday speech the learner's words make up, from the lexicon's
  subtitle frequencies ("You know 89% of the words in everyday German speech · 116 more common
  words and it's 90%").
- **Search by any form** ("Häusern" finds Haus; plain شرب finds شْرَب and شرّب); filters by stage,
  marked, ignored, without a card; sorted by how common (with the rank: "#156"), recent, stage,
  A–Z; **next to learn**: the most common words the learner doesn't have, with Make a card.
- **A word**: headword (German with its article, Arabic vowelled, Darija also in Latin script),
  part of speech, meaning (editable), pronunciation, rank; why it has its state (its mark, or
  its notes with each card's stage and due date); its forms as a table (cases × number, tenses
  × persons); related words (diminutives, phrases: words of their own); for Arabic script, the
  words its plain spelling can also be; Mark, Link a card, Make a card.
- **Elsewhere**: a card's word as a chip after answering it; "Teaches: Haus" on a note in
  Browse and the editor (the linker); words over time, the estimated level and coverage in
  Stats.
- **Plain Anki decks**: an imported deck's notes are linked to their words from their fronts
  with the lexicon (`auto` links), and the learner checks the ones it isn't sure about.

Kelma Review syncs the word tables, loads the nets of its deck languages, and works states out
with the Kotlin port of `@kelma/words`, offline.

## Open question

**Do links also travel with a note when it leaves Kelma?** As designed, links live in the
tables only: exporting a deck to Anki or AnkiWeb drops which word each note teaches (Kelma
can work it out again from the note's word field and the lexicon when the deck comes back).
The alternative writes the lemma id into a hidden field of Kelma's note types as well, so it
survives an export, at the cost of a note change (and a sync) whenever a link changes.
