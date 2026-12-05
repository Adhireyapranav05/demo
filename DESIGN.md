---
name: The Bookmark & Co
description: Crisp architectural stationery storefront pairing Pure White paper surfaces, Signature Yellow accents, Soft Black hairlines, and Special Elite typewriter lettering.
colors:
  signature-yellow: "#FED801"
  pure-white: "#FFFFFF"
  soft-black: "#242424"
  paper-grey: "#F5F5F2"
  mist-grey: "#E8E8E5"
  natural-paper: "#DCCFC1"
  dusty-sakura: "#E9D6D2"
  ink-muted: "#52504B"
typography:
  display:
    fontFamily: "Special Elite, Courier New, monospace"
    fontSize: "clamp(2.4rem, 3.4vw, 3.8rem)"
    fontWeight: 400
    lineHeight: 1.18
    letterSpacing: "0.03em"
  headline:
    fontFamily: "Special Elite, Courier New, monospace"
    fontSize: "clamp(2.2rem, 2.7vw, 3.1rem)"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0.04em"
  title:
    fontFamily: "Special Elite, Courier New, monospace"
    fontSize: "clamp(1.75rem, 1.8vw, 2.15rem)"
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: "0em"
  body:
    fontFamily: "Karla, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "1.55rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.01em"
  label:
    fontFamily: "Karla, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.03em"
rounded:
  none: "0px"
spacing:
  xs: "0.6rem"
  sm: "1.4rem"
  md: "2.2rem"
  lg: "3.6rem"
  xl: "5.2rem"
components:
  button-primary:
    backgroundColor: "{colors.signature-yellow}"
    textColor: "{colors.soft-black}"
    rounded: "{rounded.none}"
    padding: "0.9rem 1.6rem"
  button-primary-hover:
    backgroundColor: "{colors.soft-black}"
    textColor: "{colors.signature-yellow}"
  input-newsletter:
    backgroundColor: "{colors.paper-grey}"
    textColor: "{colors.soft-black}"
    rounded: "{rounded.none}"
    padding: "0.9rem 1.2rem"
    height: "4.2rem"
  hero-card:
    backgroundColor: "{colors.pure-white}"
    textColor: "{colors.soft-black}"
    rounded: "{rounded.none}"
    padding: "clamp(2.4rem, 4vw, 4.2rem) clamp(2.4rem, 5vw, 5.4rem)"
---

# Design System: The Bookmark & Co

## Overview

**Creative North Star: "The Sunlit Stationery Desk"**

The Bookmark & Co storefront treats the browser like a bright white drafting sheet framed with crisp 1px Soft Black hairlines, stamped typewriter titles in Special Elite, and tactile color-blocked paper mats. Rather than dark banners or stacked promotional carousels, warm color lives inside intentional editorial regions—Signature Yellow, Dusty Sakura, Paper Grey, and Natural Paper—letting real studio photography of calendars, notebooks, brass bookmarks, and desk frames carry the emotion.

**Key Characteristics:**
- Pure White (`#FFFFFF`) primary canvas with crisp 0px square corners and 1px Soft Black (`#242424`) architectural rules.
- Self-hosted `Special Elite` typewriter display voice paired with `Karla` for legible body copy, navigation, and form fields.
- Color-blocked product mats (`#FED801`, `#E9D6D2`, `#F5F5F2`, `#DCCFC1`) framing uncropped studio product photography.
- 24px Mist Grey (`#E8E8E5`) graph-paper footer backdrop supporting a floating Pure White 4-column card.

## Colors

The palette pairs high-contrast monochrome ink and paper grounds with Signature Yellow and warm stationery stock tones.

### Primary
- **Signature Yellow** (`#FED801`): Primary brand highlight used for the active navigation indicator bar, cart count badge, left promo tile mat, third category frame, text selection highlight, and newsletter submit action (always paired with `#242424` ink, 11.5:1 contrast).

### Secondary
- **Dusty Sakura** (`#E9D6D2`): Supporting editorial mat color for the right 2-up promo split (`LET'S TALK JOURNAL`).
- **Natural Paper** (`#DCCFC1`): Warm uncoated stock mat color for the center category showcase frame.

