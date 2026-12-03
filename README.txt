REGIFY AURA ADVISORY — WEBSITE
==============================
16 pages. Open index.html in any browser; all links work offline.

THIS REVISION
-------------
  - Email is now regifyauraadvisory@gmail.com sitewide.
  - The contact page embeds your live Google Form (Info Request). Edit the
    questions in Google Forms; the page needs no change. A fallback link
    opens it in a new tab if the iframe is blocked.
  - GSAP + ScrollTrigger motion: a hero entrance, a slow parallax on the hero
    image, and one batched reveal for everything below the fold. Loaded from
    cdnjs. Everything animates from an already-visible state, so the pages are
    complete with JavaScript off, and the whole layer is skipped under
    prefers-reduced-motion.
  - Craft pass: themed selection, caret, scrollbars and focus rings; tighter
    display type with no mid-word breaks; two-layer shadows with real offset
    and blur; larger radii; quieter hero chrome.
  - Note: GSAP is an external library, which the original UiCore brief ruled
    out. It was added at your request. To drop it, delete the two <script>
    tags at the bottom of each page; nothing else depends on them.

STILL OUTSTANDING
-----------------
  - Postal address is still a placeholder: "000 Street Name, Suite 000".
    Search for "REPLACE: business contact details".
  - pharmacovigilance-services.html uses a stock photo; send one to replace it.

IMPORTING INTO WORDPRESS / UICORE
---------------------------------
1. Colours — set in UiCore > Theme Options > Colors:
     --uicore-primary-color     #0E3A5F   navy
     --uicore-secondary-color   #1B5586   azure (hover)
     --uicore-accent-color      #C9A24A   gold (CTAs, icons, rules)
     --uicore-headline-color    #0B2740
     --uicore-body-color        #4A5B6B
     --uicore-dark-color        #071F35   footer, dark bands
     --uicore-light-color       #F1F4F8   alternating sections
     --uicore-white-color       #FFFFFF

2. Fonts — set in UiCore > Theme Options > Typography, then delete the
   <link> to fonts.googleapis.com from each page's <head>:
     Headings (primary + secondary)   Sora, weights 400 and 600
     Body / accent (text + accent)    Manrope, weights 400 and 700
   Three weights total across the whole site: 400, 600, 700.

3. Logo and images — each page inlines them as base64 so the files preview
   standalone. On import, upload regify-logo-mark.png and the contents of
   images/ to the media library, then repoint the src attributes.

4. CSS — identical on every page, inside <style> in the <head>. Move it to
   the theme's custom CSS once and strip it from the pages.


HOW THE CSS IS ORGANISED
------------------------
  1. Root variables      all colours, fonts, spacing, radii
  2. Global reset
  3. Typography          headings, the two paragraph sizes
  4. Layout utilities    container, section, section heads
  5. Components          buttons, header, hero, cards, forms, footer
  6. Tablet (768px+)
  7. Desktop (1024px+)
  8. Inner page components
  9. Inner page responsiveness

Every colour maps to a --uicore-* variable; no raw hex or rgba appears outside
the :root block. Icons are Lucide throughout. FAQ accordions use native
<details> elements, so the site runs with zero JavaScript and zero
dependencies.
