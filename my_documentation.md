# How I pick my theme for MapToPoster

## Choice of couch and curtain color, derived by an image

- Three couch values:
> #193B68 #0F2648 #0D1D34

- Three curtain values:
> #DBAD57 #775B2C #DBA94A

Find the best value for a print, according to an LLM:

Couch (print-lifted): #1E3555
Curtain (print-lifted): #BD964D

---

## Process & Themes Created

### Step 1: Color Averaging & Print-Lifting
- Computed channel-wise averages of three couch samples → #122A4C
- Computed channel-wise averages of three curtain samples → #BA9044
- Applied 5% print-lift (toward white) to compensate for CMYK darkening:
  - **Couch final: #1E3555**
  - **Curtain final: #BD964D**

### Step 2: Theme Development
Created three distinct themes based on couch/curtain palette:

#### **light_theme.json** (originally my_theme.json)
- Background: Warm cream (#F5F1E8)
- Text: Deep couch blue (#1E3555)
- Water: Lighter couch blue (#5A7B9A)
- Roads: Blue hierarchy from motorway (#BD964D) to residential
- Suits: Light, airy prints with good contrast

#### **golden_theme.json**
- Background: Golden cream (#F2E2C6)
- Text: Deep couch blue (#1E3555)
- Water: Dark blue (#223A5C)
- Roads: Dark blue hierarchy (motorway #1E3555 to residential #92A2B8)
- Parks: Slightly darker cream (#EFE3CD)
- Suits: Warm, inviting aesthetic with blue accents

#### **my_dark_theme.json** (High Contrast)
- Background: Very dark blue (#091221)
- Text: Bright gold (#FFDFA0)
- Water: Near black (#050C18)
- Parks: Deep blue (#0D1A2E)
- Roads: Bold gold hierarchy (motorway #FFD166 to residential #A77232)
- Suits: Gallery/exhibition display, night viewing

### Step 3: Theme Testing & Poster Generation

#### Exploratory renders (all three themes tested with high res)
```bash
python create_map_poster.py --city Tirana --country Albania -t my_theme -W 2480 -H 3508
python create_map_poster.py --city Tirana --country Albania -t my_dark_theme -W 2480 -H 3508
python create_map_poster.py --city Tirana --country Albania -t golden_theme -W 2480 -H 3508
python create_map_poster.py --city Tirana --country Albania -t light_theme -W 2480 -H 3508
```
- Note: Width/height values capped at 20 inches by code limit at the time

#### Test 1: Initial 20×20 inch render
```bash
python create_map_poster.py --city Tirana --country Albania -t light_theme -W 20 -H 20
```
- Result: 6,030 × 6,030 pixels
- DPI: ~255 (excellent for print)
- Square format matches 60×60cm canvas perfectly

#### Test 2: Upscaled 25×25 inch render (after removing code limit)
```bash
python create_map_poster.py --city Tirana --country Albania -t light_theme -W 25 -H 25
```
- Result: 7,530 × 7,530 pixels
- DPI: ~301 (professional gold standard)
- **Recommended for 60×60cm print**

### Step 4: Code Modification
- Removed hard-coded 20-inch maximum limit in `create_map_poster.py` (lines 978-987)
- Now supports dimensions up to 25+ inches for high-resolution prints

---

## Final Recommendation for 60×60cm Leinwand Print

**Use 25×25 inch render with light_theme:**
- 7,530 × 7,530 pixels
- 301 DPI (perfect print quality)
- Square format (1:1) fills canvas entirely
- Golden background + blue roads + matching water = cohesive interior design
- Print-lifted colors ensure accurate reproduction

**Command:**
```bash
python create_map_poster.py --city Tirana --country Albania -t light_theme -W 25 -H 25
```

**File:** `posters/tirana_light_theme_20260508_142655.png`