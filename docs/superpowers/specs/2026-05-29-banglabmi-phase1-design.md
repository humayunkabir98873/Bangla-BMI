# Bangla BMI Phase 1: Core Calculators

> **Brand:** Bangla BMI (বাংলা বিএমআই)
> **Design System:** Based on Proshanti Health DESIGN.md (colors, typography, spacing, components) — rebranded from "Proshanti Health" to "Bangla BMI"
> **Tech Stack:** Tailwind CSS (CDN), Google Fonts (Hind Siliguri + Inter), Material Symbols, Vanilla JS
> **Architecture:** Multi-page static site with shared assets

## 1. Site Architecture

```
banglabmi/
├── index.html                  # Home page — tool grid, hero, about, disclaimer
├── assets/
│   ├── style.css               # Shared custom styles (rebranded)
│   └── images/                 # Hero images, tool icons
├── bmi/
│   └── index.html              # BMI Calculator (rebranded from bmi_calculator_home)
├── water/
│   └── index.html              # Water Intake Calculator (rebranded)
├── calorie/
│   └── index.html              # Calorie (TDEE) + BMR Calculator (rebranded)
├── ideal-weight/
│   └── index.html              # Ideal Weight Calculator (new build)
└── CNAME                       # Custom domain (optional)
```

**Key decisions:**
- Each tool = folder with `index.html` — clean `/tool-name/` URLs
- No build tools — pure HTML + CDN dependencies
- Shared header/footer/nav copied consistently across all pages
- Existing calculator folders (`bmi_calculator_home/`, `calorie_bmr_calculator/`, `water_intake_calculator/`) are replaced by the new structure

## 2. Brand Identity

### Name Change

| Element | Old Value | New Value |
|---|---|---|
| Site title | Proshanti Health / Sushtha Guide | **Bangla BMI (বাংলা বিএমআই)** |
| Logo | Leaf/heartbeat SVG in teal | Same SVG, updated text to "Bangla BMI" |
| Tagline | — | "আপনার স্বাস্থ্য, আমাদের গাইড" (Your Health, Our Guide) |
| Domain | — | TBD |

### Design System (inherited from Proshanti Health/DESIGN.md)

All existing design tokens are preserved:
- **Primary:** `#00796B` (Deep Teal)
- **Secondary:** `#E0F2F1` (Soft Mint)
- **Accent:** `#FF7043` (Vibrant Coral)
- **Neutral:** `#2D3748` (Deep Slate)
- **Fonts:** Hind Siliguri (Bengali) + Inter (numbers/labels)
- **Spacing:** 8px base grid
- **Shapes:** 8px default radius, 16px large, 100px pill
- **Elevation:** 3-level tonal layer system

## 3. Home Page (index.html)

### Sections

1. **Hero Banner**
   - Bangla BMI logo (left) + horizontal nav (right)
   - Headline: "বাংলা বিএমআই — আপনার স্বাস্থ্য টুলস" (Bangla BMI — Your Health Tools)
   - Subheadline: "বাংলাদেশিদের জন্য তৈরি স্বাস্থ্য ক্যালকুলেটর" (Health calculators made for Bangladeshis)
   - CTA: "টুলস দেখুন" (View Tools)

2. **Tool Grid** (responsive 2-col mobile / 3-col desktop)
   Each card contains:
   - Material Symbol icon (e.g., `calculate`, `local_drink`, `monitor_heart`)
   - Bengali name (e.g., "বিএমআই ক্যালকুলেটর")
   - English name (e.g., "BMI Calculator")
   - Short description (1 line Bengali)
   - Link to `tool-name/`

   **Phase 1 cards:**
   - BMI Calculator (বিএমআই ক্যালকুলেটর)
   - Calorie & BMR Calculator (ক্যালোরি ও বিএমআর ক্যালকুলেটর)
   - Water Intake Calculator (পানি পান ক্যালকুলেটর)
   - Ideal Weight Calculator (আদর্শ ওজন ক্যালকুলেটর)
   - "আরও টুলস আসছে..." (More tools coming soon) — placeholder cards for tools not yet built

3. **About Section**
   - Why Asian-specific BMI standards matter
   - Brief explanation of each tool's purpose
   - All content in Bengali

4. **Disclaimer**
   - Standard medical disclaimer in Bengali: "এই তথ্যগুলো শুধুমাত্র সাধারণ শিক্ষার উদ্দেশ্যে। এটি কোনো চিকিৎসা পরামর্শ নয়।"

