# Scott Sailor homepage and online CV

Open `index.html` directly in a browser. The page includes approved professional information and imagery, and embeds Roboto and Merriweather under their Open Font Licenses.

## UI/UX Pro Max and the overrides

I generated the design system before building, using an academic CV and dark editorial-poster brief with the Fresno State colors and typefaces in the query. The resulting Brutalism style supplied oversized type, an asymmetric grid, square corners, and visible rules.

| Generated default | Homepage choice |
| --- | --- |
| Light `#F8FAFC` ground, `#1E3A5F` navy, bright blue features, and a green CTA | Near-black hero, Fresno State blue `#13284C` and cardinal `#C41230` for the role chapters, and a warm neutral CV section. White text carries the dark surfaces and cardinal fills. |
| Inter headings and Playfair Display body | Roboto for display type, navigation, and CV entries. Merriweather for longer introductions and the quote slot. |
| Product Demo + Features with a centered video, optional comparison, and closing conversion CTA | Name-led hero, an introduction, three role chapters, a linked map into the six CV sections, featured media, endorsements, and a professional contact footer. |
| Instant transitions in the style guidance and a looping GSAP loader in the motion preset | A brief CSS greeting reveal, staggered role labels, still chapter illustrations, and matching hover and keyboard focus states. Reduced motion shows the same content in its final layout. |

## Portraits and featured media

The cartoon portrait appears in the hero and the approved headshot appears in About. The Professor and AI Educator chapters use the supplied illustrations, and the Athletic Trainer chapter uses the blue AT mark on white. The featured tiles use local copies of the YouTube thumbnails and link directly to the videos. Teaching Resources pairs those tiles with links to the Orthopedic Assessment Methods blog. The proof strip shows 1.1M+ channel views.

## CV filters

The six CV disclosures show each section’s title, total entry count, and span of dated entries. Teaching starts open. Each section retains its own year filter, including an `Undated` option where applicable. Year spans include both endpoints. Jump links open their target sections. The native disclosures also work without JavaScript. Printing expands all six sections and shows all entries, regardless of screen filters.

## Pending content

- Public syllabus links need URLs.
- Endorsements are pending permission to publish.
- Speaking inquiries use the office-hours link until a dedicated booking URL is available.

The CV records the NATA Research & Education Foundation board term as 2023–2026. Status after that term is pending confirmation.

## Verification

Chrome showed no horizontal overflow at 375 px, with the default text size doubled at 375 px, or at 200% browser zoom from 375 px and 1280 px windows. Both YouTube thumbnails loaded, and the role illustrations showed all faces at 375 px. Keyboard checks covered visible focus, native expanded states, summary activation with Enter and Space, and year filters. Reduced motion preserved the instant disclosure behavior. Printed PDF text included entries from closed sections and entries hidden by the screen filters.
