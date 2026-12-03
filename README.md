# Sloka Words

A macOS flashcard app for learning the Sanskrit words in stotras. Each card shows a word in
Telugu script, Hindi (Devanagari) script and IAST. Its back gives the Telugu meaning, the
English meaning and the verses it appears in.

The deck covers:

| Source | Groups | Words |
| --- | --- | --- |
| Bhagavad Gita | Chapters 0–18 (0 = Gītā Dhyānam) | 4,073 |
| Vishnu Sahasranamam | Pūrva-bhāga, Stotram (the thousand names), Uttara-bhāga | 1,309 |
| Mukundamala | Dhyāna śloka, Stotram (verses 1–40) | 570 |
| Narayaneeyam | Daśakas 1–100 (word lists so far for daśakas 1–70) | 7,039 |
| Bhaja Govindam | Refrain, Dvādaśa-mañjarikā, Caturdaśa-mañjarikā, concluding verses | 178 |

That is 12,050 unique cards. Each word appears once, however many chapters or verses it
occurs in, and its card lists all of those verses. Spelling variants such as `vedavid` and
`veda-vit` are merged. Phrases that only add a particle (`drupadaḥ ca`) are merged into
the word. A phrase whose words all have cards of their own (`mām eva`) is dropped, unless it is an idiom
listed in `KEEP_PHRASES` in `tools/build_deck.py` (`dine dine`, `mā sma gāḥ`, `na cirāt`).

4,213 cards have a Telugu meaning so far, including all but 26 of the 570 Mukundamala words and all but 5 of the 178 Bhaja Govindam words. The rest show the English meaning, and the words
still needing a Telugu meaning are listed in `missing_te.json`.

