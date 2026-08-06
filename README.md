# Deutsch üben

A small, offline-first set of interactive German practice pages. No build step, no dependencies, no server — just HTML files you open in a browser. A landing page lets you pick a CEFR level (A1–B2) and a chapter; each chapter is one self-contained page that drills the same material seven different ways.

The two syllabus chapters are compiled from official Goethe-Institut sources: A1 from *Prüfungsziele · Testbeschreibung* for Start Deutsch 1 (4th edition, 2022), A2 from the *Modellsatz Erwachsene* and the official A2 word list. The practice chapters draw on *Easy German*: chapter 01 from episode 253 (the alphabet guide), chapter 02 from the street interviews in episodes 258 and 76 — auto-transcript spelling errors corrected throughout so you don't drill mistakes.

---

## Files

```
deutsch/
├── index.html                        # ← START HERE. Level picker + chapter lists
├── deutsch-00-a1-pruefung.html       # A1 · Lektion 00 — The official A1 exam syllabus
├── deutsch-01-alphabet.html          # A1 · Lektion 01 — Letters, sounds and spelling
├── deutsch-02-sich-vorstellen.html   # A1 · Lektion 02 — Introducing yourself
├── deutsch-03-personalpronomen.html  # A1 · Lektion 03 — Personal pronouns
├── deutsch-00-a2-pruefung.html       # A2 · Lektion 00 — The official A2 exam syllabus
└── README.md                         # This file
```

Everything must sit in **one folder**. The links between pages are relative.

## What's in chapter A1·00 — Die A1-Prüfung

Not a practice chapter — a reference one. It's the Goethe-Institut's own examiner handbook, reorganised into something you can actually navigate, and it drives what every later chapter needs to cover.

| Tab | |
|---|---|
| Überblick | Format, the 100-point split, grade bands, and six rules that catch candidates out |
| Die vier Module | All 11 exam parts across Hören, Lesen, Schreiben and Sprechen, with task type, timing, points and marking rubric for each |
| Themen | The complete official inventories — 10 topic areas with 48 subtopics, 5 groups of speech acts, 7 groups of notions, 3 of strategies, and the text types that appear |
| Grammatik | The structural repertoire the tasks require, plus all 13 Wortgruppen from the word list |
| Kann-Check | The whole A1 syllabus as a tickable checklist — 220 items in 4 sections |
| Prüfungstag | The speaking exam scripted line by line — what the examiner actually says, and what you say back |

### The Kann-Check

This is the interactive tab and the one that doubles as a study plan. 220 items across four sections:

| Section | Items | What it covers |
|---|---|---|
| 🎯 Fertigkeiten | 30 | The official CEFR can-do statements — the actual marking criteria |
| 🔤 Grammatik | 105 | Every structure A1 needs, in 15 groups from pronunciation to connectors |
| 📚 Wortschatz & Themen | 68 | The 10 official topic areas plus the fields that have vocabulary in the word list but no area of their own (body/health, city/directions, celebrations) |
| 📝 Prüfungsformat | 17 | All 11 exam parts — have I actually practised each task type? |

Filter to one section, or use **Nur offene zeigen** to hide what's done so the list shrinks as you work. Items that a built chapter already covers carry an **L01 / L02** pill that links straight to it — currently 66 of the 220, so the checklist also shows how much of the course still needs writing.

**Progress resets on reload.** To make it stick, add this to the checklist logic in `deutsch-00-a1-pruefung.html` — find `chkStandZeigen()` and `const chkStand = {}`:

```javascript
// after building chkStand, restore:
try { Object.assign(chkStand, JSON.parse(localStorage.getItem("a1check") || "{}")); } catch(e) {}
// at the end of chkStandZeigen(), save:
try { localStorage.setItem("a1check", JSON.stringify(chkStand)); } catch(e) {}
```

The `try/catch` matters: browser storage throws when a page is opened in a sandboxed frame, and without it the whole tab would break.

## What's in chapter A1·01 — Das Alphabet

Pronunciation needs a different shape from question-and-answer, so this chapter has six tabs instead of seven. **Lernen** opens with a tappable board of all 32 letters and combinations — each speaks its German name and lists example words — followed by the ten rules. **Buchstabieren** replaces plain translation: a word is spelled out to you in German letter names (*Ess · Tay · Err · Ah · ß · Ay*) and you write it down, which is the actual skill you need when giving your name over the phone.

