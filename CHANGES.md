# Aurelia V5 change report (from V4)

## Changes
- **Homepage:** editorial split hero with an overlapping product card (desktop); staggered category mosaic; "For celebrations" pairing; ring feature with inset close crop; care, policy status and gifting list.
- **Images:** the four product photos match their names. V4 enlarged its 372px close crops; they now show at native size or smaller. Ring crop re-framed. Product cards are square. The hero is labelled: its jewellery is not in the sample collection.
- **Product pages:** vertical thumbnails (row on phones), quantity stepper, add-to-bag and saved feedback, specification table with unknowns marked "To be confirmed".
- **Collections:** filtering without page reload, piece count, sideways-scrolling categories on narrow screens, Save on the photo, full-width Add to bag.
- **About / Contact:** editorial layout; enquiry guidance; `?type=bulk` preselects gifting; stricter validation.
- **Accessibility and performance:** skip link, current-page marking, status announcements, Escape closes menu, fonts now self-hosted (licences included).

## Tested
Local static server, headless Chromium, widths 1440, 820 and 390, seven pages. All scripted checks passed on the final build:
horizontal overflow, broken or enlarged images (at 1x pixel density), internal links, console errors, axe-core automated rules,
category filters, search, sorting, save/unsave, thumbnails, quantity and totals, removal, checkout and enquiry validation and success, menu and Escape.
Screenshots were reviewed by eye.

## Not tested
Safari, Firefox, real devices, screen readers, high-density sharpness, Vercel hosting (including clean URLs). Nothing was deployed and GitHub was not touched.

## Open items
- Product images are about 620px and will look soft on high-density screens. They appear AI-generated to us; do not present them as studio photography.
- Each product has one photograph; the second view is a crop of it.
- Names, materials, sizes, prices, brand story, contacts and policies need confirmation from Aurelia.