The words come from the `Words:` lists in the
[bhakti](https://github.com/venkatacrc) stotra pages (`BhagavadGita/*.html`,
`Vishnu/vishnu_sahasranamam.html`, `Vishnu/mukundamala.html`, `Narayaneeyam/dashaka_*.html`, …).
A source marked `"words_optional": true` in `sources.json` may have pages without `Words:` lists
(the Narayaneeyam daśakas whose meanings aren't written yet); their verses still become verse cards.

## Build and run

Requires macOS 14 or later and the Xcode Command Line Tools (`xcode-select --install`).

```sh
./scripts/build_app.sh
open build/SlokaWords.app
```

For development you can also run `swift run --package-path app`.

## Using the app

- **Main script** (the toolbar's script menu, or View → Main Script, ⌥⌘1–3; on the web, in the
  ☰ menu): choose తెలుగు, देवनागरी or English (IAST). That script is shown first on word and
  verse cards, in a bigger font, with the other two smaller below it.
- **Words / Verses / Grammar** (top left of the toolbar): practice single words, whole verses,
  or grammar lessons. There are 1,999 verse cards: 1,036 from the Narayaneeyam
  (720 of them, daśakas 1–70, with meanings), 710 from the Gita, 181 from the Vishnu Sahasranamam,
  41 from Mukundamala and 31 from Bhaja Govindam. Gita verses show who is speaking (*arjuna uvāca*,
  *śrī-bhagavān uvāca*, …) above the verse in each script, on the card; printouts show it only
  where the speaker changes.
  - There are 417 grammar cards from the *Sanskrit via Telugu* primer
    (`Study/sanskrit_via_telugu_starter.html`), one set for each of its 25 lessons:
    pronouns, cases, sandhi, samāsa, verb forms, particles, numbers, stotra formulas, metre,
    everyday sentences, dialogues and the cognate glossary. Each table row is a card. Its
    front is the row's first column (a case name, a sandhi rule, a Sanskrit sentence or
    word), and its back is the rest of the row under its column headings. Drills and dialogue
    lines go from Sanskrit to Telugu. Devanagari always comes with a Telugu-script reading,
    and **Lesson** opens the full lesson on the bhakti site.
  - A verse card shows only the first line. Recite the rest, then press **Space** to check
    against the full verse in Telugu, Hindi (Devanagari) and IAST. The back also shows the
    Telugu meaning (where available), the English meaning and the word-by-word meanings.
  - **A** (or the **పద విశ్లేషణ · Kāraka graph** button on a Gita verse) opens the word
    analysis, in Telugu or Devanagari script. It has four views:
    - *పదచ్ఛేదం*: the words in verse order and how each sandhi splits.
    - *అన్వయం*: the words in prose order, with Telugu and English meanings.
    - *పద పరిచయం*: each word's stem or root, gender, case, number, tense and compound type,
      and how it relates to the other words.
    - *కారక చిత్రం*: a kāraka tree for each sentence. Click a word to see its meaning and
      relation.

    The analysis comes from [Samsaadhanii](https://github.com/samsaadhanii/ereaders)
    (University of Hyderabad). It has no licence, so it is not copied into this repo or the
    bhakti site. Each verse is downloaded from Samsaadhanii's GitHub the first time you open
    it, then kept on the device. **Save the whole Gītā for offline** downloads all 675 files
    (about 4 MB). The app itself carries only a 41 KB index (`gita_analysis.json`), made by
    `python3 tools/gita_analysis_index.py`. Gita 7.30 has no analysis in Samsaadhanii.

    Vishnu Sahasranamam verses have the same views. Samsaadhanii has no analysis of the
    Sahasranamam, so this one is a draft made for this app in the same format, one file per
    verse in `analysis/vs/`. It may contain mistakes; fix a verse by editing its file. The
    names are modelled as "(सः) … (अस्ति)", "He is …", so their graph is a fan of names; the
    compounds and roots in *పద పరిచయం* are the useful part. It is bundled with the app and works
    offline. After editing, run `python3 tools/vs_analysis.py`, which checks every file
    (including that the words rebuild the verse text) and writes `vs_analysis.json`.
  - **E** opens the verse editor. Rewrite the lines the way the verse is chanted, one line
    per row, and press **Save**. The edit is used straight away, and the card is labelled
    *Edited*. **Remove my edit** goes back to the deck text.
- **Learn / Test** (toolbar):
  - *Learn* shows every card in full: the whole verse or word with all its meanings. Step
    through with **← / →**, and mark cards with **K** (known) or **R** (review).
  - *Test* hides the answer. Recall it, press **Space** to reveal, then **G** (got it) or
    **M** (missed it). The header keeps the score. Cards you get are marked known, and missed
    ones are marked for review. At the end you see your score and can retest just the
    missed cards.
- **Print** (⌘P, or the printer button in the toolbar): prints the verses in the chapters and
  sections ticked in the sidebar, or saves them as a PDF. Choose which scripts and meanings to
  include, and optionally only the verses marked for review. Your verse edits are used.
  Pages are A4. Each verse has an empty line above and below it for handwritten corrections,
  its number in the left margin, and small run-in meanings. A verse is never split across
  pages. Gita chapters open with *अथ प्रथमोऽध्यायः* and close with *इति
  श्रीमद्भगवद्गीतासूपनिषत्सु … नाम प्रथमोऽध्यायः* (in Telugu as well when Telugu is printed).
  Each script has its own **Word-separated** option under it. It prints each word apart, so
  the Devanagari top line breaks between words, and keeps the chanted sound: a consonant
  joined to the next word keeps its virama (*विष्णुर् वषट्कारो*, *वह्निर् अनिलो*). Long
  compounds are split into their members (*भूत भव्य भवत् प्रभुः*). Vowel sandhi (*भूतात्मा*)
  stays joined. These added breaks print as a small gap; the verse's own spaces print wide.
  The split lines are made by `python3 tools/verse_split.py` (run by `build_deck.py` too),
  from the IAST line's word breaks and the word-by-word meanings. A verse edited but not yet
  pushed prints as written.
- **Word-separated Devanagari on the cards:** **View → Word-separated Devanagari** (⌥⌘4) or
  the script menu in the toolbar on the Mac, or the checkbox under **Main script** in the web
  app's menu, shows the verse cards' Devanagari lines split the same way.
- **Sidebar:** tick the chapters or sections to practice. Each source has **Select all** and
  **Clear**, and the card count updates as you change selections. Your choices are saved.
- **← / →:** previous / next card (in Test, → skips the card).
- **Toolbar:** choose *All cards*, *Not yet known* or *Review only*; turn **Shuffle** on or
  off; **Restart** from the first card.
- **File menu:**
  - **Import Deck…** (⌘O) loads a regenerated `words.json` without rebuilding the app.
  - **Reload Deck** (⇧⌘R) re-reads the deck.
  - **Use Built-in Deck** removes an imported deck.
  - **Export Verse Edits…** (⇧⌘E) writes your verse edits to a JSON file (see below).
  - **Reset Progress…** clears the known and review marks.

Progress is saved per word, so adding new stotras keeps your known and review marks.

## Phone and web app

`web/` holds an installable web app with the same cards. It has Words and Verses, Learn and
Test, chapter selection, verse editing, the Gita word analysis and Print / Save as PDF. It works on Android phones,
iPhones and desktop browsers, and keeps working offline once it's opened. It's served from the
bhakti GitHub Pages site at <https://venkatacrc.github.io/bhakti/flashcards/>.

To publish it, or to update it after changing the deck:

```sh
./scripts/publish_web.sh ~/code/bhakti   # copies web/ and words.json into bhakti/flashcards/
cd ~/code/bhakti && git add flashcards && git commit -m "Update flash cards" && git push
```

To install it on a Pixel, open the link in Chrome, then open the ⋮ menu and choose
**Add to Home screen** (or **Install app**). Swipe the card left or right to move between cards.
Tap it in Test mode to show the answer.

Progress and verse edits are saved on each device separately. To bring verse edits made on
the phone back to the repo, use **Export verse edits** in the ☰ menu. Copy the file to the Mac
and run `python3 tools/push_edits.py --repo ~/code/bhakti --edits ~/Downloads/verse_edits.json`.

## Keeping verse edits

The app stores verse edits in
`~/Library/Application Support/SlokaWords/verse_edits.json`.

### Pushing edits to the repos

**File → Push Verse Edits to Repos…** (⇧⌘P) sends your edits back to both repos:

- **bhakti:** the edited lines replace the Telugu, Devanagari and IAST lines of each verse in
  its HTML page. Each page keeps its own line-break style. On pages romanised in ITRANS
  (Bhaja Govindam), the IAST you typed is converted back to ITRANS.
- **sloka_words:** the edits are merged into `verse_edits.json`, and the deck is rebuilt.

First you get a confirmation sheet. It shows each changed line (before and after), the branch
and remote each repo pushes to, and an editable commit message. It also warns you if a page
it will commit already has other uncommitted changes. Only the files the push writes are
committed. After the push, the app loads the rebuilt deck.

The first time, the app looks for the repos in `~/code/sloka_words` and `~/code/bhakti`. If
they are not there, it asks you for the folders. **File → Choose Repo Folders…** changes them
later. Pushing uses your normal git credentials; if git would need to ask for a password, the
push stops with git's error instead of waiting.

The same thing from the command line:

```sh
python3 tools/push_edits.py --repo ~/code/bhakti \
  --edits ~/Library/Application\ Support/SlokaWords/verse_edits.json --dry-run
```

Drop `--dry-run` to commit and push. Add `--no-push` to commit without pushing.

### Keeping edits without pushing

1. In the app, choose **File → Export Verse Edits…** and save the file as `verse_edits.json`
   in the root of this repo. If a file is already there, the export merges into it.
2. Run `python3 tools/build_deck.py --repo ~/code/bhakti`. It reports how many edits were
   applied, and warns about any verse ids it doesn't recognise.
3. Rebuild the app, or use **Import Deck…**.

Each entry is keyed by verse id (`gita:12:1`, `vs:stotram:5`, …) and holds the edited lines
separated by `\n`:

```json
{"gita:12:1": {"te": "…line 1…\n…line 2…", "deva": "…", "iast": "…"}}
```

## Printable Gita word list

`tools/gita_glossary.py` builds a word list of the whole Gita for printing and review. It
needs a clone of [samsaadhanii/ereaders](https://github.com/samsaadhanii/ereaders):

```sh
git clone https://github.com/samsaadhanii/ereaders ~/ereaders
python3 tools/gita_glossary.py --local ~/ereaders --pdf
open build/gita_glossary.pdf
```

Add `--compact` for a shorter version of about 20 pages, `build/gita_glossary_compact.pdf`. It
puts each word on one line in three columns, in a smaller font, and leaves out the counts, the
verse numbers and Part 2.

How the list is built:

- **Words:** every word of the padacchedam is used, with compound members counted separately.
- **Merging forms:** each word is reduced to its stem or root using Samsaadhanii's analysis, so
  forms like पश्यति, दृष्ट्वा and द्रष्टुम् are listed together under दृश्. Prefixed verbs
  (अनु+दृश्) are shown under their root.
- **Epithets:** the names of a person are merged into one entry, for example Pārtha, Kaunteya
  and Dhanañjaya under Arjuna. A word like भारत or महाबाहो goes to whoever the speaker of
  the verse is addressing.
- **Synonyms:** words with the same meaning, such as देह, शरीर and कलेवर, are merged into one entry.
- **Part 1** groups the entries by theme (senses, mind, action, war, …).
- **Part 2** lists all entries from most to least frequent.

Glosses, themes and synonym groups are kept by hand in `analysis/gita_glossary.tsv`, with
these columns:

- `te` and `en`: the meanings.
- `theme`: one of the theme ids in the script.
- `group`: a synonym-group id. Rows with the same group are printed as one entry.

Edit the file and rerun the script. Words not yet in the file are added with empty glosses
and shown in grey. The output stays in `build/` and is not published, because it is derived
from the Samsaadhanii data.

## Adding a new stotra

1. In `sources.json`, add an entry or set `"enabled": true` on one that is already listed.
   All the bhakti stotra pages with word lists are listed there. To add more Gita chapters,
   extend `include_groups` (for example `["2", "12"]`), or delete that key to include all 18.
2. Regenerate the deck:

   ```sh
   python3 tools/build_deck.py --repo ~/code/bhakti
   ```

3. Add Telugu meanings for the words listed in `missing_te.json` to a new file in
   `te_meanings/` (for example `te_meanings/bhaja_govindam.json`), in the form
   `{"iast word": "తెలుగు అర్థం"}`.
4. Rerun with `--strict`, which fails if any word still lacks a Telugu meaning.
5. In the app, choose **File → Import Deck…** and pick
   `app/Sources/SlokaWords/Resources/words.json`, or rebuild with
   `./scripts/build_app.sh`.

### `sources.json` fields

| Field | Meaning |
| --- | --- |
| `id`, `title`, `short` | Identifier, display name, and the short name used in references such as "Gita 12.5" |
| `lang` | `sanskrit` or `awadhi`; the app can filter by language |
| `enabled` | Whether the source is included in the deck |
| `files` | Glob relative to the bhakti repo |
| `group_by` | `file` (one group per file, e.g. Gita chapters), `heading` (map `<h2 id>` sections to `groups`), or `none` |
| `include_groups` | Optional list that limits which groups are included |
| `iast_style` | Optional. `ch-for-c` for pages that write च as `ch` (the Gita); `itrans` for pages whose romanisation is ITRANS (`aa`, `R^i`, `~N`, `Sh`), such as Bhaja Govindam |

## Layout

```
app/                 Swift package (SwiftUI app)
  Sources/SlokaWords/Resources/words.json   generated deck bundled into the app
tools/build_deck.py  deck builder
tools/verse_split.py  word-separated verse lines for printing (adds `split` to each verse)
tools/lessons.py     grammar cards from the study page (a "type": "lessons" entry in sources.json)
tools/push_edits.py  writes verse edits into the bhakti pages and verse_edits.json, commits and pushes
tools/gita_analysis_index.py  index of Samsaadhanii's Gita analysis files (web/ and app resources)
tools/vs_analysis.py checks analysis/vs/ and writes vs_analysis.json
analysis/vs/         draft word analysis of the Vishnu Sahasranamam, one TSV per verse
tools/gita_glossary.py  printable Gita word list (build/gita_glossary.html and .pdf; --compact for the short one)
analysis/gita_glossary.tsv  its glosses, themes and synonym groups, edited by hand
sources.json         source registry
te_meanings/         Telugu meanings, one JSON file per batch or stotra
missing_te.json      words still needing a Telugu meaning (generated)
verse_edits.json     chanting-style verse edits exported from the app (optional)
scripts/build_app.sh builds build/SlokaWords.app
web/                 phone and web app (plain HTML, CSS and JavaScript)
scripts/publish_web.sh copies web/ and the deck into bhakti/flashcards/ for GitHub Pages
```
