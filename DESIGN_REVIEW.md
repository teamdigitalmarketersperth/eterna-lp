# Eterna Aesthétique design review

## Review basis

Reviewed the current [design blueprint](DESIGN_BLUEPRINT.md), [content mapping](CONTENT_MAPPING.md), [asset inventory](ASSET_INVENTORY.md) and [website audit](WEBSITE_AUDIT.md). The project guidelines and README establish Bootstrap 5.3 as the layout foundation with custom Eterna styling.

The workspace contains no `DESIGN_SYSTEM.md`, `WIREFRAME_DESKTOP.md` or `WIREFRAME_MOBILE.md`. The review below evaluates the written design and proposes layout refinements. Standalone wireframes and a verified brand system remain open. Visual balance, actual image crops and content fit require those deliverables and the original Eterna material.

## Section-by-section review

| Section | Design issue and proposed improvement | Imagery and brand | Action and mobile order |
|---|---|---|---|
| Header and hero | Keep the first screen focused. Use a compact logo bar and one headline. An asymmetric desktop split gives the image more space while keeping copy on a readable measure. | Use the verified Eterna lockup and one image with a clear focal point. Keep text off the photograph to preserve legibility across crops. | Primary booking button and secondary treatments text link. On mobile show logo and menu, headline, introduction, actions, then photograph. |
| Consultation and booking | The enquiry form can look like a second booking step. Give direct booking priority, with enquiry as a distinct route for questions. Separate the introduction and form with whitespace. | Keep this section text-led. Use Eterna's colour and typography tokens for the panel and field states. | Use distinct appointment and enquiry labels. On mobile show what to expect, the booking link, then a single-column form. |
| Meet the founder | Avoid repeating the hero split at the same scale. Use a narrower portrait and align biography to a separate editorial column with generous margins. | Use a verified founder portrait with room around the face. Keep accurate name, role and credentials together. | Let the biography stand on its own. On mobile use heading, portrait, then biography. |
| Eterna's approach to care | Differentiate this section from the founder bio and service list. Use a concise introduction followed by a few typographic statements or ruled entries. | Use brand type and spacing in a text-led band. Source every differentiator. | Keep it informational. Stack statements in reading order with clear spacing on mobile. |
| Treatments and services | Repeated cards would flatten the hierarchy. Use editorial rows with category headings, brief summaries and expandable detail. Give each row clear separation and keep names visible. | Use treatment-specific original images where verified. Vary image emphasis across rows while keeping headings and descriptions aligned. | Place detail controls beside the corresponding treatment text. On mobile use heading, summary, optional image, then detail control. |
| Client journey | Distinguish this from treatment descriptions by making the sequence explicit. Use an ordered list with restrained dividers and similar text lengths. | Typography carries the section. Include only journey steps and preparation or aftercare documented by Eterna. | Add a single appointment link after the sequence. Mobile uses one numbered vertical list. |
| Skin concerns | Concerns can read like implicit treatment recommendations. Pair a scannable index with concise suitability context. | Use one relevant original image only if it supports understanding. Use spacing and rules to organise the list. | Link to consultation after suitability guidance. On mobile introduce the context before the list. |
| Advanced technology | Avoid a repeated service grid and technical claims without context. Use a focused feature with the device name, role and applicable suitability information. | Use a verified device photograph with a crop that preserves its identity. | Let associated treatment information provide the next step. On mobile use heading and explanation, device image, then supporting details. |
| Packages and pricing | Promotional cards can bury material terms. Use a ruled list with title, price, inclusions and terms grouped per entry. | Keep the section typographic and align prices where space permits. Verify which offers can be shown publicly. | Keep eligibility and terms beside each price. Stack long names and prices on narrow screens. Include an appointment link only where useful. |
| Clinic gallery | Avoid a repetitive equal-tile grid. Use one lead photograph and a small supporting sequence, with consistent gutters and intentional edges. | Use the actual clinic. Select crops around meaningful features and use captions where they help visitors orient themselves. | Skip carousel controls. On phones lead with the strongest photograph and follow with a short vertical sequence. |
| FAQs | Questions and answers need enough room to wrap. Use a narrow readable accordion with clear open and focus states, and align its intro with the opening question on wide screens. | Use branded type, rules and spacing. Keep the FAQ text-led. | Offer a contact link after the list for questions that remain. Use full-row touch targets on mobile. |
| Contact and footer | Group visit information, appointment action and policies into clear blocks. Give the final booking CTA visual prominence while keeping actual contact details visible. | Use the verified mark and an approved high-contrast brand treatment. The gallery already supplies the photographic finish. | On mobile show contact details, a full-width booking action where useful, then policies. Separate the action from phone, email and directions links. |

## Responsive review of the proposed layouts

This is a review of the written layout specification. No rendered desktop, tablet or mobile wireframes were available to inspect. The following matrix defines the intended behaviour for every section at the ten requested widths. Wider variants inherit decisions from the previous tier unless shown otherwise.

