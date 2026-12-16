# Product Requirements Document: Fernhouse Botanical Garden

- Repository: `w0006-botanical-garden-visit`
- Concept: Botanical garden visitor guide
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Soft sage organic

## 1. Product Summary
Fernhouse is a design stock visitor guide for a botanical garden. It combines a structured plant encyclopedia, seasonal trail recommendations, a calendar of blooms and events, and practical visitor planning in one calm static site.

## 2. Goals
- Help visitors identify what is blooming and where to find it.
- Give each featured plant a clear profile with habitat and care context.
- Make seasonal trails and accessibility notes easy to scan.
- Provide a simple ticket inquiry flow without a backend.

## 3. Non-Goals
- No live ticketing or payment processing.
- No scientific herbarium database integration.
- No user-generated plant sightings.

## 4. Target Audience
Local visitors, families, students, and gardeners looking for a thoughtful self-guided visit.

## 5. Brand and Visual Direction
Soft sage organic theme on a warm bone canvas with sage accents, Fraunces display headings, DM Sans body text, hairline borders, and generous spacing.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, seasonal highlights, plant teaser, and visit CTA |
| `pages/plants.html` | Plant encyclopedia with habitat and season filters |
| `pages/plants/<slug>.html` | Plant detail with bloom calendar and garden location |
| `pages/trails.html` | Seasonal trails and accessibility notes |
| `pages/calendar.html` | Bloom calendar and garden events |
| `pages/visit.html` | Hours, ticket inquiry, directions, and access notes |

## 7. Content Model
- Plant: name, slug, family, habitat, bloom season, care notes, garden bed, image.
- Trail: name, slug, length, duration, accessibility, highlights.
- Event: title, date, time, category, description, meeting point.

## 8. MVP Features
- Plant catalog with search and habitat filters.
- Plant detail pages with bloom calendar and location hint.
- Trail cards with accessibility badges.
- Seasonal calendar and visit inquiry drawer with local draft persistence.

## 9. Future Features
- Interactive garden map.
- Audio guide snippets.
- School visit booking notes.

## 10. Interaction and State
- Storage keys: `fernhouse-visit-draft`, `fernhouse-favorites`.
- Filters update result counts and reset cleanly.
- Dialogs trap focus and restore focus on close.

## 11. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, and live regions.
- Plant images use intrinsic dimensions and compressed payloads.
- Axe and Playwright checks required after implementation.

## 12. Technical Constraints
- Static HTML, modular CSS, classic deferred JavaScript through `window.FernhouseApp`.
- Works from `file://` and the unprivileged nginx container.
- Deployment enforces dynamic 50% host CPU and memory caps.

## 13. Scaffold Status
The repository includes this PRD, themed shell, placeholder routes, Docker config, and lifecycle scripts. Plant data, content, interactions, and tests come later.

## 14. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated Playwright checks, and verification evidence are implemented in v1.
