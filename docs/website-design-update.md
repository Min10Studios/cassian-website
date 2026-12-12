# Cassian website design update

December 12, 2026. Production target: https://min10studios.com/.
Baseline: `4160e471bb25f30bf36aafb527df0519b36b2bed`.

## Result

The homepage keeps the graphite/brass identity and actual Uriel artwork, with a clearer type hierarchy, larger small text, fewer decorative borders, concise workflow descriptions and expandable amp-reference tables. Source companions remain next to the installer with shorter, single-line labels. The unsigned-installer notice uses explicit words and a verification link. Browser/offline FAQs explain the difference between browser Learn and the Windows studio.

The homepage-only stylesheet raises secondary text to 14px and feature copy to 16px, retains system fonts, uses warm neutral tokens, preserves focus rings, formats code with tabular/slashed-zero numerals, and uses stable small-viewport units for hero spacing. One short entrance animation applies to the complete product figure; the existing and new reduced-motion rules disable motion. Social previews retain real product artwork and now include dimensions and explicit Twitter image/title/description metadata.

## Reference-to-change mapping

- [Design resource short](https://www.youtube.com/watch?v=ag5ziGt4NR8): the saved Cassian UI handoff supplies the resource shortlist. [Arcotype](https://www.arcoty.pe/) informs deliberate typography exploration; this pass retains the established system-font stack. [ScreensDesign](https://screensdesign.com/) and [Collect UI](https://collectui.com/) supply a reference direction for clear flows and disclosure. [Inspora](https://www.inspora.design/websites) supplies a direction for product-led composition. These are design references, not copied layouts or a claim that a particular gallery entry was reproduced.
- [Website polish short](https://www.youtube.com/watch?v=M4wg2qUXmu8): on-page transcript reviewed. Applied fewer decorative lines, social metadata, consistent neutral hue, unwrapped button labels, a multi-stop gradient, grouped motion, an extended text highlight, the existing design system, visible focus, no horizontal page overflow, readable small text, textual warning context, `svh`, and a tinted product shadow. Unclear caption fragments were not treated as implementation requirements. A fixed animation frame rate is hardware-dependent and is not guaranteed by this patch.
- [Iconly](https://iconly.design/) remains app-icon inspiration. The existing Cassian mark is retained. No icon pack, paid design subscription, framework, component library or MCP connection was added. MotionSites remains optional for a future marketing-demo brief; its prompts were not installed or copied.

## Validation

- Rendered before/after desktop review and responsive iframe viewports at 320, 390, 768, 1024 and 1440 CSS pixels, with a 920px frame height. No horizontal page overflow or overflowing button text at those widths.
- At 320px, both amp-reference tables opened using Enter, with all five amp rows and eight restored-sound rows available and no page overflow. The focused summary retained its 3px brass ring.
- Keyboard Tab reached the visible skip link with a 3px focus ring. The download anchor reached its section; the browser Learn FAQ opened using Enter and displayed the synthetic-audio distinction.
- Computed lead/body contrast: 9.71:1. Primary button text contrast: 9.74:1. These are targeted checks, not a full accessibility certification.
- Stylesheet syntax parsed with PostCSS; `git diff --check` passed. Asset/stylesheet paths, image width/height/alt attributes, unique IDs, anchor targets and social-image dimensions checked.
- Every pre-existing release URL is preserved in order, and the installer link still matches `release-build.json`. Installer bytes, hashes, domain, licensing, Crazaloth provenance, browser Learn, ZeroTrace and unrelated pages are untouched. README's current-release line now matches the 1.5.0 manifest.
- No page-origin console errors in the inspected logs. Browser-extension metadata errors were separate from the website.

Reduced-motion CSS was inspected, but OS-level reduced-motion emulation, physical mobile-browser chrome behavior, social-network card scraping, full screen-reader review and audio/install testing were not performed. This patch changes homepage presentation and copy only. Temporary viewport-review files are outside the repository.