| Section | 360 px | 375 px | 390 px | 430 px | 576 px | 768 px | 992 px | 1200 px | 1440 px | 1920 px |
|---|---|---|---|---|---|---|---|---|---|---|
| Header and hero | Collapsed menu, stacked copy and image | Check logo clearance | Hold CTA before image | Relax crop if subject permits | Increase gutters | Use a wide image below copy | Expand nav, split 5/7 | Enlarged image, bounded copy | Align section edges on `xxl` grid | Hold grid, extend background |
| Consultation | One column, full-width submit | Check error wraps | Keep labels above fields | Add field breathing room | Keep one form column | Intro and form may sit side by side if labels fit | Use 5/7 split, pair short fields | Limit form width | Align both blocks to grid | Hold field widths |
| Founder | Heading, portrait, bio | Check face position | Hold portrait crop | Add spacing around bio | Cap portrait width | Split 5/7 | Offset the portrait on the grid | Increase editorial space | Cap biography measure | Hold portrait and text widths |
| Approach | Stacked ruled text | Check multiline headings | Hold stack | Expand vertical rhythm | Keep one reading sequence | Intro beside statements | Use 4/8 split | Add whitespace between groups | Align to grid edges | Hold text measure |
| Treatments | Stacked category groups | Check title wrapping | Keep controls in flow | Use wider crops as suitable | Keep stacked order | Use 6/6 rows | Vary image proportions | Offset selected imagery within grid | Limit description width | Hold row widths |
| Journey | Vertical ordered list | Check step wrapping | Hold list | Increase gap between steps | Retain one column | Arrange two steps per row in order | Hold two per row | Four in one row if copy fits | Balance column gaps | Hold step widths |
| Skin concerns | Context then list | Check label wrapping | Hold single list | Add spacing around notes | Keep list grouped | List beside supporting copy | Allow verified image in support column | Cap list width | Align list and support to grid | Hold text measure |
| Technology | Intro, image, detail | Keep device labels visible | Hold stack | Check crop edges | Cap image width | Split image and copy | Use asymmetric split | Add room for risk information | Align to grid edges | Hold composition |
| Pricing | Stack name, price and terms | Check long prices wrap | Keep terms adjacent | Fit price beside name only when room allows | Align price column where possible | Use ruled rows with flexible names | Keep terms directly under each title | Cap pricing list width | Hold column proportions | Hold pricing measure |
| Gallery | Lead photo then vertical sequence | Check edge crops | Hold sequence | Allow taller lead image | Increase gutters | Use two columns | Lead and supporting images | Refine asymmetric composition | Use bounded gallery width | Hold image widths |
| FAQs | Full-row wrapped controls | Check icon clearance | Hold single accordion | Increase space before contact link | Cap text measure | Retain one accordion column | Place intro beside accordion | Limit answer width | Align both columns | Hold answer measure |
| Contact and footer | Details, CTA, policies stacked | Check email wrapping | Hold full-width CTA as needed | Space contact links for touch | Group short links as space allows | Pair compatible contact blocks | Split contact and appointment panels | Align footer groups | Use bounded container | Hold column widths |

### Mobile, tablet and desktop findings

- **Mobile, 360–576 px.** Preserve the first-screen path to booking and treatments, prioritise legible forms and keep media from pushing actions down. The first four test widths use one reading order with small adjustments for wrapping, gutters and crop. At 576 px, use extra space before adding columns.
- **Tablet, 768 px.** Keep the hamburger and stacked hero. Introduce two columns for founder, treatments, journey, technology and gallery where their content fits. Keep form controls full-width within their available column until there is room to pair fields.
- **Desktop, 992–1920 px.** Open navigation and introduce an editorial hero split at 992 px. Increase image scale and section spacing at 1200 px. Use Bootstrap's `xxl` breakpoint at 1400 px and inspect at 1440 px. At 1920 px, allow section backgrounds to extend while keeping readable text measures and a bounded grid.

## Brand, imagery and accessibility

- Use only Eterna's verified palette, typography and logo. Document type sizes, spacing, button states and colour contrast once the brand assets are available. Give the hero and gallery the strongest images. Use text-led sections between them to establish rhythm.
- Prioritise the hero image, founder portrait, representative treatment images, any verified device photography and clinic imagery. Confirm usage rights, source, dimensions and crop focal points. Reserve image space and plan responsive variants. Keep optional images out where they add little.
- Use visible focus, labelled controls, logical tab order and legible contrast. Give the menu, form and FAQ enough room for keyboard, touch and zoom. Check mobile open and error states with long content. Respect reduced motion.

## Visitor journey and booking

The hero should explain Eterna's verified service scope and offer direct paths to treatments and booking. The early consultation section explains what the appointment covers and separates booking from asking a question. Treatment summaries should show available categories in plain language and point to consultation when suitability depends on assessment. The journey explains what happens next. Contact information and the final appointment CTA give visitors a way to act after reviewing the page. Use a consistent appointment label wherever the link opens the booking service.

The planned path is **hero or treatment information → consultation information or direct booking → verified booking service → provider confirmation**. The separate enquiry path is **form → approved recipient → confirmation after successful submission**, with an accessible error state when submission fails. These routes are documented at design level. Their destinations and confirmation behaviour still need verification.

## Outstanding decisions

1. Recover the original Eterna site or an approved export. Verify the service catalogue, consultation process, concerns, technology, practitioner details, prices and terms, FAQs and contact details. Review public healthcare advertising copy and imagery before release.
2. Confirm the appointment URL, form recipient, fields, privacy wording and confirmation behaviour. Decide how enquiries should be handled if a form destination is unavailable.
3. Confirm the original logo, palette, font files and image selections. Approve hero focal point, portrait crop, service imagery and gallery order. Use the verified material to complete the design system.
4. Complete desktop, tablet and mobile wireframes with representative verified copy and imagery. Check real heading wraps, image crops, content fit and booking prominence at the specified widths. Browser and interaction checks remain for implementation.
5. Review these proposed refinements and record explicit approval in [Design Approval](DESIGN_APPROVAL.md) before development.
