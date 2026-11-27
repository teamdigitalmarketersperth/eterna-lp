# Eterna Aesthétique project guidelines

## Project overview

Create a new, single-page website for Eterna Aesthétique, an Australian aesthetic clinic. Help visitors understand its services, prepare for a consultation and reach its existing booking system.

## Source websites

- [Skinvestment](https://skinvestment-aestheticconsultation.com/) informs the page flow, section order, early placement of the enquiry form and progression from founder introduction to treatment education, clinic imagery, FAQs and booking. Its copy, images, identity and clinic details are outside the scope of reuse.
- [Eterna Aesthétique](https://eternaaesthetique.com.au/) is the primary source for the clinic's brand, founder, services, concerns, technology, prices, FAQs, contact and booking information. Review the linked pages and media before designing or implementing the site. Record the origin of each factual claim and asset during content mapping. Leave unverified information out of the published site.

## Design and branding

Use Eterna's verified logo, palette and typography. Define the approved colours and type in CSS custom properties. Use generous whitespace, a clear heading hierarchy, restrained interactions and varied editorial compositions. Let the hero, founder story, treatment imagery and gallery have distinct layouts. Use the original homepage to verify the brand and content while creating a new composition for the landing page.

Use original Eterna imagery for the founder, clinic, treatments and technology where available. Preserve accurate captions and identities, size and compress local copies for the web, and set crop positions so significant details remain visible. Give informative images meaningful alt text and decorative images empty alt attributes. Use locally stored font files where available and licensed for reuse.

## Page structure

| Section | Content and layout |
| --- | --- |
| Hero | Original branding, a headline based on Eterna's messaging, one lead photograph and a prominent appointment link. |
| Consultation and booking | Explain the consultation and show a short, labelled enquiry form near the top. Connect booking to the verified booking URL and enquiries to an approved destination. |
| Founder | Pair Eterna's verified founder profile and qualifications with an original portrait, if available. |
| Why choose Eterna | Briefly present the clinic's verified approach to personalised care, technology and the client experience. |
| Treatments and services | Group verified services by category. Use editorial imagery and concise descriptions, with accessible disclosure controls for longer detail where useful. |
| Client journey | Present consultation, assessment, personalised treatment and ongoing care using Eterna's documented process. |
| Skin concerns | List concerns Eterna addresses and explain where suitability requires a consultation. |
| Advanced technology | Identify the verified devices or modalities and describe their role without unsupported claims. |
| Packages and pricing | Include verified prices, inclusions and material terms where suitable for public advertising. |
| Clinic experience | Show original clinic images in an asymmetric gallery that stacks on small screens. |
| FAQs | Use accessible accordions with answers sourced from Eterna. |
| Final CTA and contact | Repeat the booking link and provide verified clinic address, contact details, hours and relevant footer links. |

## Implementation rules

Use semantic HTML5, custom CSS3, Bootstrap 5.3 and vanilla ES6+ JavaScript. Use Bootstrap containers, rows, columns and gutters for the layout, flexbox and spacing utilities for alignment, and responsive components for navigation, forms and disclosures as appropriate. Load Bootstrap 5.3 from the official CDN before the project stylesheet. Use vanilla JavaScript for the preview interactions. Keep project scripts in vanilla JavaScript.

Define Eterna's visual system in custom CSS. Use brand variables for verified colours and typography, custom buttons and section compositions, and subtle transitions with reduced-motion support. Keep local paths relative so the finished page runs directly in a modern browser with internet access to the Bootstrap CDN. React, Next.js, Vue, Angular, Tailwind, jQuery, TypeScript, additional frontend frameworks, Node.js build tools, bundlers and compilation are prohibited. Show a booking or enquiry confirmation only when a configured service confirms the action.

## Responsive design and accessibility

Start with the mobile reading and keyboard order. Use a hamburger navigation, stacked content and form fields, comfortable touch targets, readable type, and full-width actions where helpful. Use responsive images with proportions and crops chosen for the section. Introduce balanced two-column layouts on tablets where content fits. On desktop, use a larger editorial hero, asymmetric compositions and consistent container alignment. [Design blueprint](DESIGN_BLUEPRINT.md)

Use the Bootstrap 5.3 mobile-first breakpoints in CSS pixels. Base styles cover widths below 576, with `sm` at 576, `md` at 768, `lg` at 992, `xl` at 1200 and `xxl` at 1400. [Bootstrap breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)

Before release, independently test every section at 360, 375, 390, 430, 576, 768, 992, 1200, 1440 and 1920 CSS pixels. Fix every overflow, overlap, clipping, alignment, spacing and crop issue, then retest. Use the checklist in the blueprint.

Use one main page heading, clear landmarks, logical headings, a skip link, visible focus, sufficient contrast and keyboard-operable controls. Use persistent form labels, appropriate input types and autocomplete values, and readable validation messages. Ensure mobile controls have comfortable touch targets. Respect reduced-motion preferences when using smooth scrolling or transitions.

## Australian healthcare advertising

Review public copy, photos, offers and links against current [Ahpra guidance](https://www.ahpra.gov.au/Resources/Advertising-hub) and [TGA guidance](https://www.tga.gov.au/resources/guidance/advertising-health-services-involve-therapeutic-goods). Avoid direct and indirect promotion of prescription-only medicines, unsupported claims, guarantees and prohibited testimonials. Preserve relevant suitability, risks and recovery information and verify professional titles before use. Where applicable, check terms for prices, packages and incentives. Discuss treatment options in the context of an individual consultation.

## Pre-release verification

Confirm the project documentation and required folder structure. Review semantic HTML and responsive CSS. Test mobile navigation, FAQ disclosures, keyboard use and form handling. Check all local assets, links and booking destinations. Review the page for placeholders, unsupported factual claims and prohibited dependencies before any release.