| | |
|---|---|
| Letter board | 32 tiles incl. ch, sch, ä ö ü and ß |
| Teaching cards | 10 rules, 20 notes, 117 example words |
| Flashcards | 119 across three decks (Buchstaben · Regeln · Beispiele) |
| Quiz | 24 items |
| Drills | 5 rounds, 88 items |
| Spelling | 18 words |

Every example word is its own row with its own 🔊 button, its meaning directly underneath, and the sound it demonstrates (*long a*, *b → p*, *front ch*) as a separate tag — so you can play `Vater` and `Bahn` independently, and the meaning is never displaced by a phonetic note.

## What's in chapter A1·02 — Sich vorstellen

| | |
|---|---|
| Teaching cards | 20 questions, 87 sample answers, 26 grammar notes |
| Flashcards | 105 across four decks (Fragen · Sie-Form · Antworten · Wortschatz) |
| Quiz | 28 gap-fills, each with an explanation |
| Drills | 4 rounds, 60 items |
| Typing | 30 translations |
| Steckbrief | 14 fields feeding a generated self-introduction |

## The two syllabus chapters

`deutsch-00-a1-pruefung.html` and `deutsch-00-a2-pruefung.html` are reference chapters rather than practice ones, and they share a codebase: the same six tabs, the same rendering logic, the same checklist engine. Only the data differs.

**Both are bilingual.** A `DE / EN` toggle in the header switches every string on the page — headings, module descriptions, marking rules, grammar labels, the examiner script and all checklist items. Nothing is left in German except the German itself: example words, exam vocabulary and the examiner's actual lines stay as they are, because that's the point of them.

| | A1 · Start Deutsch 1 | A2 · Goethe-Zertifikat A2 |
|---|---|---|
| Duration | ~80 min | ~105 min |
| Exam parts | 11 | 13 |
| Topic areas | 10 official | 12 derived |
| Grammar groups | 7 | 8 |
| Word groups | 13 | 17 |
| Checklist items | 220 | 156 |
| Oral | group of up to 4 | pair |
| Passing | 60/100 | 60/100 **plus** 45/75 written and 15/25 oral |

The A2 page has one section A1 doesn't: **Was sich gegenüber A1 ändert** — an eight-row before/after table, because A2 is not simply a bigger A1.

### How the bilingual data works

Translatable strings are `["Deutsch", "English"]` pairs, and `t()` picks the side:

```javascript
{k:["Voller Name","Full name"], v:["Goethe-Zertifikat A2","Goethe-Zertifikat A2"]}
```

Static text in the HTML uses a `data-bi` attribute with the two versions separated by `||`:

```html
<h2 data-bi="Eckdaten||Key facts">Eckdaten</h2>
```

`spracheUmschalten()` swaps both and re-renders. Adding a language means adding a third slot to the pairs and a third button — the engine doesn't care how many there are.

## What's in chapter A1·03 — Personalpronomen

A grammar chapter, so the tab set changes again. Two mechanics are specific to it: a **pronoun palette** of the eight writable forms that you tap instead of typing, and a **dialogue** where gaps are solved in order because the referent shifts from line to line.

| | |
|---|---|
| Pronoun table | 3 persons × 2 numbers, 9 clickable entries, each with usage note, verb forms and 4 examples |
| Teaching cards | 8 rules, 19 notes |
| Flashcards | 55 across three decks (Pronomen · Verbformen · Sätze) |
| Lücken | 30 gap-fills, answered from the 8-form palette |
| Ersetzen | 24 noun→pronoun items, three options only |
| Drills | 4 rounds, 67 items |
| Dialoge | 2 conversations, 21 gaps |
| sie oder Sie? | 12 disambiguation items |

**On the palette having eight buttons, not nine.** German has nine pronoun *meanings* but only eight written *forms*, because `sie` covers both *she* and *they*. So the palette offers `ich du er sie es wir ihr Sie` — and choosing between `sie` and `Sie` is a meaning decision, not a spelling one, which is exactly the skill being drilled.

**One implementation note worth carrying to future chapters.** Never let two DOM keys differ only by case. `sie` and `Sie` as `data-` values look fine but CSS attribute selectors don't reliably match values case-sensitively, so `[data-p="Sie"]` can pick up the `sie` button. The palettes address their buttons by **index** into `PALETTE` instead, and the pronoun table uses distinct keys (`sie3s`, `sie3p`, `hoefl`) rather than relying on capitalisation.

**Exercise sentences are written fresh**, not transcribed from any workbook. The paradigm table itself follows the standard presentation, which is common to every German course.

## Running it

No build, no install. Either:

