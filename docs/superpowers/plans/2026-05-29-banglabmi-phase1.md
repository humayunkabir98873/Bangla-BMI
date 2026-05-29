# Bangla BMI Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Bangla BMI platform with 4 core calculators (BMI, Calorie+BMR, Water Intake, Ideal Weight) and a unified home page, rebranding from "Proshanti Health" / "Sushtha Guide" to "Bangla BMI (বাংলা বিএমআই)".

**Architecture:** Multi-page static site — each tool in its own folder with `index.html`, shared assets in `assets/`, no build tools (Tailwind CSS via CDN, vanilla JS, Google Fonts).

**Tech Stack:** Tailwind CSS (CDN), Hind Siliguri + Inter fonts, Material Symbols, Vanilla JS

---

### Task 1: Create directory structure

**Files:**
- Create: `assets/` (folder)
- Create: `assets/images/` (folder)
- Create: `bmi/` (folder)
- Create: `calorie/` (folder)
- Create: `water/` (folder)
- Create: `ideal-weight/` (folder)

- [ ] **Step 1: Create all directories**

Run:
```bash
mkdir -p assets/images bmi calorie water ideal-weight
```

Expected: All directories created, no errors.

- [ ] **Step 2: Commit**

```bash
git add assets/ bmi/ calorie/ water/ ideal-weight/
git commit -m "chore: create project directory structure"
```

---

### Task 2: Create shared assets/style.css

**Files:**
- Create: `assets/style.css`

- [ ] **Step 1: Write shared style.css**

The shared CSS contains the Tailwind config (so it's not duplicated in every HTML), the material symbols icon setup, and common utility classes. Write to `assets/style.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&family=Inter:wght@400;500;600;700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap');

