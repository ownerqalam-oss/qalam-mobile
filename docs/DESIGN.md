# Qalam — Mobile Design System & UX Direction

**Status:** Working design brief, v0.1 · **Reference:** https://qalam.ie/ · **Scope:** Mobile web only

## 1. Product vision
A modern literary platform for Muslim readers and writers. Preserve Qalam’s existing brand, spiritual identity and editorial warmth while making mobile browsing feel contemporary, fast and intuitive. Content discovery comes before category navigation. This is a responsive website redesign, not a separate native app.

## 2. Requirements and provenance
- **Confirmed by owner:** modernise mobile styling/workflow while retaining Qalam’s identity; replace Articles, Poetry and other category buttons with horizontally scrolling previews of actual pieces; leave desktop unchanged; agree design before implementation.
- **Proposed:** all numerical design tokens, typography choices, navigation, featured content, and additional flows below. These are design targets, not extracted production CSS.
- **Verify in repository:** current brand assets, fonts, colours, breakpoints, category taxonomy, routing, authentication, CMS/API, writer permissions and existing submission workflow. Existing functionality takes precedence over invented features.

## 3. Visual language
Modern editorial, not corporate SaaS. Think literary magazine with app-like ergonomics. Use strong typography, restrained accents, ample whitespace and subtle borders. Avoid ornamental excess, gradients, glassmorphism, oversized welcome banners, generic stock imagery and unnecessary rounded pills.

### Colour tokens (provisional)
| Token | Value | Usage |
|---|---|---|
| paper | #F7F4ED | Page background |
| surface | #FFFCF6 | Cards, sheets |
| forest | #173D30 | Primary actions, active navigation |
| ink | #242722 | Main text |
| muted | #60685E | Secondary text |
| gold | #B49A68 | Decorative accents, not small text |
| sage | #DFE5D9 | Subtle backgrounds |
| border | #D9DED3 | Dividers and outlines |

Validate text contrast to WCAG AA; use existing brand colours instead if necessary to preserve identity. Do not recolour the existing logo without approval.

### Typography
Use existing fonts if they support the direction; otherwise trial Lora for editorial headlines and Inter for UI. Amiri for Arabic where needed. Reading body may use Lora or existing readable serif. Use correct RTL and language attributes for Arabic.

| Role | Size / line-height | Weight |
|---|---|---|
| Hero | 32/38px | 500–600 |
| Section heading | 24/30px | 600 |
| Featured title | 26/32px | 600 |
| Card title | 18/24px | 600 |
| Reading body | 18/30px | 400 |
| UI body | 14/21px | 400–500 |
| Metadata | 12/18px | 400–500 |
| Navigation | 11/16px | 500 |

### Layout tokens
4px base grid; spacing 4, 8, 12, 16, 20, 24, 32, 40px. Page gutter 20px (16px on narrow screens). Section spacing 32px. Card gap 12px. Card radius 12px; buttons 10px. Prefer 1px borders to shadows. Minimum touch targets 44×44px. Use safe-area insets. Design at 390px; validate 320, 375, 390, 430 and tablet/desktop boundaries.

## 4. Mobile homepage — primary deliverable
```text
[ Qalam original logo             Search ]

Words with purpose.
Read deeply. Write sincerely.
[ Start writing ]  Explore journal

FEATURED
[ Cover / featured title / author / read time ]

Articles                            View all
[ Article 01       ][ Article 02       ] [peek…

Poetry                              View all
[ Poem 01          ][ Poem 02          ] [peek…

Short Stories                       View all
[ Story 01         ][ Story 02         ] [peek…

Reflections                         View all
[ Reflection 01    ][ Reflection 02    ] [peek…

[ Optional writer spotlight / writing CTA ]

[ Home    Explore    Write    Saved    Profile ]
```
Use compact header and intro. Hero copy is proposed; retain existing approved copy if preferable. Featured content should be one real publication. Category names/order must follow the actual CMS taxonomy; omit empty sections gracefully. Optional continue-reading and writer spotlight are deferred until supported. No category chip strip or category-only buttons.

## 5. Core components
### Content rail (highest priority)
- Heading and View all text link, routing to the corresponding existing category archive.
- Show 3–6 published pieces per category, ordered by existing editorial rules or newest first as fallback.
- Native horizontal overflow; CSS scroll-snap (x proximity), no autoplay, no pagination dots required. Each rail independently scrolls; vertical page scrolling remains natural.
- Start at page gutter, allow cards to peek at the trailing edge to communicate swipeability. Suggested card width clamp(210px, 68vw, 270px). At 390px expect one full card plus a substantial preview of the next.
- Use semantic list markup; provide keyboard access and visible focus, preserve scroll position on return where practical. Do not trap touch gestures or hide content from assistive technology.
- Page must never overflow horizontally; only rails may scroll horizontally.

