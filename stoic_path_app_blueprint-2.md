# Project Blueprint: Gamified Traditional Stoicism App ("Stoic Path")

## 1. Project Overview & Core Vision

A lightweight, self-paced web/PWA study arcade focused on **traditional Stoicism** (Early, Middle, and Imperial Stoa). Instead of a finite trail of glowing nodes or a tiered progression tree, **Stoic Path** is structured around **four open domains**—**History** plus the three classical parts (*topoi*) of Stoic philosophy—where players can practice endlessly at their own pace while watching a cumulative arcade score climb:

1. **History** — *Origins, Lineage, Schools & Transmission*
2. **Logic (*Logikē*)** — *Impressions, Assent, Lekta & Chrysippean Syllogisms*
3. **Physics (*Physikē*)** — *Cosmos, Pneuma, Tonos & Causality*
4. **Ethics (*Ēthikē*)** — *Virtue, Indifferents, Affects & Roles*

### Aesthetic & Spatial Metaphor: The Painted Porch Study Arcade

* **World:** An illustrated cartoon version of Ancient Greece and Rome rendered with soft dark-brown outlines, warm flat tones, and gentle shading matching George's character artwork—featuring miniature philosophers, deities, the $\Phi$-capped Athenian Owl mascot, columns, olive groves, and the *Stoa Poikile* (Painted Porch).
* **Open Four-Domain Hub:**
  * The main screen showcases the illustrated **Painted Porch (*Stoa Poikile*)** backdrop (`assets/bg/painted_porch.jpg`, with fallback to `5b560a0d.jpeg`) above four open domain cards (**History**, **Logic**, **Physics**, **Ethics**).
  * Every domain is immediately unlocked and infinitely replayable, showing live **Cards practiced: X / Y** coverage and **Rounds completed** counters.
  * Clicking any domain launches a shuffled **5-card study round** in a centered modal dialog over the Painted Porch.
* **Endless Climbing Score & *Prokoptōn* Milestones:**
  * A persistent **Score** pill in the header (`Score: X pts`) and per-domain **Rounds completed** counters track cumulative study effort in `localStorage`.
  * Every solved card awards **`+10 pts`** (**`+50 pts`** per clean 5-card round)—never deducted on misses or inactivity.
  * Crossing key *prokoptōn* score thresholds (**`100`**, **`250`**, **`500`**, **`1,000`**, **`2,500`**, and **`5,000` pts**) triggers a celebratory pop-up (*"Great job, prokoptōn! You've hit X pts"* with formatted *askēsis* encouragement) paired with custom solo/pair character celebration illustrations (`milestone_*.jpg`) in `assets/milestones/` (falling back cleanly to `assets/creatures/excited_phi.jpg`).
* **Flexible Two-Tier Reset Control:** A top-bar **Reset Score** button opens a choice modal allowing players to reset **Score & Milestones Only** (preserving completed rounds and weighted card mastery) or perform a **Full Progress Reset** (zeroing score, milestones, domain round counts, and card stats while retaining the SFX mute preference).
* **Visual & Typography Approach:** **100% static 2D illustrations** paired with clean inline formatting (`formatText()`) that converts `*italics*` into `<em>` tags across prompts, options, explanations, and milestone copy, strips legacy auto-stitched matching prefixes, and renders polytonic/monotonic Ancient Greek Unicode (`\u0370-\u03FF\u1F00-\u1FFF`) in a dedicated classical serif span (`.grc`).
* **Audio Pronunciation & Classical SFX:** Custom `.mp3` pronunciations in `audio/greek/` (`grc_*.mp3`), paired with subtle acoustic sound effects in `audio/sfx/` (`.wav` clips backed by an automatic Web Audio API triangle-wave synth fallback) and a global `SFX: On / Off` mute toggle.
* **Round Completion Celebration:** Completing a round features an excited Phi Owl illustration (`assets/creatures/excited_phi.jpg`, with fallback to `assets/creatures/phi_owl.png`) alongside the round summary, **Play Another Round**, and **Back to Painted Porch** actions.

---

## 2. Positive-Only Game Loop, Selection & Mechanics

* **Zero-Penalty Arcade Design:** No hearts, countdown timers, lockouts, or difficulty filters.
* **Answer Choice Shuffling:** Each card's four options are shuffled via Fisher–Yates on draw (`shuffleOptions()`), tracking `displayOptions` and `displayAnswerIndex` so the correct option does not default to index `0` and its order remains stable if requeued.
* **Weighted Spaced Sampling (No Permanent Card Removal):** `pickWeightedCards()` draws **5 cards** (`CARDS_PER_ROUND = 5`) per round using `getCardWeight()`:
  * Cleared cards decay smoothly in selection probability (`1 / (1 + 2.5 * clears)`, floored at `0.06`) so they become less frequent without ever disappearing from the pool.
  * Cards missed previously get a gentle weight boost, and recently seen cards receive a temporary recency cooldown over the last 12 turns.
