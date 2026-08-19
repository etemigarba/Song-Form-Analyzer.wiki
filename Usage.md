# Usage — Song Form Analyzer

## Overview

Song Form Analyzer helps you plan song structures by calculating section durations and total song length based on time signature (meter) and tempo (BPM).

---

## Interface Walkthrough

### 1. Song Properties (Top)
```
Song Title: [____________________]  Meter: [4:4 ▼]  Tempo: [ 100 ] BPM
```
- **Song Title**: Enter your track name
- **Meter**: Select time signature (see [Time Signatures](#time-signatures))
- **Tempo**: Beats per minute (BPM) — use spinner or type value

### 2. Song Parts Table (Middle)
| Song Part | Number of Bars | Part Length |
|-----------|:--------------:|-------------|
| INTRO     | 4              | 8.00 sec(s) |
| VERSE     | 16             | 32.00 sec(s)|
| CHORUS    | 8              | 16.00 sec(s)|

- **Song Part**: Section name (type directly)
- **Number of Bars**: Whole numbers only (type directly)
- **Part Length**: Auto-calculated, read-only

### 3. Table Controls
| Button | Action |
|--------|--------|
| **Add** | New row at bottom |
| **Move Up** | Selected row ↑ |
| **Move Down** | Selected row ↓ |
| **Delete** | Remove row (confirm) |

### 4. Summary (Bottom)
```
Total Bars: [28]    Bar Length: [2.00 sec(s)]    Total Time: [0: 56 min(s)]
```
Auto-updates on any change.

### 5. File & App Controls
| Button | Action |
|--------|--------|
| **Load** | Open `.sfa` project |
| **Save** | Save `.sfa` project |
| **Close** | Exit (confirm) |
| **Help** | Open help viewer |
| **About** | Version & copyright |

---

## Step-by-Step Tutorial

### Create a New Song Form

1. **Launch** the application
2. **Enter title**: "Summer Vibes"
3. **Choose meter**: "4:4" (standard pop/hip-hop)
4. **Set tempo**: 95 BPM (laid-back groove)
5. **Add sections** in order:

| Step | Click | Part Name | Bars |
|------|-------|-----------|------|
| 1 | Add | INTRO | 4 |
| 2 | Add | VERSE 1 | 16 |
| 3 | Add | CHORUS | 8 |
| 4 | Add | VERSE 2 | 16 |
| 5 | Add | CHORUS | 8 |
| 6 | Add | BRIDGE | 8 |
| 7 | Add | CHORUS | 8 |
| 8 | Add | OUTRO | 4 |

6. **Review totals**:
   - Total Bars: 72
   - Bar Length: ~2.53 sec (4 × 60/95)
   - Total Time: ~3:02

7. **Save**: Click **Save** → `Summer_Vibes_95BPM_44.sfa`

---

## Time Signatures

| Meter | Beats/Measure | Common Genres |
|-------|:-------------:|---------------|
| 2:2 | 2 | Cut time, marches |
| 2:4 | 2 | Polka, marches |
| 3:4 | 3 | Waltz, jazz |
| 4:2 | 4 | Cut time (fast) |
| **4:4** | **4** | **Pop, rock, hip-hop, R&B, EDM** |
| 6:8 | 6 (2×3) | Blues, rock ballads |
| 9:8 | 9 (3×3) | Jazz, progressive |
| 12:8 | 12 (4×3) | Blues, doo-wop, gospel |

> **Formula**: Bar Length (sec) = (Beats/Measure) × (60 / BPM)

---

## Working with Presets

### Load a Genre Template
1. Click **Load**
2. Navigate to `examples/` folder
3. Select preset (e.g., `HIP-HOP 1.sfa`)
4. Modify title, tempo, meter as needed
5. Save as your own project

### Available Presets
| File | Genre | Typical Structure |
|------|-------|-------------------|
| `HIP-HOP 1.sfa` | Hip-Hop | 16-bar verse / 8-bar chorus |
| `HIP-HOP 2.sfa` | Hip-Hop | Extended w/ bridge |
| `HIP-HOP 3.sfa` | Hip-Hop | Minimal loop |
| `REGGAE 1.sfa` | Reggae | One-drop rhythm |
| `REGGAE 2.sfa` | Reggae | Roots + dub section |
| `RnB 1.sfa` | R&B | Contemporary |
| `AFRO RHYTHMS.sfa` | Afrobeat | Multi-section polyrhythmic |

---

## Tips & Best Practices

### Standard Bar Counts
| Section | Typical Bars | Notes |
|---------|:------------:|-------|
| Intro | 4–8 | Often 4 or 8 |
| Verse | 16 | Standard 16 bars |
| Pre-Chorus | 4–8 | Build tension |
| Chorus | 8 | Hook section |
| Bridge | 8 | Contrast |
| Outro | 4–8 | Fade or resolve |

### Genre Conventions
- **Hip-Hop**: 16-bar verses, 8-bar choruses, minimal bridge
- **Pop**: 8-bar verses, 8-bar choruses, 8-bar bridge
- **EDM**: 32-bar phrases, 16-bar drops, extended intros/outros
- **Reggae**: 4/4 one-drop, often 16+ bar cycles
- **Afrobeat**: Extended forms, 12/8 or 4/4, 20+ bar cycles

### Arrangement Planning
1. **Target duration**: Radio ~3:00–3:30, Streaming ~2:30–3:30, Club ~5:00–7:00
2. **Calculate backwards**: Total bars = Target seconds / Bar length
3. **Distribute bars**: Allocate to sections per genre norms
4. **Iterate**: Adjust tempo/meter to hit target

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Tab` | Next cell |
| `Enter` | Confirm edit |
| `Escape` | Cancel edit |
| `↑/↓` | Navigate rows |
| `Delete` | Delete row (with confirm) |

---

## Saving & Loading

### Save Project
1. Click **Save**
2. Default folder: `library/`
3. Enter name (auto-adds `.sfa`)
4. Click **Save**

### Load Project
1. Click **Load**
2. Browse to `.sfa` file
3. Click **Open**
4. All fields restore automatically

### File Management
- Use descriptive names: `SongName_BPM_Meter.sfa`
- Example: `MyTrack_120BPM_44.sfa`
- Keep organized in `library/` or project folders

---

## Common Workflows

### Quick Sketch
1. Set meter/tempo
2. Add 4–5 sections rapidly
3. Check total time
4. Save or screenshot

### Detailed Arrangement
1. Load genre preset
2. Rename sections to match your song
3. Fine-tune bar counts
4. Verify transitions (Move Up/Down)
5. Save multiple versions (v1, v2, final)

### Collaboration
1. Save `.sfa` file
2. Share with producer/arranger
3. They load, modify, save back
4. Compare versions

---

## Troubleshooting Usage

| Problem | Solution |
|---------|----------|
| "Input WHOLE numbers only!" | Enter integers only (4, 8, 16 — not 4.5) |
| Part Length shows 0 | Enter bar count > 0 |
| Total Time seems wrong | Verify meter numerator matches time signature |
| Can't delete last row | Delete button disables when table empty |
| Meter change resets calculations | Expected — analyzer re-runs on meter change |

---

*See also: [Installation](Installation), [File Format](File-Format), [FAQ](FAQ)*