### Editorial card
Title, author, optional excerpt, optional existing cover, reading time only if available or calculated consistently. Use actual CMS data, never fabricated articles or authors. Cover ratio 16:9, object-fit cover. For missing covers use a text-first variant with a restrained tinted background; never substitute random imagery. Title maximum 3 lines visually, excerpt maximum 2; full title accessible. Whole card links to existing article route. Optional bookmark button is a separate accessible action; never nest a button in an anchor. Cards within a rail have consistent dimensions; poetry may use a more text-led variant without inventing verses.

### Featured card
Full available width; image or text-first cover; category label, headline, author and available metadata. Avoid text over busy photography unless contrast is guaranteed. One card, not an auto-rotating carousel.

### Navigation
Proposed fixed bottom bar: Home, Explore, Write, Saved, Profile. Use consistent outline icons and text labels; active item forest green. Emphasise Write with a compact filled icon treatment. Map to existing routes; omit unsupported tabs or request approval before adding features. Header search uses existing search if available. Account navigation should not be duplicated unnecessarily. Reserve bottom padding so bar never obscures content; account for iOS safe areas and on-screen keyboards.

### Buttons and feedback
Primary forest fill with white text, secondary outlined or text-only. 44px minimum height. Distinct pressed, focus, disabled and loading states. Transitions 150–220ms; respect prefers-reduced-motion. Use skeletons with stable sizes, inline error/retry, and honest empty states.

## 6. Screens and workflows (later design phases)
| Screen | Proposed experience | Constraint |
|---|---|---|
| Home | Featured + content rails | First phase |
| Explore | Search, category archives, results | Reuse actual taxonomy and search |
| Reader | Clear title, byline, comfortable text, share/back | Preserve article URLs and formatting |
| Write | Distraction-free editor, draft, preview, submit | Inspect existing editor/auth/moderation first |
| Saved | Personal reading list | Only if existing capability or explicitly approved |
| Profile | Account, own pieces, settings | Respect current access rules |

Guest reading should remain frictionless. Writing must respect current authentication and publishing permissions. Guest drafts, autosave, bookmarks, reading progress and writer dashboards are optional concepts, not authorised backend changes. Do not bypass login or moderation. Hide bottom nav in immersive editor if approved.

## 7. Implementation guardrails for Claude Code
1. Read this file, inspect repository and current mobile/desktop screenshots, identify actual design tokens, routes, components, data sources and breakpoints.
2. Report verified existing behaviour vs proposed design and discrepancies. Present a mobile homepage plan and a visual prototype/wireframe for approval. **Do not implement production code yet.**
3. After explicit approval, reuse existing stack, CMS, assets, authentication and data queries. Scope CSS/components to the verified mobile breakpoint (provisional max-width 767px). Do not modify global styles in ways that affect desktop. Preserve shared SEO, URLs and server-rendered content; avoid duplicate accessible markup.
4. Build the rail as a reusable component and use actual publication data. Keep dependencies minimal; native scrolling is preferred over a carousel library. No framework migration or new backend features without approval.
5. Test mobile screens, touch scrolling, focus, loading, empty and error states; compare desktop before/after. Optimise images and avoid layout shifts. Report exact files changed and unresolved limitations.

## 8. Acceptance criteria
- [ ] Qalam branding recognisable; contemporary mobile layout approved by owner.
- [ ] Category buttons replaced with real horizontal content rails and View all links.
- [ ] Cards open correct articles; all previews come from existing published data.
- [ ] No page-level horizontal overflow at 320–430px; rails swipe naturally.
- [ ] Readable typography, AA contrast, keyboard focus and accessible touch targets.
- [ ] Navigation and writing flow respect real existing capabilities.
- [ ] Desktop layout and existing functionality unchanged; regression checked.
- [ ] No unapproved backend changes or invented production content.

## 9. Next decision
Approve homepage composition, typography, colour fidelity to current branding, card image vs text balance, and bottom-navigation destinations. Then design reader and writer workflows separately.

## 10. Extraction note
This document follows a design-extraction-style structure (visual language, tokens, components, workflows, constraints and acceptance checks). The exact custom `/extract-it` command definition was not supplied or verified; this is not a claim of exact compliance with its private schema. No live CSS or authenticated dashboard extraction has been performed. Use this document as the design intent and reconcile it against the repository before implementation.
