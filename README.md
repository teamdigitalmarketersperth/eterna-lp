# Eterna Aesthétique Landing Page

A consultation-focused single-page website for Eterna Aesthétique, based on the clinic's original brand, imagery and business information.

## Stack

HTML5, CSS3, Bootstrap 5.3 and vanilla JavaScript (ES6+). Bootstrap supplies the grid, responsive containers, grid and utilities. Custom CSS defines the Eterna visual design. The preview loads Bootstrap 5.3.8 from the official CDN with integrity checks. It requires internet access for the Bootstrap layout and needs no installation or compilation.

## Project structure

The checkout contains the consultation-led frontend preview and the original project documentation.

```text
eterna-landing-page/
├── index.html
├── README.md
├── PROJECT_GUIDELINES.md
├── DESIGN_BLUEPRINT.md
├── CONTENT_MAPPING.md
├── ASSET_INVENTORY.md
├── WEBSITE_AUDIT.md
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    ├── images/
    ├── icons/
    └── fonts/
```

- `index.html` contains the page content, landmarks, FAQ and clinic location.
- `css/style.css` contains brand tokens, responsive layouts, typography and interaction states.
- `js/script.js` contains the vanilla JavaScript used for scroll transitions.
- `assets/images/` holds original Eterna photography and image assets.
- `assets/icons/` holds any local brand or interface icons.
- `assets/fonts/` holds approved local font files.

## Run locally

Open `index.html` in a modern browser. For an HTTP preview, run the following from the project root if Python 3 is installed, then open `http://localhost:8000/`.

```sh
python3 -m http.server 8000
```

## Development

Read [PROJECT_GUIDELINES.md](PROJECT_GUIDELINES.md) and [DESIGN_BLUEPRINT.md](DESIGN_BLUEPRINT.md) before implementation. Verify Eterna's source pages and replace the preview content and art with approved original material before publishing. Keep the project buildless and reference local assets with relative paths. Verify the booking destination and approved enquiry endpoint before enabling those actions. Test the completed page with keyboard and touch, at 360, 375, 390, 430, 576, 768, 992, 1200, 1440 and 1920 CSS pixels, and verify the copy and assets before release.

## Release blockers

The preview references Eterna’s remote wordmark and photographs. Availability of those remote assets and any outstanding clinic content still needs to be verified before release.

The booking links call the clinic using the supplied number. A verified online booking URL can be added separately. Remove the indexing restriction only when the content and integrations are ready for release.

## Verification

Static checks cover the section order, local file and anchor references, and JavaScript syntax. The execution environment blocked the local HTTP server and Chrome exited before rendering. Viewport checks, browser interactions, console output and performance remain unverified.

The hero links to phone booking and clinic details. The Grafton location section includes a lazy-loaded interactive Google Map and a separate directions link using the supplied street address. The map requires an internet connection.

## Section styling and client journey

The page uses alternating white, warm beige, soft cream and olive section backgrounds from the header to the footer. Serif headings and consistent section spacing tie together the editorial image sections, treatment and package grids, FAQ and compact clinic details.

The Client Journey follows the Individual Approach section and uses four numbered steps with an appointment link that calls the clinic. Its timeline runs horizontally from 992px and vertically below that width.

## Meet the Founder

The founder section follows the hero and presents Pinakie Nahar as Director, with the supplied quote and description. It uses the landing page’s existing palette and typography in a left-aligned text layout at every viewport width.

## Services and packages

The page includes six core treatments, three Facial Aging entries, ten Skin Concerns and four package entries. The Advanced Technology **Learn More** button opens the on-page technology catalogue.

The names and package inclusions come from the supplied Eterna menu transcription. The source site was inaccessible during implementation, and the project contained no original treatment imagery. Individual external treatment links, verified treatment descriptions and original images can be added when their sources are available.