```bash
# Just open it
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux

# Or serve it locally (needed if your browser blocks local file navigation)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Works fully offline. The only network request is to Google Fonts; without it the page falls back to system fonts and still works.

---

## How it's organised

```
index.html
  └── STUFEN[]              4 levels: A1, A2, B1, B2
        └── lektionen[]     chapters within a level
              └── datei     → the chapter's own HTML file
```

A chapter is either **ready** (`fertig: true`, renders as a link) or a **placeholder** (`fertig: false`, renders greyed out as "Bald"). Levels are deep-linkable: `index.html#a1`, `#a2`, `#b1`, `#b2`. Browser back/forward works.

Currently **5 of 35** chapters are built. The other 30 are placeholders with a realistic CEFR curriculum already named, so the shape of the course is visible from day one.

---

## Adding a new chapter

**1. Create the page.** Easiest path: copy `deutsch-02-sich-vorstellen.html`, rename it, and replace the data arrays inside (see *Lesson data model* below). The layout, styling and all seven practice modes come along for free.

Naming convention: `deutsch-<nr>-<slug>.html` — e.g. `deutsch-03-zahlen.html`.

**2. Register it in `index.html`.** Find the `STUFEN` array (near the top of the `<script>`, marked `KURSPLAN`) and either flip an existing placeholder or add a line:

```javascript
{ nr:"03", titel:"Zahlen und Uhrzeit", en:"Numbers and time",
  datei:"deutsch-03-zahlen.html", fertig:true }
```

| Field | Purpose |
|---|---|
| `nr` | The number shown in the badge. A string, so `"01"` keeps its leading zero |
| `titel` | German title — the main line on the card |
| `en` | English gloss — the small line underneath |
| `datei` | Filename to link to. Only needed when `fertig: true` |
| `fertig` | `true` → clickable link · `false` → greyed-out "Bald" card |

That's it. The card picks up the level's accent colour, the "x fertig" count updates, and the progress meter fills one more segment automatically.

### Adding a whole level

Add an object to `STUFEN`. `id` must be URL-safe (it becomes the hash), and `farbe` should point at a CSS variable defined in `:root`:

```javascript
{
  id:"c1", code:"C1", name:"Fortgeschritten", en:"Advanced",
  farbe:"var(--c1)",                    // add --c1:#F0857D; to :root first
  text:"One or two sentences describing the level.",
  lektionen:[ /* … */ ]
}
```

C1 and C2 currently appear as dimmed tiles on the level rail. Once you add them to `STUFEN` they become live automatically — delete the hardcoded `['C1','C2']` line in the rail-building code.

---

## Lesson data model

Everything in a chapter page is driven by seven arrays at the top of its `<script>`. Change the data, and all seven practice modes update together — you never touch the rendering code.

### `FRAGEN` — the Lernen tab

Numbered teaching cards: a question, real answers, and one grammar rule.

```javascript
{
  n:"01",
  de:"Wie heißt du?",
  en:"What's your name?",
  alt:"Wie ist dein Name?",              // optional — an alternative wording of the question
  antworten:[
    {de:"Ich heiße Sorusch.", en:"My name is Sorusch."}
  ],
  regeln:[                               // one or more; each renders as its own blue box
    { kopf:"Drei Wege, dasselbe zu sagen",  // small caps heading
      html:"Free HTML. Use <code>…</code> for forms and <b>…</b> for the bit that matters." }
  ]
}
```

`regeln` is an array, so a card can carry two teaching points without becoming one wall of text — card 04 of chapter 02 uses this for *woher vs. wo* and then *wohnen vs. leben*.

### `beispiele` — example words (chapter 00)

Chapter 01's teaching cards carry example words instead of sample answers. One word per entry, always:

```javascript
{ de:"Vater", en:"father", tag:"long a" }   // tag is optional
```

`de` is a **single word** — never two joined by `·` or `→`, so each row gets its own play button that speaks exactly what's shown. `en` is the word's **meaning**. Anything about how it sounds goes in `tag`, which renders as a small chip to the right.

### `PHRASEN` — the Karten and Zuordnen tabs

The flashcard deck. Also the source pool for the matching game (which uses everything except `Wortschatz`).

```javascript
{ de:"Ich komme aus den USA.", en:"I'm from the USA.",
  kat:"Antworten",                       // Fragen | Sie-Form | Antworten | Wortschatz
  note:"aus den USA — plural, dative" }  // optional footnote on the card back
```

