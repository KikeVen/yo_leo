# ¡Yo Leo! — Spanish Reading Game: Project Status

## Current Status

**Phase 1.2 COMPLETE — tested and working on Kindle Fire.**
Next: Phase 1.3 (progress system) or Phase 2.1 (M lesson).

## How to Start a New Session

1. Upload `index.html` (the current game file) to the new chat
2. Upload this document
3. Paste this prompt:

> We are building a Spanish reading game called ¡Yo Leo! for my 6-year-old daughter (first grade). The project doc and current HTML file are attached. Phase 1.1 and 1.2 are complete and tested on Kindle. Read the doc, confirm you understand where we are, then begin Phase 1.3.

---

## Completed Work

### Phase 1.1 ✅ — App Shell

- Home screen with ¡Jugar!, Mis lecciones, Mi amigo, Ajustes buttons
- 4 companion creatures: Abejita (bee), Mariposa (butterfly), Chinita (ladybug), Oruga (caterpillar)
- 7-phase lesson map with star ratings and lock state
- Settings: parent lock, sound toggle, hint fade, reset progress
- Floating companion hint button (bottom right)
- Screen-stack navigation with slide transitions
- LocalStorage state persistence

### Phase 1.2 ✅ — Las Vocales (3 mini-games)

- **Game 1 — Escucha y toca:** Hear a word, tap the correct vowel
- **Game 2 — ¿Qué vocal falta?:** Word with missing vowel, tap to complete. Correct answer animates into blank slot with confetti. Cheat word hidden until correct answer.
- **Game 3 — Lee conmigo:** Tap syllables in order to build words
- Star rating feedback overlay at end of each game
- Hint buttons per game
- Spanish TTS with voice picker (es-MX → es-US → es-ES fallback chain)

---

## Pending Phases

### Phase 1.3 — Progress System

- Star journal with dates (first attempted, first completed, mastered)
- Learning tracker visible to parent
- LocalStorage persistence already in place, needs UI

### Phase 2 — Single Consonants Block 1

- 2.1: M lesson (ma/me/mi/mo/mu) + word bank
- 2.2: P lesson + words using M+P
- 2.3: T, L, S lessons
- 2.4: Review mini-game (mixed syllables)

### Phases 3–7

See full plan below.

---

## Design System (do not change these)

| Token | Value | Used for |
| ------- | ------- | ---------- |
| `--petal` | #F06292 | New syllables (pink — from book's color principle) |
| `--known` | #37474F | Known syllables (dark) |
| `--sky` | #4FC3F7 | Background |
| `--grass` | #66BB6A | Success, confirmed answers |
| `--sun` | #FFD54F | Stars |

- Fonts: Nunito (headings) + Nunito Sans (body) from Google Fonts
- Min touch target: 64px (Kindle Fire large-finger rule)
- All UI text in Spanish
- Companion hints: floating bottom-right, speech bubble above creature

---

## Technical Notes

- Single self-contained HTML file — no build step, no dependencies
- Served via local HTTP server (Python or Live Server) to Kindle on same WiFi
- `bind='0.0.0.0'` required for Python server to accept Kindle connections
- AP isolation on router must be OFF for device-to-device access
- Google Fonts loads over network — works when Kindle has internet
- LocalStorage keyed to `yoleo_state`
- JS state shape:

```js
const DEFAULT_STATE = {
  companion: null,       // 'bee' | 'butterfly' | 'ladybug' | 'caterpillar'
  currentPhase: 0,
  unlockedPhases: [0],
  parentLock: false,
  sound: true,
  hintFade: true,
  phaseProgress: {},     // { [phaseIdx]: { stars: 0-3, firstTried, mastered } }
};
```

---

## Full 7-Phase Implementation Plan

### Phase 1 — Foundation & Vowels ✅ (1.1 + 1.2 done)

### Phase 2 — Single Consonants Block 1

M, P, T, L, S lessons + review mini-game

### Phase 3 — Single Consonants Block 2 + Sound Families

N, D, R, RR vs R, B/V family, C/K/QU, G/J, H (silent)

### Phase 4 — Complex Sounds & Digraphs

CH, LL/Y family, Z/CE/CI/SA family, Ñ, F, X

### Phase 5 — Consonant Clusters

PL/BL, PR/BR, TR/DR, CL/GL/GR/CR/FR/FL + review

### Phase 6 — Diphthongs

IA/IE/IO/IU, UA/UE/UI/UO, mixed practice

### Phase 7 — Sentences & Reading

3-word sentences → full sentences → short story mode → fluency tracker

---

## Key Pedagogical Decisions (do not relitigate)

- **Method:** Silábico-fonético — vowels → syllable patterns → words → sentences
- **Color principle:** Pink = new syllables, dark = known (from *Mi Jardín* textbook)
- **Hint mechanic:** Companion whispers hint; scaffold fades as performance improves
- **Progression:** Parent lock toggle controls whether child can unlock phases
- **Language:** All Spanish, no bilingual interface
- **Target:** 6-year-old, first grade, using *Mi Jardín para Aprender a Leer* (Díaz de Cerio)
- **Device:** Older color Kindle Fire, browser-based, touch targets must be large
