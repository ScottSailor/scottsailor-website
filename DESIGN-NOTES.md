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

The cartoon portrait appears in the hero and the approved headshot appears in About. The Professor and Academic Technologist chapters use the supplied illustrations, and the Athletic Trainer chapter uses the blue AT mark on white. The featured tiles use local copies of the YouTube thumbnails and link directly to the videos. Teaching Resources pairs those tiles with links to the Orthopedic Assessment Methods blog. The proof strip shows 1.1M+ channel views.

The Featured in strip uses locally stored grayscale wordmarks. The marks identify the existing outlets. [HuffPost](https://commons.wikimedia.org/wiki/File:HuffPost.svg), [USA Today](https://commons.wikimedia.org/wiki/File:USA_Today_(2020-01-29).svg), [ESPN](https://commons.wikimedia.org/wiki/File:ESPN_wordmark.svg), [Forbes](https://commons.wikimedia.org/wiki/File:Forbes_logo.svg), [Reuters](https://commons.wikimedia.org/wiki/File:Reuters_Logo.svg), [Fox News](https://commons.wikimedia.org/wiki/File:Fox_News_Channel_logo.svg), [UPI](https://commons.wikimedia.org/wiki/File:United_Press_International_(UPI)_logo.svg), [Health.com](https://www.health.com/), [SiriusXM](https://corporate.siriusxm.com/media-assets), [KVPR](https://www.kvpr.org/2021-10-27/kvpr-launches-new-logo-station-branding)

## CV filters

The homepage shows three highlights per section and links to the corresponding detail in `cv.html`. On the full CV page, all six sections start collapsed on a plain visit. A link to a particular section opens that section. Each section retains its own year filter, including an `Undated` option where applicable. Year spans include both endpoints. The native disclosures also work without JavaScript. Printing the full CV expands all six sections and shows all entries, regardless of screen filters.

## Pending content

- Public syllabus links need URLs.
- Endorsements are pending permission to publish.
- Speaking inquiries use the office-hours link until a dedicated booking URL is available.

The CV records the NATA Research & Education Foundation board term as 2023–2026. Status after that term is pending confirmation.

## Verification

Chrome showed no horizontal overflow at 375 px, with the default text size doubled at 375 px, or at 200% browser zoom from 375 px and 1280 px windows. Both YouTube thumbnails loaded, and the role illustrations showed all faces at 375 px. Keyboard checks covered visible focus, native expanded states, summary activation with Enter and Space, and year filters. Reduced motion preserved the instant disclosure behavior. Printed PDF text included entries from closed sections and entries hidden by the screen filters.