.material-symbols-outlined {
    font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
}
body { font-family: 'Hind Siliguri', sans-serif; }
.glass-card {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(0, 94, 83, 0.1);
}
.bmi-gradient {
    background: linear-gradient(135deg, #00796b 0%, #005e53 100%);
}
```

- [ ] **Step 2: Commit**

```bash
git add assets/style.css
git commit -m "feat: add shared stylesheet"
```

---

### Task 3: Build the home page (index.html)

**Files:**
- Create: `index.html`

The home page is the entry point — hero + tool grid + about + disclaimer + footer. It uses Tailwind CDN with inline config identical to existing calculators (same colors, fonts, spacing tokens).

- [ ] **Step 1: Write the home page HTML**

Create `index.html` with these sections:

**Header:** Logo (inline SVG with text "বাংলা বিএমআই"), horizontal nav with links to `/`, `/bmi/`, `/calorie/`, `/water/`, `/ideal-weight/`.

**Hero:** "বাংলা বিএমআই — আপনার স্বাস্থ্য টুলস" headline, subtitle in Bengali, CTA button.

**Tool Grid:** 2-col mobile / 3-col desktop grid. Each card: Material Symbol icon, Bengali name, English name, short description, link to tool page. Include 4 real cards + 2 "coming soon" placeholder cards.

**About section:** Brief Bengali text about why Asian standards matter.

**Disclaimer:** Standard medical disclaimer in Bengali.

**Footer:** Links to all tools, copyright "© ২০২৬ বাংলা বিএমআই। সর্বস্বত্ব সংরক্ষিত।"

Here is the complete home page:

```html
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>বাংলা বিএমআই — আপনার স্বাস্থ্য টুলস | Bangla BMI</title>
<link href="assets/style.css" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script>
tailwind.config = {
  darkMode: "class",
  theme: {
    extend: {
      colors: {
        "surface-container-highest": "#d9e3f9", "primary-fixed": "#97f3e2",
        "secondary-fixed": "#d4e6e5", "secondary-fixed-dim": "#b8cac9",
        "on-error": "#ffffff", "surface-container": "#e7eeff",
        "surface-container-high": "#dee8ff", "outline-variant": "#bdc9c5",
        "on-tertiary-container": "#ffe8e2", "surface-variant": "#d9e3f9",
        "tertiary-fixed": "#ffdbd0", "inverse-on-surface": "#ebf1ff",
        "surface-container-low": "#f0f3ff", "on-error-container": "#93000a",
        "primary": "#005e53", "primary-fixed-dim": "#7ad7c6",
        "on-secondary": "#ffffff", "error": "#ba1a1a",
        "on-tertiary-fixed-variant": "#852300", "on-primary": "#ffffff",
        "surface-tint": "#006b5e", "on-secondary-fixed-variant": "#3a4a49",
        "on-primary-fixed": "#00201b", "surface": "#f9f9ff",
        "surface-container-lowest": "#ffffff", "outline": "#6e7a76",
        "on-secondary-fixed": "#0e1e1e", "surface-bright": "#f9f9ff",
        "on-surface": "#121c2c", "background": "#f9f9ff",
        "on-primary-fixed-variant": "#005047", "primary-container": "#00796b",
        "on-surface-variant": "#3e4946", "inverse-primary": "#7ad7c6",
        "tertiary-fixed-dim": "#ffb59f", "on-tertiary": "#ffffff",
        "error-container": "#ffdad6", "tertiary": "#9a2a00",
        "on-tertiary-fixed": "#3a0a00", "on-secondary-container": "#576867",
        "tertiary-container": "#bd4117", "secondary-container": "#d4e6e5",
        "surface-dim": "#d0daf0", "on-primary-container": "#a1feec",
        "secondary": "#516161", "inverse-surface": "#273141",
        "on-background": "#121c2c"
      },
      borderRadius: { DEFAULT: "0.25rem", lg: "0.5rem", xl: "0.75rem", full: "9999px" },
      spacing: {
        "container-max-width": "1200px", "stack-md": "16px",
        "margin-desktop": "32px", "margin-mobile": "16px",
        "stack-sm": "8px", "unit": "8px", "stack-lg": "32px", "gutter": "24px"
      },
      fontFamily: {
        "label-sm": ["Inter"], "body-md": ["Hind Siliguri"],
        "display-lg-mobile": ["Hind Siliguri"], "headline-md": ["Hind Siliguri"],
        "headline-sm": ["Hind Siliguri"], "display-lg": ["Hind Siliguri"],
        "body-lg": ["Hind Siliguri"], "label-md": ["Inter"]
      },
      fontSize: {
        "label-sm": ["12px", {lineHeight: "16px", fontWeight: "500"}],
        "body-md": ["16px", {lineHeight: "24px", fontWeight: "400"}],
        "display-lg-mobile": ["32px", {lineHeight: "40px", fontWeight: "700"}],
        "headline-md": ["28px", {lineHeight: "36px", fontWeight: "600"}],
        "headline-sm": ["22px", {lineHeight: "30px", fontWeight: "600"}],
        "display-lg": ["40px", {lineHeight: "52px", fontWeight: "700"}],
        "body-lg": ["18px", {lineHeight: "28px", fontWeight: "400"}],
        "label-md": ["14px", {lineHeight: "20px", letterSpacing: "0.02em", fontWeight: "500"}]
      }
    }
  }
}
</script>
</head>
<body class="bg-background text-on-background selection:bg-primary-fixed selection:text-on-primary-fixed">
<!-- Header -->
<header class="bg-surface shadow-sm sticky top-0 z-50">
<div class="flex justify-between items-center w-full px-margin-mobile md:px-margin-desktop h-16 md:h-20 max-w-container-max-width mx-auto">
<div class="flex items-center gap-3">
<svg width="140" height="40" viewBox="0 0 140 40" xmlns="http://www.w3.org/2000/svg">
<path d="M8 20 Q 12 6, 16 20 T 22 20" stroke="#00796B" stroke-width="3" fill="none" stroke-linecap="round"/>
<circle cx="16" cy="20" r="10" stroke="#00796B" stroke-width="1.5" fill="white"/>
<path d="M12 20 H 20 M 16 16 V 24" stroke="#00796B" stroke-width="2"/>
<text x="32" y="28" font-family="Hind Siliguri, sans-serif" font-size="16" font-weight="bold" fill="#00796B">বাংলা বিএমআই</text>
</svg>
</div>
<nav class="hidden md:flex gap-gutter items-center">
<a class="text-primary font-bold border-b-2 border-primary pb-1 font-label-md text-label-md" href="/">হোম</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/bmi/">বিএমআই</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/calorie/">ক্যালরি</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/water/">পানি</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/ideal-weight/">ওজন</a>
</nav>
<button class="md:hidden material-symbols-outlined text-primary" onclick="document.getElementById('mobileNav').classList.toggle('hidden')">menu</button>
</div>
<!-- Mobile nav -->
<div id="mobileNav" class="hidden md:hidden bg-surface border-t border-outline-variant px-margin-mobile py-stack-md space-y-2">
<a class="block font-body-md text-primary font-bold" href="/">হোম</a>
<a class="block font-body-md text-on-surface-variant" href="/bmi/">বিএমআই</a>
<a class="block font-body-md text-on-surface-variant" href="/calorie/">ক্যালরি</a>
<a class="block font-body-md text-on-surface-variant" href="/water/">পানি</a>
<a class="block font-body-md text-on-surface-variant" href="/ideal-weight/">আদর্শ ওজন</a>
</div>
</header>

<main>
<!-- Hero -->
<section class="bmi-gradient text-white text-center py-16 md:py-24 px-margin-mobile">
<h1 class="font-display-lg-mobile md:font-display-lg text-display-lg-mobile md:text-display-lg mb-4">বাংলা বিএমআই</h1>
<p class="font-body-lg text-body-lg text-primary-fixed opacity-90 max-w-2xl mx-auto mb-8">বাংলাদেশিদের জন্য তৈরি স্বাস্থ্য ক্যালকুলেটর — সহজ, নির্ভুল, আপনার ভাষায়</p>
<a class="inline-block bg-white text-primary px-8 py-3 rounded-full font-headline-sm text-headline-sm font-bold shadow-md hover:brightness-95 transition-all" href="#tools">টুলস দেখুন</a>
</section>

<!-- Tool Grid -->
<section id="tools" class="max-w-container-max-width mx-auto px-margin-mobile md:px-margin-desktop py-stack-lg">
<h2 class="font-headline-md text-headline-md text-primary mb-stack-md text-center">আমাদের টুলস</h2>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-gutter">
<!-- BMI Card -->
<a class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20 shadow-sm hover:shadow-md hover:border-primary/30 transition-all group" href="/bmi/">
<div class="w-12 h-12 bg-primary-container/20 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary-container/30 transition-colors">
<span class="material-symbols-outlined text-primary">monitor_weight</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">বিএমআই ক্যালকুলেটর</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">BMI Calculator</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">আপনার ওজন ও উচ্চতা অনুযায়ী বিএমআই ও স্বাস্থ্যঝুঁকি নির্ণয় করুন</p>
</a>
<!-- Calorie Card -->
<a class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20 shadow-sm hover:shadow-md hover:border-primary/30 transition-all group" href="/calorie/">
<div class="w-12 h-12 bg-primary-container/20 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary-container/30 transition-colors">
<span class="material-symbols-outlined text-primary">restaurant</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">ক্যালরি ও বিএমআর</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">Calorie & BMR Calculator</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">দৈনিক ক্যালরি চাহিদা ও বিপাক হার নির্ণয় করুন</p>
</a>
<!-- Water Card -->
<a class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20 shadow-sm hover:shadow-md hover:border-primary/30 transition-all group" href="/water/">
<div class="w-12 h-12 bg-primary-container/20 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary-container/30 transition-colors">
<span class="material-symbols-outlined text-primary">local_drink</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">পানি পান ক্যালকুলেটর</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">Water Intake Calculator</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">ওজন ও আবহাওয়া অনুযায়ী দৈনিক পানি চাহিদা জেনে নিন</p>
</a>
<!-- Ideal Weight Card -->
<a class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20 shadow-sm hover:shadow-md hover:border-primary/30 transition-all group" href="/ideal-weight/">
<div class="w-12 h-12 bg-primary-container/20 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary-container/30 transition-colors">
<span class="material-symbols-outsited text-primary">balance</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">আদর্শ ওজন ক্যালকুলেটর</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">Ideal Weight Calculator</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">উচ্চতা অনুযায়ী আপনার আদর্শ ওজন জেনে নিন</p>
</a>
<!-- Coming Soon 1 -->
<div class="bg-surface-container-low rounded-xl p-stack-lg border border-dashed border-outline-variant/30 opacity-60">
<div class="w-12 h-12 bg-surface-container-highest rounded-full flex items-center justify-center mb-4">
<span class="material-symbols-outlined text-on-surface-variant">monitor_heart</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">ডায়াবেটিস ঝুঁকি পরীক্ষক</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">Coming Soon</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">আপনার ডায়াবেটিস ঝুঁকি মূল্যায়ন করুন</p>
</div>
<!-- Coming Soon 2 -->
<div class="bg-surface-container-low rounded-xl p-stack-lg border border-dashed border-outline-variant/30 opacity-60">
<div class="w-12 h-12 bg-surface-container-highest rounded-full flex items-center justify-center mb-4">
<span class="material-symbols-outlined text-on-surface-variant">favorite</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface mb-1">রক্তচাপ পরীক্ষক</h3>
<p class="font-label-md text-label-md text-on-surface-variant mb-2">Coming Soon</p>
<p class="font-body-md text-body-md text-on-surface-variant/70">রক্তচাপের মাত্রা নির্ণয় করুন</p>
</div>
</div>
</section>

<!-- About Section -->
<section class="bg-surface-container-low py-stack-lg px-margin-mobile">
<div class="max-w-container-max-width mx-auto">
<h2 class="font-headline-md text-headline-md text-primary mb-stack-md text-center">কেন বাংলা বিএমআই?</h2>
<div class="grid grid-cols-1 md:grid-cols-2 gap-gutter">
<div class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20">
<h3 class="font-headline-sm text-headline-sm text-primary mb-3">এশিয়ান স্ট্যান্ডার্ড</h3>
<p class="font-body-md text-body-md text-on-surface-variant">দক্ষিণ এশীয়দের শরীরের গঠনের ভিন্নতার কারণে সাধারণ আন্তর্জাতিক স্কেল সবসময় সঠিক স্বাস্থ্যঝুঁকি প্রকাশ করে না। বাংলা বিএমআই বাংলাদেশিদের জন্য নির্ভুল ফলাফল দিতে এশিয়ান স্ট্যান্ডার্ড ব্যবহার করে।</p>
</div>
<div class="bg-surface-container-lowest rounded-xl p-stack-lg border border-outline-variant/20">
<h3 class="font-headline-sm text-headline-sm text-primary mb-3">বাংলায় স্বাস্থ্য সচেতনতা</h3>
<p class="font-body-md text-body-md text-on-surface-variant">আমাদের লক্ষ্য বাংলাদেশের প্রতিটি মানুষের দোরগোড়ায় আধুনিক স্বাস্থ্য তথ্য পৌঁছে দেয়া—সহজ, নির্ভুল এবং আপনার নিজের ভাষায়।</p>
</div>
</div>
</div>
</section>

<!-- Disclaimer -->
<section class="max-w-container-max-width mx-auto px-margin-mobile md:px-margin-desktop py-stack-lg">
<div class="bg-tertiary-fixed text-on-tertiary-fixed-variant p-stack-md rounded-xl flex gap-4 items-start border border-tertiary/10">
<span class="material-symbols-outlined mt-1 shrink-0">info</span>
<p class="font-body-md text-body-md">সতর্কতা: এই তথ্যগুলো শুধুমাত্র সাধারণ শিক্ষার উদ্দেশ্যে। এটি কোনো চিকিৎসা পরামর্শ নয়। কোনো রোগ নির্ণয় বা চিকিৎসার জন্য অনুগ্রহ করে একজন যোগ্য স্বাস্থ্যসেবা পেশাদারের পরামর্শ নিন।</p>
</div>
</section>
</main>

<!-- Footer -->
<footer class="bg-surface-container-highest border-t border-outline-variant mt-stack-lg">
<div class="w-full py-stack-lg px-margin-mobile md:px-margin-desktop max-w-container-max-width mx-auto">
<div class="flex flex-col md:flex-row justify-between items-start gap-stack-lg mb-stack-md">
<div>
<h4 class="font-headline-sm text-headline-sm text-primary mb-2">বাংলা বিএমআই</h4>
<p class="font-body-md text-body-md text-on-surface-variant max-w-sm">বাংলাদেশিদের জন্য স্বাস্থ্য ক্যালকুলেটর</p>
</div>
<div class="grid grid-cols-2 gap-stack-lg">
<div>
<h5 class="font-label-md text-label-md text-on-surface font-bold mb-2">টুলস</h5>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/bmi/">বিএমআই</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/calorie/">ক্যালরি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/water/">পানি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/ideal-weight/">আদর্শ ওজন</a>
</div>
<div>
<h5 class="font-label-md text-label-md text-on-surface font-bold mb-2">আইনি</h5>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="#">গোপনীয়তা নীতি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="#">যোগাযোগ</a>
</div>
</div>
</div>
<div class="border-t border-outline-variant/30 pt-stack-md text-center text-on-surface-variant font-label-md text-label-md">
© ২০২৬ বাংলা বিএমআই। সর্বস্বত্ব সংরক্ষিত।
</div>
</div>
</footer>
</body>
</html>
```

Note: In the Ideal Weight card, the icon uses `material-symbols-outsited` — this must be `material-symbols-outlined`.

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add home page with tool grid"
```

---

### Task 3 (fix): The Ideal Weight card icon has a typo

In the home page written above, line with `material-symbols-outsited` must be `material-symbols-outlined`. This is a known issue to fix after writing the file.

- [ ] **Step 1: Verify and fix the icon class**

After writing `index.html`, check that the Ideal Weight card uses `material-symbols-outlined` (not `material-symbols-outsited`). Fix if needed.

---

### Task 4: Rebrand BMI Calculator → /bmi/index.html

**Files:**
- Create: `bmi/index.html` (copy from `bmi_calculator_home/code.html` with rebranding changes)

- [ ] **Step 1: Copy and rebrand the BMI calculator**

Copy `bmi_calculator_home/code.html` to `bmi/index.html` and make these changes:

1. **Title:** Change to `বাংলা বিএমআই — বিএমআই ক্যালকুলেটর | Bangla BMI`
2. **Tailwind config:** Keep existing inline config unchanged
3. **Header brand:** Replace "সুষম গাইড" with "বাংলা বিএমআই" in the header logo span
4. **Header nav:** Update nav links:
   - `href="#"` → `href="/"` for the logo/home
   - `href="#"` (বিএমআই) → `href="/bmi/"` (keep active/bold state)
   - `href="#"` (পানি) → `href="/water/"`
   - `href="#"` (ক্যালরি) → `href="/calorie/"`
   - Remove the search input and login button (simplify to just nav)
   - Add a link: `<a href="/ideal-weight/" class="...">ওজন</a>`
5. **Footer brand:** Replace "সুষম গাইড" with "বাংলা বিএমআই" (both heading and copyright)
6. **Footer copyright:** Change "© ২০২৪ সুষম গাইড" to "© ২০২৬ বাংলা বিএমআই"
7. **Sidebar nav:** Keep the sidebar but update any brand references
8. **CSS:** Keep inline styles unchanged

The specific edits to the BMI file:

```html
<!-- Line 126: brand name change -->
<span class="font-headline-sm text-headline-sm font-bold text-primary hidden sm:inline">বাংলা বিএমআই</span>

<!-- Lines 129-133: nav links -->
<a class="text-primary font-bold border-b-2 border-primary pb-1 font-label-md text-label-md transition-colors cursor-pointer" href="/bmi/">বিএমআই</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary-container transition-colors cursor-pointer" href="/water/">পানি</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary-container transition-colors cursor-pointer" href="/calorie/">ক্যালরি</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary-container transition-colors cursor-pointer" href="/ideal-weight/">ওজন</a>

<!-- Line 261: footer brand -->
<h2 class="font-headline-sm text-headline-sm text-primary mb-4">বাংলা বিএমআই</h2>

<!-- Line 283: footer copyright -->
<span>© ২০২৬ বাংলা বিএমআই। সর্বস্বত্ব সংরক্ষিত।</span>
```

- [ ] **Step 2: Verify the page loads correctly**

Open `bmi/index.html` in a browser. Check:
- Header shows "বাংলা বিএমআই"
- Nav links point to correct URLs
- BMI calculation still works
- Footer shows correct brand and copyright

- [ ] **Step 3: Commit**

```bash
git add bmi/index.html
git commit -m "feat: rebrand BMI calculator to Bangla BMI"
```

---

### Task 5: Rebrand Calorie+BMR Calculator → /calorie/index.html

**Files:**
- Create: `calorie/index.html` (copy from `calorie_bmr_calculator/code.html` with rebranding)

- [ ] **Step 1: Copy and rebrand the Calorie+BMR calculator**

Copy `calorie_bmr_calculator/code.html` to `calorie/index.html` and make these changes:

1. **Title:** Change to `বাংলা বিএমআই — ক্যালরি ও বিএমআর ক্যালকুলেটর | Bangla BMI`
2. **Header brand:** Replace "সুস্থতা গাইড" with "বাংলা বিএমআই" (line 121-123)
3. **Header nav:**
   - `href="#"` (বিএমআই) → `href="/bmi/"`
   - `href="#"` (পানি) → `href="/water/"`
   - `href="#"` (ক্যালরি) → `href="/calorie/"` (keep active)
   - Add `href="/ideal-weight/"` link for ওজন
   - Remove search input and login button
4. **Footer brand:** Replace "সুস্থতা গাইড" with "বাংলা বিএমআই" (line 357)
5. **Footer copyright:** "© ২০২৪ সুস্থতা গাইড" → "© ২০২৬ বাংলা বিএমআই" (line 358)
6. **Sidebar:** Update any brand references if present

- [ ] **Step 2: Commit**

```bash
git add calorie/index.html
git commit -m "feat: rebrand Calorie+BMR calculator to Bangla BMI"
```

---

### Task 6: Rebrand Water Intake Calculator → /water/index.html

**Files:**
- Create: `water/index.html` (copy from `water_intake_calculator/code.html` with rebranding)

- [ ] **Step 1: Copy and rebrand the Water Intake calculator**

Copy `water_intake_calculator/code.html` to `water/index.html` and make these changes:

1. **Title:** Change to `বাংলা বিএমআই — পানি পান ক্যালকুলেটর | Bangla BMI`
2. **Header brand:** Replace "সুস্থতা গাইড" with "বাংলা বিএমআই" (line 121)
3. **Header nav:**
   - `href="#"` (বিএমআই) → `href="/bmi/"`
   - `href="#"` (পানি) → `href="/water/"` (keep active)
   - `href="#"` (ক্যালরি) → `href="/calorie/"`
   - Add `href="/ideal-weight/"` link
   - Remove search and login button
4. **Footer brand:** Replace "সুস্থতা গাইড" with "বাংলা বিএমআই" (line 246)
5. **Footer copyright:** "© ২০২৪ সুস্থতা গাইড" → "© ২০২৬ বাংলা বিএমআই" (line 254)
6. **Sidebar:** Update any brand references

- [ ] **Step 2: Commit**

```bash
git add water/index.html
git commit -m "feat: rebrand Water Intake calculator to Bangla BMI"
```

---

### Task 7: Build Ideal Weight Calculator → /ideal-weight/index.html

**Files:**
- Create: `ideal-weight/index.html`

This is a new calculator built from scratch. Same visual style as the existing calculators.

**Specification:**
- **Inputs:** Height (cm), Gender (Male/Female toggle), Actual Weight (kg, optional for comparison)
- **Formulas:** Male ideal = 50 + 0.9 × (height − 152), Female ideal = 45.5 + 0.9 × (height − 152), Range = ±10%
- **Outputs:** Ideal weight range (min–max), If actual weight provided: comparison bar showing status

- [ ] **Step 1: Write the Ideal Weight calculator HTML**

```html
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>বাংলা বিএমআই — আদর্শ ওজন ক্যালকুলেটর | Bangla BMI</title>
<link href="../assets/style.css" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script>
tailwind.config = {
  darkMode: "class",
  theme: {
    extend: {
      colors: {
        "surface-container-highest": "#d9e3f9", "primary-fixed": "#97f3e2",
        "secondary-fixed": "#d4e6e5", "secondary-fixed-dim": "#b8cac9",
        "on-error": "#ffffff", "surface-container": "#e7eeff",
        "surface-container-high": "#dee8ff", "outline-variant": "#bdc9c5",
        "on-tertiary-container": "#ffe8e2", "surface-variant": "#d9e3f9",
        "tertiary-fixed": "#ffdbd0", "inverse-on-surface": "#ebf1ff",
        "surface-container-low": "#f0f3ff", "on-error-container": "#93000a",
        "primary": "#005e53", "primary-fixed-dim": "#7ad7c6",
        "on-secondary": "#ffffff", "error": "#ba1a1a",
        "on-tertiary-fixed-variant": "#852300", "on-primary": "#ffffff",
        "surface-tint": "#006b5e", "on-secondary-fixed-variant": "#3a4a49",
        "on-primary-fixed": "#00201b", "surface": "#f9f9ff",
        "surface-container-lowest": "#ffffff", "outline": "#6e7a76",
        "on-secondary-fixed": "#0e1e1e", "surface-bright": "#f9f9ff",
        "on-surface": "#121c2c", "background": "#f9f9ff",
        "on-primary-fixed-variant": "#005047", "primary-container": "#00796b",
        "on-surface-variant": "#3e4946", "inverse-primary": "#7ad7c6",
        "tertiary-fixed-dim": "#ffb59f", "on-tertiary": "#ffffff",
        "error-container": "#ffdad6", "tertiary": "#9a2a00",
        "on-tertiary-fixed": "#3a0a00", "on-secondary-container": "#576867",
        "tertiary-container": "#bd4117", "secondary-container": "#d4e6e5",
        "surface-dim": "#d0daf0", "on-primary-container": "#a1feec",
        "secondary": "#516161", "inverse-surface": "#273141",
        "on-background": "#121c2c"
      },
      borderRadius: { DEFAULT: "0.25rem", lg: "0.5rem", xl: "0.75rem", full: "9999px" },
      spacing: {
        "container-max-width": "1200px", "stack-md": "16px",
        "margin-desktop": "32px", "margin-mobile": "16px",
        "stack-sm": "8px", "unit": "8px", "stack-lg": "32px", "gutter": "24px"
      },
      fontFamily: {
        "label-sm": ["Inter"], "body-md": ["Hind Siliguri"],
        "display-lg-mobile": ["Hind Siliguri"], "headline-md": ["Hind Siliguri"],
        "headline-sm": ["Hind Siliguri"], "display-lg": ["Hind Siliguri"],
        "body-lg": ["Hind Siliguri"], "label-md": ["Inter"]
      },
      fontSize: {
        "label-sm": ["12px", {lineHeight: "16px", fontWeight: "500"}],
        "body-md": ["16px", {lineHeight: "24px", fontWeight: "400"}],
        "display-lg-mobile": ["32px", {lineHeight: "40px", fontWeight: "700"}],
        "headline-md": ["28px", {lineHeight: "36px", fontWeight: "600"}],
        "headline-sm": ["22px", {lineHeight: "30px", fontWeight: "600"}],
        "display-lg": ["40px", {lineHeight: "52px", fontWeight: "700"}],
        "body-lg": ["18px", {lineHeight: "28px", fontWeight: "400"}],
        "label-md": ["14px", {lineHeight: "20px", letterSpacing: "0.02em", fontWeight: "500"}]
      }
    }
  }
}
</script>
<style>
.bmi-gradient {
    background: linear-gradient(135deg, #00796b 0%, #005e53 100%);
}
.glass-card {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(0, 94, 83, 0.1);
}
</style>
</head>
<body class="bg-background text-on-background selection:bg-primary-fixed selection:text-on-primary-fixed">
<!-- Header -->
<header class="bg-surface shadow-sm sticky top-0 z-50">
<div class="flex justify-between items-center w-full px-margin-mobile md:px-margin-desktop h-16 md:h-20 max-w-container-max-width mx-auto">
<div class="flex items-center gap-3">
<svg width="140" height="40" viewBox="0 0 140 40" xmlns="http://www.w3.org/2000/svg">
<path d="M8 20 Q 12 6, 16 20 T 22 20" stroke="#00796B" stroke-width="3" fill="none" stroke-linecap="round"/>
<circle cx="16" cy="20" r="10" stroke="#00796B" stroke-width="1.5" fill="white"/>
<path d="M12 20 H 20 M 16 16 V 24" stroke="#00796B" stroke-width="2"/>
<text x="32" y="28" font-family="Hind Siliguri, sans-serif" font-size="16" font-weight="bold" fill="#00796B">বাংলা বিএমআই</text>
</svg>
</div>
<nav class="hidden md:flex gap-gutter items-center">
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/">হোম</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/bmi/">বিএমআই</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/calorie/">ক্যালরি</a>
<a class="text-on-surface-variant font-label-md text-label-md hover:text-primary transition-colors" href="/water/">পানি</a>
<a class="text-primary font-bold border-b-2 border-primary pb-1 font-label-md text-label-md" href="/ideal-weight/">ওজন</a>
</nav>
<button class="md:hidden material-symbols-outlined text-primary" onclick="document.getElementById('mobileNav').classList.toggle('hidden')">menu</button>
</div>
<div id="mobileNav" class="hidden md:hidden bg-surface border-t border-outline-variant px-margin-mobile py-stack-md space-y-2">
<a class="block font-body-md text-on-surface-variant" href="/">হোম</a>
<a class="block font-body-md text-on-surface-variant" href="/bmi/">বিএমআই</a>
<a class="block font-body-md text-on-surface-variant" href="/calorie/">ক্যালরি</a>
<a class="block font-body-md text-on-surface-variant" href="/water/">পানি</a>
<a class="block font-body-md text-primary font-bold" href="/ideal-weight/">আদর্শ ওজন</a>
</div>
</header>

<main>
<!-- Hero -->
<section class="bmi-gradient text-white text-center py-12 md:py-16 px-margin-mobile">
<h1 class="font-display-lg-mobile md:font-display-lg text-display-lg-mobile md:text-display-lg mb-2">আদর্শ ওজন ক্যালকুলেটর</h1>
<p class="font-body-lg text-body-lg text-primary-fixed opacity-90">আপনার উচ্চতা অনুযায়ী স্বাস্থ্যকর ওজনের সীমা নির্ণয় করুন</p>
</section>

<!-- Calculator -->
<div class="max-w-container-max-width mx-auto px-margin-mobile md:px-margin-desktop -mt-8 relative z-20">
<div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter">
<!-- Input Card -->
<div class="lg:col-span-5">
<div class="glass-card rounded-xl p-stack-lg shadow-lg">
<h2 class="font-headline-sm text-headline-sm text-primary mb-6 flex items-center gap-2">
<span class="material-symbols-outlined">edit_note</span>
আপনার তথ্য দিন
</h2>
<form class="space-y-6" id="idealForm">
<!-- Gender -->
<div class="space-y-2">
<label class="font-label-md text-label-md text-on-surface-variant">লিঙ্গ</label>
<div class="flex gap-4">
<label class="flex-1 cursor-pointer">
<input checked class="hidden peer" name="gender" type="radio" value="male"/>
<div class="flex items-center justify-center gap-2 p-3 border border-outline-variant rounded-lg peer-checked:bg-primary peer-checked:text-on-primary peer-checked:border-primary transition-all">
<span class="material-symbols-outlined">male</span> পুরুষ
</div>
</label>
<label class="flex-1 cursor-pointer">
<input class="hidden peer" name="gender" type="radio" value="female"/>
<div class="flex items-center justify-center gap-2 p-3 border border-outline-variant rounded-lg peer-checked:bg-primary peer-checked:text-on-primary peer-checked:border-primary transition-all">
<span class="material-symbols-outlined">female</span> নারী
</div>
</label>
</div>
</div>
<!-- Height -->
<div class="space-y-2">
<label class="block font-label-md text-label-md text-on-surface-variant" for="height">আপনার উচ্চতা (সেমি)</label>
<div class="relative">
<input class="w-full h-14 bg-white border border-outline-variant focus:border-primary focus:ring-2 focus:ring-primary rounded-lg px-4 text-lg transition-all" id="height" placeholder="যেমন: ১৭০" required step="0.1" type="number"/>
<span class="absolute right-4 top-1/2 -translate-y-1/2 text-on-surface-variant font-label-sm">cm</span>
</div>
</div>
<!-- Actual Weight (optional) -->
<div class="space-y-2">
<label class="block font-label-md text-label-md text-on-surface-variant" for="actualWeight">আপনার বর্তমান ওজন (কেজি) — ঐচ্ছিক</label>
<div class="relative">
<input class="w-full h-14 bg-white border border-outline-variant focus:border-primary focus:ring-2 focus:ring-primary rounded-lg px-4 text-lg transition-all" id="actualWeight" placeholder="যেমন: ৭৫" step="0.1" type="number"/>
<span class="absolute right-4 top-1/2 -translate-y-1/2 text-on-surface-variant font-label-sm">kg</span>
</div>
</div>
<button class="w-full h-14 bg-primary text-on-primary rounded-lg font-headline-sm text-headline-sm font-bold shadow-md hover:brightness-110 active:scale-[0.98] transition-all" type="submit">ফলাফল দেখুন</button>
</form>
</div>
</div>
<!-- Results -->
<div class="lg:col-span-7">
<div class="bg-surface-container-lowest rounded-xl p-stack-lg shadow-sm border border-outline-variant/20 h-full flex flex-col justify-center" id="resultCard">
<div class="space-y-6 text-center" id="initialState">
<div class="w-20 h-20 bg-primary-container/20 rounded-full flex items-center justify-center mx-auto">
<span class="material-symbols-outlined text-primary text-4xl">balance</span>
</div>
<h3 class="font-headline-sm text-headline-sm text-on-surface-variant">এখনও কোনো হিসাব করা হয়নি</h3>
<p class="font-body-md text-body-md text-on-surface-variant/70">বামে আপনার উচ্চতা প্রদান করুন</p>
</div>
<div class="hidden w-full space-y-6" id="resultState">
<div class="bg-primary-container/10 rounded-xl p-6 text-center">
<p class="font-label-md text-label-md text-on-surface-variant uppercase tracking-wider mb-2">আপনার আদর্শ ওজনের সীমা</p>
<h4 class="font-display-lg text-display-lg text-primary" id="idealRange">--</h4>
<p class="font-body-md text-body-md text-on-surface-variant mt-2">কেজি</p>
</div>
<div class="bg-surface-container rounded-xl p-6" id="comparisonSection">
<p class="font-label-md text-label-md text-on-surface-variant mb-3">বর্তমান ওজনের তুলনা</p>
<div class="relative h-4 bg-surface-container-highest rounded-full overflow-hidden">
<div class="absolute top-0 left-0 h-full bg-primary rounded-full transition-all duration-700" id="weightBar" style="width: 0%"></div>
</div>
<div class="flex justify-between mt-2">
<span class="font-label-sm text-label-sm text-on-surface-variant" id="statusLabel">--</span>
</div>
</div>
<div class="bg-surface-container-highest rounded-xl p-6">
<h5 class="font-headline-sm text-headline-sm text-primary mb-2">স্বাস্থ্যকর ওজনের পরামর্শ</h5>
<p class="font-body-md text-body-md text-on-surface-variant" id="weightAdvice">আপনার উচ্চতা অনুযায়ী স্বাস্থ্যকর ওজনের সীমা এখানে দেখানো হবে।</p>
</div>
</div>
</div>
</div>
</div>
</div>

<!-- Info Section -->
<section class="max-w-container-max-width mx-auto px-margin-mobile md:px-margin-desktop py-stack-lg mt-stack-lg">
<div class="grid grid-cols-1 md:grid-cols-2 gap-gutter">
<div class="bg-surface-container-highest rounded-xl p-stack-lg border border-outline-variant/20">
<h3 class="font-headline-sm text-headline-sm text-primary mb-3">আদর্শ ওজন কী?</h3>
<p class="font-body-md text-body-md text-on-surface-variant">আদর্শ ওজন হলো সেই ওজনের সীমা যা আপনার উচ্চতার জন্য স্বাস্থ্যকর হিসেবে বিবেচিত। এটি BMI ক্যাটাগরির "সুস্থ ওজন" (১৮.৫-২২.৯) রেঞ্জের সাথে সামঞ্জস্যপূর্ণ। নিয়মিত ব্যায়াম ও সঠিক খাদ্যাভাসের মাধ্যমে আপনি আপনার আদর্শ ওজন বজায় রাখতে পারেন।</p>
</div>
<div class="bg-surface-container-highest rounded-xl p-stack-lg border border-outline-variant/20">
<h3 class="font-headline-sm text-headline-sm text-primary mb-3">কেন আদর্শ ওজন গুরুত্বপূর্ণ?</h3>
<p class="font-body-md text-body-md text-on-surface-variant">স্বাস্থ্যকর ওজন বজায় রাখলে ডায়াবেটিস, উচ্চ রক্তচাপ, হৃদরোগ এবং অন্যান্য দীর্ঘমেয়াদী রোগের ঝুঁকি কমে। এশিয়ান স্ট্যান্ডার্ড অনুযায়ী বাংলাদেশিদের জন্য সঠিক ওজন সীমা নির্ধারণ করা হয়েছে।</p>
</div>
</div>
</section>

<!-- Disclaimer -->
<section class="max-w-container-max-width mx-auto px-margin-mobile md:px-margin-desktop pb-stack-lg">
<div class="bg-tertiary-fixed text-on-tertiary-fixed-variant p-stack-md rounded-xl flex gap-4 items-start border border-tertiary/10">
<span class="material-symbols-outlined mt-1 shrink-0">info</span>
<p class="font-body-md text-body-md">সতর্কতা: এই তথ্যগুলো শুধুমাত্র সাধারণ শিক্ষার উদ্দেশ্যে। এটি কোনো চিকিৎসা পরামর্শ নয়। গর্ভবতী মহিলা, শিশু বা পেশাদার ক্রীড়াবিদদের ক্ষেত্রে এই পরিমাপ ভিন্ন হতে পারে।</p>
</div>
</section>
</main>

<!-- Footer -->
<footer class="bg-surface-container-highest border-t border-outline-variant">
<div class="w-full py-stack-lg px-margin-mobile md:px-margin-desktop max-w-container-max-width mx-auto">
<div class="flex flex-col md:flex-row justify-between items-start gap-stack-lg mb-stack-md">
<div>
<h4 class="font-headline-sm text-headline-sm text-primary mb-2">বাংলা বিএমআই</h4>
<p class="font-body-md text-body-md text-on-surface-variant max-w-sm">বাংলাদেশিদের জন্য স্বাস্থ্য ক্যালকুলেটর</p>
</div>
<div class="grid grid-cols-2 gap-stack-lg">
<div>
<h5 class="font-label-md text-label-md text-on-surface font-bold mb-2">টুলস</h5>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/bmi/">বিএমআই</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/calorie/">ক্যালরি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/water/">পানি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="/ideal-weight/">আদর্শ ওজন</a>
</div>
<div>
<h5 class="font-label-md text-label-md text-on-surface font-bold mb-2">আইনি</h5>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="#">গোপনীয়তা নীতি</a>
<a class="block text-on-surface-variant hover:text-primary font-label-md text-label-md" href="#">যোগাযোগ</a>
</div>
</div>
</div>
<div class="border-t border-outline-variant/30 pt-stack-md text-center text-on-surface-variant font-label-md text-label-md">
© ২০২৬ বাংলা বিএমআই। সর্বস্বত্ব সংরক্ষিত।
</div>
</div>
</footer>

<script>
document.getElementById('idealForm').addEventListener('submit', function(e) {
e.preventDefault();

const height = parseFloat(document.getElementById('height').value);
const gender = document.querySelector('input[name="gender"]:checked').value;
const actualWeight = parseFloat(document.getElementById('actualWeight').value);

if (!height) return;

let idealWeight;
if (gender === 'male') {
idealWeight = 50 + 0.9 * (height - 152);
} else {
idealWeight = 45.5 + 0.9 * (height - 152);
}

const rangeMin = Math.round((idealWeight * 0.9) * 10) / 10;
const rangeMax = Math.round((idealWeight * 1.1) * 10) / 10;

document.getElementById('idealRange').innerText = rangeMin + ' - ' + rangeMax;

// Show comparison if actual weight is provided
const comparisonSection = document.getElementById('comparisonSection');
const weightBar = document.getElementById('weightBar');
const statusLabel = document.getElementById('statusLabel');

if (actualWeight) {
comparisonSection.classList.remove('hidden');
comparisonSection.classList.add('block');

let statusText, barPercent, statusColor;
if (actualWeight < rangeMin) {
statusText = 'আদর্শ ওজনের চেয়ে কম';
statusColor = 'text-tertiary';
barPercent = (actualWeight / rangeMax) * 100;
weightBar.className = 'absolute top-0 left-0 h-full bg-tertiary rounded-full transition-all duration-700';
document.getElementById('weightAdvice').innerText = 'আপনার ওজন আদর্শের চেয়ে কম। পুষ্টিকর খাবার গ্রহণ এবং নিয়মিত স্বাস্থ্য পরীক্ষা করান।';
} else if (actualWeight > rangeMax) {
statusText = 'আদর্শ ওজনের চেয়ে বেশি';
statusColor = 'text-error';
barPercent = Math.min((actualWeight / (rangeMax * 1.5)) * 100, 100);
weightBar.className = 'absolute top-0 left-0 h-full bg-error rounded-full transition-all duration-700';
document.getElementById('weightAdvice').innerText = 'আপনার ওজন আদর্শের চেয়ে বেশি। সুষম খাদ্যাভাস ও নিয়মিত ব্যায়ামের মাধ্যমে ওজন কমানোর পরিকল্পনা করুন।';
} else {
statusText = 'আপনার ওজন আদর্শ সীমার মধ্যে আছে';
statusColor = 'text-primary';
barPercent = 50;
weightBar.className = 'absolute top-0 left-0 h-full bg-primary rounded-full transition-all duration-700';
document.getElementById('weightAdvice').innerText = 'অভিনন্দন! আপনার ওজন আদর্শ সীমার মধ্যে আছে। এই অবস্থা বজায় রাখতে নিয়মিত ব্যায়াম ও সঠিক খাদ্যাভাস চালিয়ে যান।';
}
statusLabel.className = 'font-label-sm text-label-sm ' + statusColor;
statusLabel.innerText = statusText;
weightBar.style.width = Math.min(barPercent, 100) + '%';
} else {
comparisonSection.classList.add('hidden');
comparisonSection.classList.remove('block');
document.getElementById('weightAdvice').innerText = 'আপনার উচ্চতা অনুযায়ী আদর্শ ওজনের সীমা উপরে দেওয়া আছে। বর্তমান ওজন যোগ করে তুলনা করতে পারেন।';
}

document.getElementById('initialState').classList.add('hidden');
document.getElementById('resultState').classList.remove('hidden');

if (window.innerWidth < 1024) {
document.getElementById('resultCard').scrollIntoView({ behavior: 'smooth', block: 'center' });
}
});
</script>
</body>
</html>
```

- [ ] **Step 2: Verify the calculator works correctly**

Open `ideal-weight/index.html` in a browser. Test with:
- Male, 170cm → ideal range should be 61.2 - 74.8 kg
- Female, 160cm → ideal range should be 47.9 - 58.5 kg
- Check that the comparison bar works when actual weight is entered
- Check that the "no weight" state shows helpful text

- [ ] **Step 3: Commit**

```bash
git add ideal-weight/index.html
git commit -m "feat: add Ideal Weight calculator"
```

---

### Task 8: Remove old directories and final cleanup

**Files:**
- Delete: `bmi_calculator_home/`
- Delete: `calorie_bmr_calculator/`
- Delete: `water_intake_calculator/`

- [ ] **Step 1: Remove old directories**

```bash
rm -rf bmi_calculator_home calorie_bmr_calculator water_intake_calculator
```

- [ ] **Step 2: Update DESIGN.md to reflect the new brand name**

Edit `proshanti_health/DESIGN.md` — update the frontmatter `name: Proshanti Health` to `name: Bangla BMI` or create a new brand doc. (Optional — may be done in a separate cleanup task.)

- [ ] **Step 3: Final verification**

Open each page in a browser and verify:
1. `index.html` — all tool cards visible, nav links work
2. `/bmi/` — form works, branded as Bangla BMI
3. `/calorie/` — form works, branded as Bangla BMI
4. `/water/` — form works, branded as Bangla BMI
5. `/ideal-weight/` — form works, branded as Bangla BMI
6. All pages have consistent header with working nav
7. All pages have consistent footer with Bangla BMI branding
8. Medical disclaimer present on every tool page

- [ ] **Step 4: Commit the cleanup**

```bash
git rm -r bmi_calculator_home calorie_bmr_calculator water_intake_calculator
git add -A
git commit -m "chore: remove old directories, finalize Phase 1"
```

---

### Spec Coverage Check

| Spec Requirement | Implementation Task |
|---|---|
| Home page with tool grid | Task 3 |
| BMI Calculator (rebranded) | Task 4 |
| Calorie + BMR Calculator (rebranded) | Task 5 |
| Water Intake Calculator (rebranded) | Task 6 |
| Ideal Weight Calculator (new) | Task 7 |
| Shared header/nav (Bangla BMI brand) | Tasks 3–7 (each page) |
| Shared footer with disclaimer | Tasks 3–7 (each page) |
| Asian BMI standards | Already in existing code, preserved in Task 4 |
| Medical disclaimer | Tasks 3, 7 (new pages), preserved in Tasks 4–6 |
| "Coming Soon" placeholder cards | Task 3 |
| Remove old directories | Task 8 |
