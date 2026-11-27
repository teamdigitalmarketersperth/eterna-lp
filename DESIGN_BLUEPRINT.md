# Eterna Aesthétique design blueprint

## Visual direction

Build an editorial consultation landing page with original Eterna imagery, confident typography and generous spacing. Use Bootstrap 5.3 for containers, columns, gutters, responsive navigation and components, flexbox alignment and spacing utilities. Use custom CSS variables and styles for Eterna's verified palette and typography, button states, section rhythms and image crops. Keep animations brief and limited to meaningful feedback. Respect reduced-motion preferences.

Eterna's original site was inaccessible during the audit. Logo, palette, fonts, images and factual copy are pending verification. See [Website Audit](WEBSITE_AUDIT.md), [Content Mapping](CONTENT_MAPPING.md) and [Asset Inventory](ASSET_INVENTORY.md).

## Layout breakpoints

| Tier | Minimum width | Layout intent |
| --- | --- | --- |
| Mobile base | Below 576 px | Single-column reading order with touch-friendly controls and comfortable gutters. |
| Small devices (`sm`) | 576 px | Increase breathing room. Pair short items when both fit comfortably. |
| Tablets (`md`) | 768 px | Pair compatible text and imagery. Match card widths and allow variable content height. |
| Small desktops (`lg`) | 992 px | Expand navigation. Introduce larger split layouts where legibility allows. |
| Desktops (`xl`) | 1200 px | Increase editorial scale while keeping body copy to a readable measure. |
| Large desktops (`xxl`) | 1400 px | Use a bounded content grid and align related sections across the page. |

[Bootstrap 5.3 breakpoint documentation](https://getbootstrap.com/docs/5.3/layout/breakpoints/)

## Section layouts

| Section | Mobile reading order and behaviour | Tablet and desktop composition |
| --- | --- | --- |
| Header and hero | Logo and labelled hamburger, followed by headline, short introduction, booking CTA and original image. Keep the CTA prominent and full width where helpful. | Expand the Bootstrap navbar at `lg`. Pair hero copy with a larger editorial image and use a shared container edge. |
| Consultation and booking | Intro and booking link, then a labelled one-column enquiry form with clear errors and a comfortable submit target. | Arrange intro and form side by side when space allows. Pair short related fields while keeping the message field full width. |
| Founder | Heading, portrait and biography. Keep the face clear in the narrow crop. | Set portrait and text in a balanced tablet spread. Use a larger asymmetric composition at desktop widths. |
| Approach to care | Present verified points in one continuous reading sequence. | Align an introduction with short supporting text blocks. |
| Treatments | Stack each category's heading, image and description in reading order. Use touch-friendly disclosures for longer detail. | Use balanced two-column groups on tablet. Vary image placement on desktop without disrupting document or keyboard order. |
| Client journey | Use a single ordered list with room for each step's explanation. | Use two columns when steps fit. Show all four across only where headings and body text have adequate width. |
| Skin concerns | Use a clear list with suitability context close to the relevant content. | Use a list beside supporting copy or original imagery when available. |
| Advanced technology | Lead with the headline and short explanation. Place any verified device image next to its description in reading order. | Use a two-column feature with room for relevant suitability, risks or recovery information. |
| Packages and pricing | Keep each verified price and its terms together. Allow long names and prices to wrap without horizontal scrolling. | Align entries in rows or a two-column grid where the content supports it. |
| Clinic gallery | Place the strongest original clinic photo first. Stack remaining images with section-specific proportions. | Use two columns on tablet and an asymmetric image composition on desktop. Check meaningful details at each crop size. |
| FAQs | Use full-row question controls with wrapped text, clear focus and visible open states. | Keep accordion content in a readable column. Pair it with a section introduction where space allows. |
| Contact and footer | Show clinic details and a clearly labelled booking CTA, followed by footer links. Stack controls and details. | Pair contact details and appointment action on the shared grid. Align footer groups without stretching long text lines. |

## Mobile interaction and image handling

Use Bootstrap's navbar and collapse behaviour for the hamburger menu. Verify its accessible name, focus visibility and expanded state. Preserve an intuitive reading and tab order across layouts. Keep controls usable with touch and keyboard and independent of hover. Use labelled fields and native input types. Leave room for validation messages without clipping or displacing controls.

Reserve space for each image with explicit dimensions or a defined aspect ratio. Use responsive image sources for different display sizes and apply crop positions to individual assets. Prioritise the lead image and lazy-load suitable images below the fold. Keep key information in readable text rather than embedding it in photography.

## Responsive acceptance checks

Test every section independently at **360, 375, 390, 430, 576, 768, 992, 1200, 1440 and 1920 CSS pixels**. Also check the layout immediately below and at the 1400 px breakpoint.

- Inspect the header, menu and hero for wrapping, focus order, action visibility and cropping.
- Test the consultation form with valid and invalid inputs and check completion states against the approved destination when configured.
- Inspect the founder, care, treatments, journey, concerns and technology sections for sensible order, reading width and alignment.
- Check price, term and gallery layouts with long text and representative images. Inspect crops at each width.
- Open and close each FAQ using keyboard and touch. Check the contact links, booking CTAs and footer.
- Check for horizontal scrolling, overlap, clipped text, spacing and alignment. Fix each issue and rerun the affected checks.

This blueprint is a specification. Browser testing begins once the page is implemented.