### Neutral
- **Pure White** (`#FFFFFF`): Primary page ground, header bar, centered hero card, and floating footer card.
- **Soft Black** (`#242424`): Primary ink, 1px hairline borders/dividers, focus rings, and caret color.
- **Paper Grey** (`#F5F5F2`): Subtle off-white ground for the first category frame, newsletter input fill, and nav hover wash.
- **Mist Grey** (`#E8E8E5`): 24px graph-paper grid lines in the footer backdrop.
- **Muted Ink** (`#52504B`): Secondary body copy and footer links on Pure White (`>7.8:1` contrast).

**The High-Ink Contrast Rule.** Never place Signature Yellow (`#FED801`) text on Pure White (`#FFFFFF`). Always pair `#FED801` fills with `#242424` Soft Black text (`11.5:1` contrast) or use `#FED801` as a 3px underline/highlight behind `#242424` ink.

## Typography

**Display Font:** `Special Elite` (self-hosted WOFF2, fallback `'Courier New', monospace`)
**Body Font:** `Karla` (self-hosted variable WOFF2 `400 700`, fallback `-apple-system, BlinkMacSystemFont, sans-serif`)

**Character:** Stamped typewriter character in headlines and the brand wordmark balanced by clean, unornamented humanist sans body copy for effortless scanning on desktop and mobile.

### Hierarchy
- **Display** (400, `clamp(2.4rem, 3.4vw, 3.8rem)`, `1.18`): Hero `<h1>` inside `.tbc-hero__card`, balanced wrapping.
- **Headline** (400, `clamp(2.2rem, 2.7vw, 3.1rem)`, `1.2`): 2-up promo split `<h2>` titles.
- **Title** (400, `clamp(1.75rem, 1.8vw, 2.15rem)`, `1.35`): 3-up category editorial taglines and footer column headings (`1.65rem`).
- **Body** (400, `1.45rem–1.55rem`, `1.5–1.6`): Subtitles, studio details, and footer links.
- **Label** (500–600, `1.45rem–1.5rem`, `0.03em`): Top boxed navigation links and underlined category headings.

## Layout

A 5-band vertical rhythm inside a `120rem` (`1200px`) centered editorial grid (`2rem` desktop / `1.4rem` mobile horizontal gutters):
1. **Boxed Header**: Full-width 1px top/bottom Soft Black rule; 3-column desktop grid (`auto 1fr auto`) shifting to 3-zone mobile (`4.4rem 1fr auto`) below `990px`.
2. **Full-Bleed Flat-Lay Hero**: Edge-to-edge studio photography (`min-height: clamp(36rem, 56vh, 56rem)` desktop, `46rem` mobile) centering `.tbc-hero__card`.
3. **2-Up Promo Split**: 2 equal columns (`gap: 2.2rem`) above `750px`, stacking to 1 column on mobile.
4. **3-Up Category Trio**: 3 equal columns (`gap: 2.4rem`) above `750px`, stacking to 1 column on mobile.
5. **Graph-Paper Footer**: Full-bleed 24px grid backdrop centering a `108rem` Pure White card (`4` columns desktop `>= 990px`, `2` columns tablet `750px–989px`, `1` column mobile `< 750px`).

## Elevation & Depth

Surfaces are flat by default and structured by `1px solid #242424` hairlines and tonal paper color mats. Only the floating hero card uses a soft ambient architectural lift (`0 12px 32px rgba(36, 36, 36, 0.1)`) to separate from the overhead flat-lay photograph.

## Shapes

Strictly architectural `0px` corner radius across cards, inputs, buttons, and photo frames. Every photographic frame uses inset mat padding or `1px` edge containment without rounded pill chrome.

## Components

