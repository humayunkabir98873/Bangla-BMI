---
name: Proshanti Health
colors:
  surface: '#f9f9ff'
  surface-dim: '#d0daf0'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d9e3f9'
  on-surface: '#121c2c'
  on-surface-variant: '#3e4946'
  inverse-surface: '#273141'
  inverse-on-surface: '#ebf1ff'
  outline: '#6e7a76'
  outline-variant: '#bdc9c5'
  surface-tint: '#006b5e'
  primary: '#005e53'
  on-primary: '#ffffff'
  primary-container: '#00796b'
  on-primary-container: '#a1feec'
  inverse-primary: '#7ad7c6'
  secondary: '#516161'
  on-secondary: '#ffffff'
  secondary-container: '#d4e6e5'
  on-secondary-container: '#576867'
  tertiary: '#9a2a00'
  on-tertiary: '#ffffff'
  tertiary-container: '#bd4117'
  on-tertiary-container: '#ffe8e2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#97f3e2'
  primary-fixed-dim: '#7ad7c6'
  on-primary-fixed: '#00201b'
  on-primary-fixed-variant: '#005047'
  secondary-fixed: '#d4e6e5'
  secondary-fixed-dim: '#b8cac9'
  on-secondary-fixed: '#0e1e1e'
  on-secondary-fixed-variant: '#3a4a49'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#ffb59f'
  on-tertiary-fixed: '#3a0a00'
  on-tertiary-fixed-variant: '#852300'
  background: '#f9f9ff'
  on-background: '#121c2c'
  surface-variant: '#d9e3f9'
typography:
  display-lg:
    fontFamily: Hind Siliguri
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 52px
  display-lg-mobile:
    fontFamily: Hind Siliguri
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Hind Siliguri
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-sm:
    fontFamily: Hind Siliguri
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
  body-lg:
    fontFamily: Hind Siliguri
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hind Siliguri
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max-width: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is engineered to evoke a sense of professional reliability, clinical precision, and local accessibility for the Bangladeshi health sector. The brand personality is "The Trusted Guide"—expert yet approachable, modern yet culturally resonant. 

The aesthetic follows a **Corporate / Modern** direction with a focus on high legibility and structured information architecture. It avoids clinical coldness by utilizing soft background tints and friendly, rounded UI elements. The interface emphasizes clarity to ensure users of varying digital literacy can navigate medical information, health calculators, and appointment systems without friction. The emotional response should be one of "Proshanti" (Tranquility)—reducing the anxiety often associated with healthcare through organized, calm, and predictable design patterns.

## Colors

The palette is anchored in medical professionalism and local cultural associations with health and vitality.

- **Primary (#00796B):** A Deep Teal used for headers, primary buttons, and active states. It represents stability and medical authority.
- **Secondary (#E0F2F1):** A Soft Mint used for large surface areas, background sections, and subtle highlights to reduce visual fatigue.
- **Accent (#FF7043):** A Vibrant Coral reserved strictly for Call-to-Actions (CTAs), critical alerts, and high-priority notifications. Its warmth contrasts sharply against the teal to drive conversion.
- **Neutral (#2D3748):** A Deep Slate used for primary text and iconography to ensure high contrast and maximum readability on light backgrounds.
- **Success/Error:** Use standard semantic greens and reds, slightly desaturated to match the professional tone.

## Typography

This design system prioritizes Bengali script legibility using **Hind Siliguri** for all primary content. Hind Siliguri’s clean terminals and open counters make it ideal for health information. **Inter** is used as a secondary font for numerical data, English labels, and technical metadata to provide a systematic, clean contrast.

- **Scale:** Headlines utilize a generous scale to establish a clear hierarchy in long-form medical articles.
- **Line Height:** Bengali characters require slightly more vertical breathing room than Latin characters; a minimum 1.5x line height is maintained for body text.
- **Weight:** Bold weights (700) are reserved for primary titles, while Medium (500) and Semi-bold (600) are used for sub-headers and button labels.

## Layout & Spacing

The system uses an **8px base grid** to ensure consistency across all components.

- **Grid:** A 12-column fluid grid for desktop and a 4-column grid for mobile.
- **Card-Based Architecture:** Information is encapsulated in cards to handle the "modular" nature of health portals (calculators, doctor profiles, lab results).
- **Margins:** 16px lateral margins on mobile ensure content doesn't feel cramped, expanding to 32px on desktop to allow the primary teal headers to feel expansive.
- **Sectioning:** Deep vertical rhythm (32px - 64px) is used to separate different health modules (e.g., separating a BMI calculator from a list of nearby hospitals).

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Ambient Shadows**.

1.  **Level 0 (Background):** The Secondary Mint (#E0F2F1) or pure white is used for the base canvas.
2.  **Level 1 (Cards):** White surfaces with a soft, diffused shadow (0px 4px 12px, 5% opacity of Deep Slate) create a lift that signals interactivity.
3.  **Level 2 (Modals/Pop-overs):** Higher elevation with a 15% opacity shadow to focus the user’s attention on critical inputs or alerts.
4.  **Outlines:** Low-contrast borders (1px solid, 10% opacity of Primary Teal) are used on inactive input fields and secondary card states to maintain structure without adding visual noise.

## Shapes

The shape language is defined by **Rounded (0.5rem / 8px)** corners. This specific radius strikes a balance between the rigid "sharp" corners of traditional clinical software and the overly "bubbly" feel of social apps. 

- **Standard (8px):** Applied to buttons, input fields, and small cards.
- **Large (16px):** Applied to main container cards and featured banners.
- **Pill (100px):** Used exclusively for status indicators (e.g., "Active," "Available") and Chips/Filters.

## Components

- **Buttons:** Primary buttons use the Deep Teal background with white text. CTA buttons (like "Book Now") use the Vibrant Coral. All buttons feature 8px rounded corners and a subtle hover state that darkens the fill by 10%.
- **Input Fields:** Use a white background with a 1px Slate border (20% opacity). On focus, the border transitions to 2px Primary Teal. Labels are always positioned above the field in Bengali.
- **Cards:** The primary vehicle for health calculators and doctor lists. They feature a white background, 8px rounded corners, and a 1px subtle Mint border.
- **Chips:** Used for medical tags (e.g., "Cardiology," "Available Today"). They use a light version of the Primary Teal (10% opacity) with Primary Teal text.
- **Health Calculators:** Designed as multi-step forms within a card. Progress is tracked via a thin teal bar at the top of the card.
- **Alerts:** Success messages use Primary Teal icons; critical health alerts or missing info use the Vibrant Coral for high visibility.