5. **Footer**
   - Site links: Home, BMI, Calorie, Water, Ideal Weight
   - Privacy policy link
   - Copyright: © 2026 Bangla BMI

### Navigation (Shared Across All Pages)

Horizontal nav bar with links:
- **Home** (`/`) — Bangla BMI logo
- **BMI** (`/bmi/`)
- **Calorie & BMR** (`/calorie/`)
- **Water** (`/water/`)
- **Ideal Weight** (`/ideal-weight/`)

On mobile: hamburger menu with slide-out drawer.

## 4. Tool Page Template

Every tool page follows this layout:

```
┌─────────────────────────────────────────┐
│ HEADER (logo + horizontal nav)          │
├─────────────────────┬───────────────────┤
│                     │                   │
│  CALCULATOR CARD    │  RESULT CARD      │
│  ┌─────────────┐    │  ┌─────────────┐  │
│  │ Weight: [  ] │    │  │ Score: 22.5 │  │
│  │ Height: [  ] │    │  │ Healthy    │  │
│  │ [Calculate]  │    │  │ Risk: Low  │  │
│  └─────────────┘    │  └─────────────┘  │
│                     │                   │
├─────────────────────┴───────────────────┤
│ INFO SECTION (Bengali educational text) │
├─────────────────────────────────────────┤
│ FAQ (3-5 common questions)              │
├─────────────────────────────────────────┤
│ DISCLAIMER                              │
├─────────────────────────────────────────┤
│ FOOTER                                  │
└─────────────────────────────────────────┘
```

- On desktop (≥768px): two-column layout — calculator card (sticky) on left, results on right
- On mobile (<768px): single column — calculator on top, results below

## 5. Existing Calculator Rebranding

### BMI Calculator (`/bmi/`)
- **Source:** `bmi_calculator_home/code.html`
- **Changes required:**
  - Replace "Sushtha Guide" / "Proshanti Health" references with "Bangla BMI"
  - Update nav links to point to new `/tool-name/` URLs
  - Ensure header/footer match shared template
  - Ensure Asian BMI standards: <18.5, 18.5–22.9, 23–27.4, ≥27.5
  - Bengali health advice already implemented

### Calorie + BMR Calculator (`/calorie/`)
- **Source:** `calorie_bmr_calculator/code.html`
- **Changes required:**
  - Same rebranding: "Bangla BMI" header, new nav links
  - Keep Mifflin-St Jeor equations for BMR
  - Keep TDEE with 5 activity levels
  - Keep weight loss/gain calorie breakdowns

### Water Intake Calculator (`/water/`)
- **Source:** `water_intake_calculator/code.html`
- **Changes required:**
  - Same rebranding
  - Keep formula: base 35ml/kg + activity + weather adjustments
  - Keep animated water-fill visualization

## 6. Ideal Weight Calculator (New Build)

**Location:** `/ideal-weight/index.html`

**Inputs:**
- Height (cm) — number input with range 100–250
- Gender — Male/Female toggle with icons
- Actual weight (kg) — optional number input for comparison

**Outputs:**
- **Ideal weight range** (min–max kg) based on Asian-adjusted Devine formula
- **If actual weight provided:** comparison bar showing where current weight falls relative to ideal range
- Color-coded status: Under ideal / In range / Over ideal

**Formulas:**
- Male ideal weight: `50 + 0.9 × (height_cm − 152)`
- Female ideal weight: `45.5 + 0.9 × (height_cm − 152)`
- Healthy range: ±10% of ideal weight
- All values rounded to 1 decimal place

**UI States:**
- Initial state: empty inputs, "ফলাফল দেখুন" button disabled until height entered
- Result state: display ideal range card, optional comparison bar
- Error state: invalid/out-of-range inputs show inline Bengali error messages

## 7. Phase 1 Boundaries (What NOT to Build)

The following features are explicitly **out of scope** for Phase 1:
- Diabetes Risk Checker
- Blood Pressure Checker
- Sleep Calculator
- Heart Age Calculator
- Child Dose Calculator
- Pregnancy tools
- Medicine tools
- Child Health tools
- Bangladeshi Food Database
- Ramadan Tools
- Dengue Tools
- Health Score System

These will be addressed in Phase 2+.

## 8. Testing & Verification

- All calculator formulas produce correct outputs (verify with known test cases)
- Navigation links work across all pages
- Home page tool grid is responsive (mobile, tablet, desktop)
- All pages use consistent header/footer
- Bengali text renders correctly with Hind Siliguri font
- Medical disclaimer present on every tool page
- No broken images or missing icons