### Buttons
- **Shape:** Sharp square (`0px`).
- **Primary (`.tbc-footer__submit`):** `#FED801` fill, `1px solid #242424` border, `#242424` `Special Elite` text, `0.9rem 1.6rem` padding.
- **Hover / Focus:** Inverts cleanly to `#242424` background with `#FED801` text; `:focus-visible` shows a `2px solid #242424` outline with `2px` offset.
- **Editorial Text CTA (`.tbc-hero__cta`, `.tbc-promo-tile__cta`):** Underlined `Special Elite` link (`border-bottom: 2px solid #242424`); hero CTA fills with `#FED801` on hover.

### Cards / Containers
- **Corner Style:** `0px`.
- **Promo Mat (`.tbc-promo-tile`):** `#FED801` or `#E9D6D2` ground, top centered `Special Elite` header, inset `5 / 6` aspect-ratio product photo mat (`padding: 0 clamp(2.2rem, 3.4vw, 4rem) clamp(2.2rem, 3.4vw, 4rem)`).
- **Category Mat (`.tbc-category-card`):** `1 / 1` square Pure White (`#FFFFFF`) mat with `1px solid #E8E8E5` border at rest, transitioning to Signature Yellow (`#FED801`) with `#242424` border on hover/focus, followed by an underlined `<h2>` category heading and `<p>` tagline.
- **Catalog Product Card (`.product-card-wrapper`):** `1 / 1` Pure White (`#FFFFFF`) frame with `1px solid #E8E8E5` border (darkens to `#242424` on hover), `object-fit: contain` with `1rem` padding so portrait, square, and landscape products render unclipped; bottom-left `0px` `SALE` (`#FED801` / `#242424`) or `SOLD OUT` (`#242424` / `#FFFFFF`) badge; centered `Karla` title and `tabular-nums` INR price without quick-add button clutter.
- **Paper Store Catalog Card (`.tbc-paper-card`):** 5-column desktop / 3-column tablet / 2-column mobile grid displaying all store products in `name -> category -> cover -> price -> detail` order (each toggleable in Theme Editor, with optional `1px solid #E8E8E5` row divider lines); `4 / 5` Pure White (`#FFFFFF`) framed cover with `object-fit: contain`.
- **Full-Size Hero Banner Slider (`.tbc-hero-slider`):** Uncropped `16:9` horizontal slide track (`0.75s cubic-bezier(0.22, 1, 0.36, 1)`) with `4.4rem` `#242424`-bordered desktop arrows, touch-swipe support, and `#FED801` active dot indicator.
- **Collection Index Card (`.collection-card-wrapper`):** `1 / 1` `#F5F5F2` frame (`1px solid #E8E8E5`, `#242424` on hover) in a 5-column desktop / 2-column mobile grid with left-aligned `Karla` title below and no arrow icon.

### Inputs / Fields
- **Style:** `#F5F5F2` background, `1px solid rgba(36, 36, 36, 0.45)`, `0px` radius, `4.2rem` min-height, `#242424` caret (shared across newsletter input and collection `Sort by:` selector).
- **Focus:** Shifts border to `#242424` with `2px solid #242424` outline (`2px` offset).

### Navigation
- **Desktop (`>= 990px`):** Centered `120rem` bar with yellow stamp logo (`tbc-brand-logo.png`, `4.8rem`) left, horizontal cells divided by `1px solid #242424` vertical lines; active link marked with an inset `3px` `#FED801` bottom bar; hover shifts cell fill to `#F5F5F2`.
- **Mobile (`< 990px`):** Single-row utility bar with Dawn drawer toggle left, centered stamp logo (`3.8rem`), and search/account/cart right.

## Do's and Don'ts

### Do:
- **Do** keep corners sharp (`0px`) and use `1px solid #242424` rules to define structure.
- **Do** preserve `5 / 6` or `1 / 1` color-mat framing around portrait product photos so covers and brand stamps never clip.
- **Do** pair `#FED801` fills strictly with `#242424` text.

### Don't:
- **Don't** place kickers or eyebrows above headings.
- **Don't** add pill-shaped buttons, drop-shadowed rounded cards, or gradient text treatments.
- **Don't** use `#FED801` as small body text on `#FFFFFF` (fails contrast).