`kat` values become the filter chips automatically — invent a new one and a new chip appears.

### `QUIZ` — the Quiz tab

Gap-fill. The sentence is split around the gap; the first option in `opts` isn't necessarily the answer, `a` is its index, and the options are shuffled on every render.

```javascript
{ vor:"Ich komme aus ", nach:" USA.",
  en:"I'm from the USA.",
  opts:["den","der","dem","—"], a:0,
  erklaer:"<b>die USA</b> is plural, and <b>aus</b> takes dative → <code>aus den USA</code>." }
```

### `DRILLS` — the Drill tab

Quick-fire rounds. `items` is `[sentence, indexOfCorrectOption]`. Use `___` in the sentence to mark the gap — it gets highlighted.

```javascript
{ titel:"kein oder nicht?",                    // becomes the picker chip
  hilf:"Negating a noun, or something else?",  // subtitle under the question
  opts:["kein-","nicht"],
  items:[ ["Ich habe ___ Kinder.",0], ["Ich bin ___ verheiratet.",1] ] }
```

Add a fourth drill and its chip appears by itself. Two to four options work well; more than that and the buttons get cramped.

### `TIPPEN` — the Tippen tab

Translation practice. Matching is forgiving: case, punctuation and umlaut spelling are all normalised (`ue` = `ü`, `ss` = `ß`), and anything within two characters of a correct answer counts as a near-miss and shows the proper spelling.

```javascript
{ en:"I like cooking.", de:"Ich koche gern.",
  alt:["Ich koche gerne."],       // other accepted answers
  hilf:"use gern" }               // optional nudge shown above the input
```

### `SB_FELDER` — the Steckbrief tab

The fields in the profile sheet. `k` is the internal key, `wert` is the pre-filled value.

```javascript
{ k:"beruf", label:"Beruf", wert:"IT-Berater" }
```

Currently 14 fields, from name through to languages.

The sentences are assembled in `sbSaetze()`. If you add a field, add a line there too — each clause is skipped when its field is empty, so partly-filled sheets still read correctly.

### `LAND_ARTIKEL` — country articles

Countries that need an article after *aus*. Keys are lowercase; anything not listed is used bare (`aus Indien`).

```javascript
{ "türkei":"der Türkei", "usa":"den USA", "iran":"dem Iran" }
```

---

## Practice modes

Each chapter page has the same seven tabs:

| | Tab | What it does |
|---|---|---|
| 📖 | **Lernen** | Numbered teaching cards with real answers and grammar notes |
| 🃏 | **Karten** | Flip cards, filterable by category, DE→EN / EN→DE / mixed, self-graded |
| ✏️ | **Quiz** | Multiple-choice gap-fill with an explanation after every answer |
| ⚡ | **Drill** | Quick-fire rounds with streak tracking |
| ⌨️ | **Tippen** | Type the German, with forgiving spell-checking |
| 🔗 | **Zuordnen** | Match German to English, five pairs per round |
| 🪪 | **Steckbrief** | Fill in a profile sheet; it writes your own introduction |

**Keyboard shortcuts** (Karten tab): <kbd>Space</kbd> flip · <kbd>1</kbd> again · <kbd>2</kbd> got it. <kbd>Enter</kbd> submits in the Tippen tab.

## Using your own recordings

Every 🔊 on the site looks for a recording first and only falls back to the browser voice if there isn't one. So you can record five clips or five hundred — nothing breaks either way.

**1. Make a folder** called `audio/` next to the HTML files.

**2. Name each file after its text.** The rule (`slug()` in the page): lowercase, umlauts spelled out, everything else becomes a hyphen.

| Spoken text | Filename |
|---|---|
| `Ah` | `ah.mp3` |
| `Wie heißt du?` | `wie-heisst-du.mp3` |
| `Ich komme aus Indien.` | `ich-komme-aus-indien.mp3` |
| `der Fuß` | `der-fuss.mp3` |

**3. Get the full list.** Open a chapter, open the browser console and run:

```javascript
audioListe()        // prints every recordable line with its filename
audioListe(true)    // downloads the same thing as aufnahmeliste.txt
```

It also warns you if two different texts would land on the same filename, and prints a ready-made array for step 5.

**4. Record and drop the files in.** No code change needed — refresh and they play.

### What to record first

478 files would cover both chapters completely, but the value is very unevenly distributed:

| Priority | What | Files |
|---|---|---|
| 1 | The 30 letter names (`ah`, `beh`, `zeh` …) | **30** |
| 2 | Alphabet example words (Vater, Bahn, Apfel …) | ~120 |
| 3 | Chapter 02 questions and answers | ~100 |
| 4 | Everything else — vocabulary, drill items | the rest |

