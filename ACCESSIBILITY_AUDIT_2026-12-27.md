# Portfolio accessibility audit — 2026-12-27

Scope: all 13 HTML pages in the portfolio, including the German CV and OULAD evidence lab. Tested rendered candidate in Chromium with axe-core (WCAG 2.x A/AA and best-practice checks), expanded disclosure content, keyboard navigation, and screen widths of 1363, 390 and 320 CSS pixels.

## Findings and remediation

- Heading structure: one H1 per page and no detected heading-level jumps; preserved the content hierarchy.
- Keyboard access: added missing skip links, made all main landmarks focusable programmatically, explicitly transferred focus on skip activation, strengthened focus outlines and made three scrollable evidence-lab output regions keyboard-focusable and named.
- Images: added useful alternatives to 48 scientific figure instances and accessible title/description metadata to 12 standalone SVG files. Retained 44 intentionally empty alternatives on redundant, text-labelled thumbnails.
- Contrast: corrected chart foreground/background combinations that fell below the normal-text 4.5:1 threshold; preserved the scientific palette and data.
- Target size and reflow: made principal mobile controls at least 44 CSS pixels high, including the home icon, navigation, CV and portfolio controls, and improved spacing of CV metadata links. All pages fit the tested 390 and 320 pixel viewports with no horizontal document overflow.
- Reduced motion preference respected, and accessibility CSS changes confined to screen presentation where appropriate.

## Verification and limitations

The rendered candidate was tested at desktop and mobile widths. Each page's first Tab exposed a visible skip link and Enter transferred focus to the main content. Automated checks are not a conformance certification. Some contrast cases (decorative arrows, chart backgrounds and an AI education heading) require visual judgment rather than automated measurement. Complex scientific figures may benefit from further detailed text or tabular alternatives. Physical assistive-device, full screen-reader, cross-browser and PDF document accessibility testing were not performed. The portfolio's publication claims and research data were not changed.
