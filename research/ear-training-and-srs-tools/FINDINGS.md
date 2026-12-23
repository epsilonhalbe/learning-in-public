# Ear-training apps and Anki approaches for ~4 h/week (issue #5)

Question: which ear-training apps and Anki approaches (deck sources, note types, add-ons) fit a ~4 h/week budget, including drills with an instrument (baritone sax)?

Method: first-party pages fetched on 2026-12-23. Claims are tagged **[sourced]** (with link), **[unverified]** (could not reach a primary source) or **[judgement]** (my recommendation).

## 1. Anki: scheduling (FSRS)

- FSRS is switched on at the bottom of Deck Options, applies to all presets, and all your Anki clients must support it. Keep learning steps under one day. [sourced: https://docs.ankiweb.net/deck-options.html]
- Desired retention defaults to 90%. The manual calls it the most important FSRS setting, says workload rises quickly above 90% and can become overwhelming above 97%. Optimise roughly monthly; with only a few hundred reviews the fit may be poor. [sourced: https://docs.ankiweb.net/deck-options.html]
- FSRS project claims ~20-30% fewer reviews than SM-2 for equal retention but flags that figure as old and to be treated skeptically. It calls 70-97% a reasonable retention range. Defaults come from several hundred million reviews. [sourced: https://github.com/open-spaced-repetition/awesome-fsrs/wiki/ABC-of-FSRS]
- Load control: 20 new cards/day can mean roughly 200 reviews/day; with a backlog, stop adding new cards. Expect Again on ~5-20% of cards. If you cannot recall within ~10 s, reveal and move on. [sourced: https://docs.ankiweb.net/deck-options.html, https://docs.ankiweb.net/studying.html]
- [judgement] At ~4 h/week total across four skill areas, give Anki about 10-15 min/day (about 1-1.5 h/week). Start at 90% retention (or 85% to cut load), 5-10 new cards/day, and use 2 buttons (Again/Good).

## 2. Anki: note types and card design

- Built-in Image Occlusion note type (Anki 23.10+): hide regions of an image, one card per shape; modes "Hide All, Guess One" and "Hide One, Guess One". Deleting a shape does not delete its card; run Tools > Empty Cards. Useful for circle of fifths, keyboard/staff diagrams, mixing-console or EQ-curve diagrams, and sax fingering charts. [sourced: https://docs.ankiweb.net/editing.html]
- Templates: each note type can have several card types (separate front/back templates), and Deck Override can route e.g. recognition vs production cards to different decks. [sourced: https://docs.ankiweb.net/templates/intro.html]
- Siblings (e.g. reverse cards of one note) can be buried until the next day. [sourced: https://docs.ankiweb.net/studying.html]
- Media: editor paper-clip attaches audio/images; there is a microphone button for recording straight into a note. MP3 and MP4 are the safest formats across AnkiWeb and mobile. Run Tools > Check Media after copying files manually. [sourced: https://docs.ankiweb.net/editing.html, https://docs.ankiweb.net/media.html]
- [judgement] Suggested note types:
  1. Theory facts: Basic + Cloze (intervals, scale formulae, chord spellings, signal-chain / mix concepts).
  2. Audio recognition: one note per sound, front = audio only (rendered from Reaper or recorded on the sax), back = name. Tag by category (interval, chord quality, mode, progression).
  3. Production card for sax: front = "play X (concert Bb, written for bari = ...)", answer = self-check, no audio needed. Keeps sax drills inside the SRS queue.
  4. Image Occlusion for diagrams.
- Generating own audio is feasible given the DAW: render short MIDI/synth clips from Reaper as MP3 and attach them. [judgement; consistent with the media docs above]

## 3. Anki: deck sources

- Shared decks come as .apkg. They may carry the author's scheduling data; in Anki 23.10+ untick "Import any learning progress" to strip it. Re-importing updates notes only if the note type is unchanged. [sourced: https://docs.ankiweb.net/importing/packaged-decks.html]
- Free interval-identification Anki decks (major and minor keys, intervals from Do) exist at girlinbluemusic.com; audio not stated. [partly sourced: https://girlinbluemusic.com/product/free-ear-training-anki-decks/, listing seen via search only, not fetched]
- A paid "perfect pitch" .apkg with chord/pitch audio is sold on Gumroad. [seen via search only: https://joshuawwy.gumroad.com/l/perfectpitch; not evaluated, not recommended without a preview]
- [unverified] AnkiWeb's shared-deck and add-on search pages returned no content to the fetch tool, so I could not check ratings, downloads or audio quality of ear-training decks there. Next step for the learner: search https://ankiweb.net/shared/decks for "ear training", "solfege", "intervals", "music theory" and judge each by preview.
- [judgement] Prefer building small own decks from theory material taught by the tutor. Shared decks tend to be unvetted, and audio decks need to match the sound you want to hear (synth/pad vs sax timbre).

## 4. Anki: add-ons

- Install via Tools > Add-ons > Get Add-ons, or browse https://ankiweb.net/shared/addons. Add-ons modify arbitrary parts of Anki, so updates can break them; pin to a working Anki version if you depend on one. [sourced: https://docs.ankiweb.net/addons.html]
- [judgement] Given the updating risk and the small budget, run with no add-ons initially. Native FSRS, Image Occlusion and audio recording cover the need. Revisit only if a concrete gap shows up (e.g. audio auto-play behaviour).
- [unverified] I could not fetch specific add-on pages, so no named add-on is recommended here.

## 5. Ear-training apps

| Tool | What it does | Cost / platform | Source |
|---|---|---|---|
| Functional Ear Trainer (Miles.be, Alain Benbassat) | Step-by-step e-learning course for recognising tones in major/minor key contexts; learning and practice modes; customisable exercises | Free; desktop v2 needs Adobe AIR 33 (Win, Mac Intel, Linux); phone apps linked. Store listings show iOS and Android versions by different developers, iOS with in-app purchases | https://www.miles.be/software/functional-ear-trainer-v2 ; listing: https://apps.apple.com/app/id1088761926 |
| musictheory.net web exercises | Note, interval, scale, chord and keyboard ear training; theory identification/construction exercises | Free online | https://www.musictheory.net/exercises |
| Tenuto (musictheory.net) | 24 exercises + calculators, offline, Challenge Mode, per-exercise customisation (described for notation topics) | iPhone/iPad; price not on page | https://www.musictheory.net/products/tenuto |
| teoria.com | Dictation-style: harmonic progressions, rhythmic dictation, four-voice dictation, harmonic analysis (no interval/chord drills listed) | Donation supported; licence CC BY-NC-ND | https://www.teoria.com/en/exercises/ |
| EarMaster | not verified (official URL tried returned 404) | - | - |

- The Functional Ear Trainer page does not say which instrument timbre it uses or whether it supports playing back on an instrument. [sourced: same page]
- [judgement] Fit for ambient/cinematic work: functional (scale-degree-in-key) hearing transfers better to chords, pads and modal colour than isolated interval drills. Suggested order: Functional Ear Trainer for the core method, musictheory.net for quick interval/chord/scale checks, teoria.com for progression and voice-leading dictation when ready.

## 6. Drills with an instrument (baritone sax)

None of the first-party pages above describes instrument-input or play-back exercises (the Functional Ear Trainer page does not mention instrument use; musictheory.net and Tenuto pages list identification/construction exercises only). Treat the following as plan design, not tool features:

- [judgement] Sing-then-check and play-back: hear a prompt (app, Anki audio card), reproduce it on the bari by ear, check against a drone or a Reaper reference track. This is where the sax contributes ear skill rather than only technique.
- [judgement] Functional drills on the instrument: with a drone on the tonic (a Reaper pad), play scale degrees called out by the app or by a card, in concert key, so the sax becomes the response device for functional ear training.
- [judgement] Transposition: baritone sax is an Eb instrument, sounding a major sixth plus an octave below written pitch (standard knowledge, not sourced here). Keep all cards in concert pitch and add a transposed written-pitch field only for the production card type.
- [judgement] Record each practice session in Reaper; recordings double as new Anki audio cards (see section 2).

## 7. Proposed weekly budget (ear + theory share of the ~4 h)

[judgement] Illustrative, to be reconciled with the other areas on the map:
- Anki reviews: 10-15 min x 5-6 days (~1-1.25 h)
- App ear drills (Functional Ear Trainer / musictheory.net): 2 x 20 min (~0.7 h)
- Sax by-ear drills with drone: 1 x 30 min (~0.5 h)
- Card authoring / audio rendering: ~15 min

That is roughly 2.5 h, which is too much of a 4 h total if composition, sound design and sax technique also need time. Reduce to ~1.5 h/week for this skill area at the start (Anki 10 min/day, one app session, one short sax drill) and tune after the baseline ear-training test.

## Gaps

- AnkiWeb shared decks/add-ons not inspectable with available tools.
- EarMaster, Perfect Ear and similar apps not verified against primary sources.
- No primary source found for instrument-input ear-training apps.
- Mobile Anki apps (AnkiDroid, AnkiMobile) licensing/price not checked.