Those first 30 are worth doing on their own: they also cover the **Buchstabieren** tab, which spells words out letter by letter from the same clips, and the **🔊 Das ganze Alphabet** button, which plays them in sequence. Thirty recordings, three features.

### Settings

All on the `AUDIO` object, editable live from the console:

```javascript
AUDIO.an = false                  // ignore recordings, always use the browser voice
AUDIO.ordner = "meine-audios/"    // different folder
AUDIO.endung = ".m4a"             // different format
AUDIO.pause = 150                 // ms between letters when spelling
AUDIO.dateien = ["ah","beh"]      // only these exist — stops 404s for the rest
```

By default the page tries every file and remembers which are missing, so a missing recording costs one failed request per session. Once you've finished a batch, paste the array `audioListe()` prints into `AUDIO.dateien` and there'll be no failed requests at all.

### Two things worth knowing

**The Steckbrief can't be pre-recorded.** It builds sentences from whatever you type, so it will always use the browser voice. That's also why the fallback has to stay.

**Some files are shared, deliberately.** `ei` and `Ei` sound identical, so they use one recording. Likewise the drill sentences with a gap — `Ich bin ___ verheiratet.` — share a file with the complete sentence, which is better audio than reading the underscores aloud.

### Format

MP3, mono, 44.1 kHz is the safest choice and plays everywhere. Trim the silence at both ends tightly — with 30 letters playing in sequence, a third of a second of leading silence each turns into ten seconds of dead air.

**Audio** — where no recording exists, the 🔊 buttons use the browser's built-in speech synthesis with a German voice. Two separate maps drive the alphabet chapter: `BUCHSTABEN_NAMEN` is what you *see* on a tile, transcribed for an English speaker (`bay`, `tsay`, `fow`), while `SPRECH` is what gets *spoken*, written in German orthography (`Beh`, `Zeh`, `Vau`). They must stay separate — a German voice reads "Bay" as /bai/, and handing it a bare capital letter makes many voices announce "Großbuchstabe A" before the sound. Never pass a single character to `sprich()`. Chrome and Edge have the best German voices; Safari and Firefox work but sound flatter. If no German voice is installed the buttons do nothing, which harms nothing else.

---

## Design tokens

Both pages share one palette, defined in `:root`. Reuse these in any new chapter page so everything stays consistent.

| Token | Value | Used for |
|---|---|---|
| `--beton` | `#0E1116` | Page background |
| `--karte` / `--karte-2` / `--karte-3` | `#171B22` / `#1E232C` / `#252B35` | Card, raised, hover surfaces |
| `--tinte` / `-2` / `-3` | `#E9E7E0` / `#A4AAB7` / `#767D8B` | Text: primary, secondary, muted |
| `--linie` / `--linie-2` | translucent blue-white | Borders, dividers |
| `--gelb` | `#FFC94A` | Primary accent |
| `--gruen` / `--rot` | `#4FD08C` / `#FF6E60` | Correct / incorrect |
| `--stahl` | `#7FB4EA` | Grammar-note boxes |
| `--a1` `--a2` `--b1` `--b2` | amber / green / blue / violet | Per-level accents |
| `--r` / `--r-gross` | `10px` / `18px` | Corner radii |

Type: **Archivo Black** for display, **IBM Plex Sans** for body, **IBM Plex Mono** for labels and counters.

The theme is dark-only by design. Text sits at a warm off-white rather than pure white, which is easier on the eyes over a long session.

---

## Deploying

Static files, so anywhere works:

- **GitHub Pages** — push the folder to a repo, then Settings → Pages → source: main branch. `index.html` is picked up automatically.
- **Netlify / Vercel** — drag the folder onto the dashboard.
- **A USB stick or your phone** — it genuinely does work offline; copy the folder across and open `index.html`.

## Notes and limitations

- **No progress is saved.** The XP counter and streaks reset on reload. This is deliberate — browser storage isn't available in every context these pages get opened in. If you want persistence, `localStorage` is the natural place, in `punkte()` in the lesson page.
- **Umlauts** — the Tippen tab has an on-screen keypad (ä ö ü ß) so you don't need a German keyboard layout.
- **Mobile** — both pages are responsive; the tab bar scrolls horizontally and the Steckbrief stacks to one column.
- **Reduced motion** — animations are disabled for anyone with the OS setting on.
