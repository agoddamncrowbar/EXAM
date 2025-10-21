# Campus Events Micro-Site — Design Note & Test Plan

## Design Note

This micro-site follows a semantic HTML5 structure with clear separation of `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`. This improves readability, accessibility, and SEO by giving screen readers meaningful hierarchy.  
The color palette balances contrast and warmth: a deep blue (`--color-primary`) for trust and academic tone, and a bright orange (`--color-accent`) to draw attention to key calls-to-action. Neutral grays support body text and background for comfortable long-form reading.  
Typography uses system and web-safe fonts for performance, with a clear type scale (`h1–h3` and body text) optimized for hierarchy and legibility. Images are exported as compressed JPEGs for photos and PNGs for icons, maintaining quality while reducing load time.

## Test Plan (Browser DevTools)

- **File validation:** Use Network panel → verify all CSS, image, and HTML requests return 200 (no 404s).  
- **Broken links:** Run Lighthouse → check “Best Practices” → ensure no invalid anchors.  
- **Alt text exposure:** Elements panel → Accessibility tree → confirm all `<img>` elements show `alt` descriptions.  
- **Layout stability:** Inspect intrinsic image sizes in Elements → verify no CLS (cumulative layout shift) when images load.