* **"Examine Again" Gentle Correction Loop:** Selecting an incorrect option plays `sfx_examine_again.wav`, shows feedback with `assets/creatures/phi_owl.png`, and requeues the card once more without penalty.
* **Unified Morphing Action Button:** During a question, the primary button reads **Check Assent**; once evaluated, it morphs directly into **Continue** so advancing to the next card requires no scrolling or duplicate button.
* **Milestone Queueing (`pendingMilestones`):** When crossing one or more *prokoptōn* thresholds during a round, celebrations queue cleanly at the end of the round (`renderMilestoneCelebration()`) before transitioning to `renderRoundComplete()`, recording unlocked thresholds in `state.unlockedMilestones` so each fires once.
* **Two-Option Reset Modal (`#resetModal`):** Clicking **Reset Score** opens a modal offering either **Reset Score & Milestones** (`applyReset("score")`) or **Reset All Progress** (`applyReset("all")`), keeping shared browser play effortless.
* **Integrated Ancient Greek Lexicon Modal & Inline Pronounce:** A top-bar **Greek Lexicon** button opens a searchable modal populated from `data/lexicon_data.json` (with `SEED_LEXICON` fallback) with per-entry **Audio** playback, while cards carrying `greekId` display an inline **Pronounce** button (`audio/greek/grc_<id>.mp3`).

---

## 3. Technical Architecture & State Persistence

* **Target Stack:** Lightweight, zero-dependency single-file static web app (`index.html` at the root of `Stoic_Path_App/`, runnable via a local static server or GitHub Pages).
* **Unified Card Engine:** All prompts, case studies, translation traps, syllogisms, and Greek term cards run through `#roundModal` using `normalizeCard()` to support both `answerIndex` and `answer` fields.
* **State Persistence (`localStorage` key: `stoic_path_arcade_v1`):**

```json
{
  "score": 0,
  "domainCounts": {
    "history": 0,
    "logic": 0,
    "physics": 0,
    "ethics": 0
  },
  "muted": false,
  "cardStats": {
    "card_id": {
      "clears": 0,
      "misses": 0,
      "lastSeen": -999
    }
  },
  "turnCounter": 0,
  "unlockedMilestones": []
}
```

---

## 4. Directory Structure & Asset Status

```text
Stoic_Path_App/
├── index.html                              # ACTIVE: Single-file 4-domain Painted Porch study arcade
├── stoic_path_app_blueprint.md             # Project architecture & configuration blueprint
├── stoic_path_sound_effects_tester.html    # Interactive Web Audio SFX Studio & WAV exporter
├── stoic_path_audio_recording_guide.md     # Pronunciation recording guide
├── stoic_path_audio_recording_guide.docx   # Word version of recording guide
│
├── Background/                             # Reference guides & study notes (archived)
│
├── data/                                   # JSON content suite
│   ├── cards.json                          # ACTIVE: Deduplicated, register-aligned & length-balanced deck (v2.2.0, 281 cards)
│   ├── lexicon_data.json                   # ACTIVE: Greek lexicon entries & translation traps
│   ├── gallery_and_guide_dialogue.json     # Source character dialogues & historical vignettes
│   ├── unit1_origins_questions.json        # Source History question bank
│   ├── unit2_logic_questions.json          # Source Logic question bank
│   ├── unit3_physics_questions.json        # Source Physics question bank
│   └── unit4_ethics_questions.json         # Source Ethics question bank
│
├── audio/
│   ├── greek/                              # Mono MP3 pronunciations: grc_*.mp3 (72 Greek term cards wired)
│   ├── phrases/                            # Optional Greek & Latin phrase recordings
│   └── sfx/                                # UI sound effects (.wav)
│       ├── sfx_correct.wav
│       ├── sfx_examine_again.wav
│       ├── sfx_node_complete.wav
│       ├── sfx_unit_complete.wav
│       └── sfx_tap.wav
│
└── assets/
    ├── bg/
    │   └── painted_porch.jpg               # ACTIVE: Painted Porch hero scene
    ├── chars/                              # Source transparent PNG character/deity sprites
    │   ├── athena.png
    │   ├── elder_and_child.png
    │   ├── philosophers_column.png
    │   ├── pointing_philosopher.png
    │   └── zeus.png
    ├── creatures/
    │   ├── phi_owl.png                     # ACTIVE: Athenian Owl mascot (header + card feedback)
    │   └── excited_phi.jpg                 # ACTIVE: Excited Phi Owl celebration art on round completion & fallback
    └── milestones/                         # ACTIVE: Custom character celebration art for prokoptōn score milestones
        ├── milestone_100.jpg               # Elder & child walking happily (100 pts)
        ├── milestone_250.jpg               # Pointing philosopher with scroll (250 pts)
        ├── milestone_500.jpg               # Two philosophers celebrating by column (500 pts)
        ├── milestone_1000.jpg              # Athena waving on cloud (1,000 pts)
        ├── milestone_2500.jpg              # Zeus raising lightning bolt with sparks (2,500 pts)
        └── milestone_5000.jpg              # Phi Owl with scroll and olive wreath (5,000 pts)
```

---

## 5. Ongoing Maintenance & Content Expansion

* **Adding or Editing Cards (`data/cards.json`):** Maintain unique `id` values, valid `domain` names (`"history"`, `"logic"`, `"physics"`, `"ethics"`), balanced 4-option arrays without length giveaways, 0-based `answer` indices, Greek-first register for Early/Middle Stoic contexts (reserving Latin for Roman thinkers or explicit translation pairs), clear `explanation` text, and `greekId` + `audio` paths on Greek term cards.
* **Milestone Artwork (`assets/milestones/`):** Store milestone illustrations as `.jpg` files matching `milestone_100.jpg` through `milestone_5000.jpg` in `assets/milestones/`; any missing file falls back gracefully to `assets/creatures/excited_phi.jpg`.
* **Deck & Lexicon Polish:** Expand `SEED_LEXICON` in `index.html` if offline fallback coverage is desired, and verify audio assets (`audio/greek/grc_*.mp3`) are in place when deploying.