---
name: build-a-website
description: Use when someone asks for a new website, landing page, portfolio or one-page site on Sitelas, such as "build me a site for my bakery" or "make a portfolio for my photography". Picks a designer-made template that fits, customizes every word and image for this business, checks the result, and shares a private preview before anything goes live.
---

# Build a website

Sitelas sites start from a designer-made template and are then customized for this business. A site still showing the template's sample business looks to the person like nothing was built. So customizing and checking come before sharing.

If the person's own instructions conflict with anything below, follow the person. If they say "just build it", stop asking questions and build from what you have.

## 1. Understand the brief

You need three things: what the business or person is, the look and feel they want, and the one thing a visitor should do (call, book, enquire, buy elsewhere, read).

If the request gives you almost nothing ("a bakery"), ask one or two short questions first. Otherwise, start building.

## 2. Pick the template

Call `find_templates` with what you parsed: `audience` and `keywords` (the business in the owner's words), plus `register_hint` (the mood) and `conversion_goal` when you know them. It returns the templates ranked for this brief (`audience` alone only browses).

- Use the best match unless something in its `antiCases` describes this person. In that case, skip it.
- Each match has a `score_pct`, a `match_quality` and sometimes a `caveat`. A `structural` match is usually still a good starting point. When the quality is `weak` or the score is low (roughly under 50%), say no template fits well, name the closest one and ask how to proceed.
- If the person wants to browse, call `find_templates` with `mode: "browse"`. Add `audience` to see one shelf, or `slugs` for the full detail of a shortlist.
- **"No template", "from scratch", "custom design".** When the person asks for that, don't pick a template. Call `get_example_fixtures`, follow its `_design_brief` (it shows the header, section, grid, colour and photo shapes that hold up on phones), and create the site with `create_site_from_fixture`. If you do start from a template anyway, your reply names it. Never describe a template-based site as made from scratch or custom-built.

## 3. Create the draft

Call `create_site_from_template` with `template_slug`, `site_name` and `brand_overrides`. Carry the brief's colours, and its fonts when it names a mood. If the template comes from a different line of work (for example a law-firm template used for a coaching business), also pass `page_slugs` so page addresses don't say "/attorneys".

The result includes a `manifest` listing every editable piece of text and every image. Work from it. Don't call `get_site` or `get_page` straight after creating.

## 4. Customize in one pass

- **Words:** one `patch_nodes` call covering every piece of template copy on every page, plus the header brand name. Write specific copy that the brief supports. Where you'd have to invent a fact (founding year, prices, an address), use a clear placeholder like "[your phone number]" rather than making one up.
- **Images:** one `replace_images_from_search` call for every image in the manifest. Start each query from its `suggested_query` when it has one, and make it specific to this business. Never type an image URL from memory. If the person attached their own photo, put it in place with `upload_image`: pass the `base64` and an `image_target` naming the spot. If the answer says the data stops early, don't resend it; give them a `get_editor_link` with `image_target` instead.
- **Palette:** if the brief's mood is very different from the template's, call `set_theme` with the new `colors` as well.
- **What they asked for:** build it on this first pass. If they named a contact form, prices or opening hours, they should be on the page you share.

## 5. Check your work

Call `review_site` and fix every phone_layout and broken_widget issue it reports. Its score measures structure, not taste, so "no issues" is not a description of how the site looks. When an answer carries `template_leftovers` (the template's sample phone, email or name still on the site), fix those first. Then call `read_rendered_page` on each page you built. Look for names, prices, phone numbers, addresses, FAQ answers or form options that still belong to the template's sample business, and fix them. They are your unfinished work, not the person's problem. Use `screenshot_page` only when the question is about how the page looks.

## 6. Share the preview and ask

Share the preview link (`preview-….sitelas.com`) and say that the real address stays empty until they choose to publish. Add a short list, at most four items, of guesses you made that the brief didn't settle, and invite corrections. Mention that they can also edit by hand at their site's `/edit` address.

Then ask whether to publish. Publish only on a clear yes, using `publish`, and never describe the site as live until that call has returned. Publishing is free and can be undone with `undo` (`what: "last_publish"`).

## Pictures, payments and other sites' looks

- **Pictures of the site.** If your reply shows a picture of the site, take it with `screenshot_page` of the real site, or show none. Never illustrate the site with an image from web search. It is another business's photo, and the person will take it for theirs.
- **Payments.** Sitelas never takes or holds money. It can place one payment button per item that opens a Stripe Payment Link the owner creates and gives you; ask for the link and never invent one. Only `buy.stripe.com` and `billing.stripe.com` links work; any other link shows nothing to visitors. There is no cart, multi-item checkout, stock or order tracking. If the person needs a full shop, say plainly that it needs a dedicated e-commerce platform, and offer the payment-link buttons or an enquiry form instead.
- **Bookings and appointments.** Sitelas has no booking calendar: a site can't show free slots, take a reservation or stop double bookings. Say that first, before describing any booking flow. Then offer what it can do: a booking-request form (the visitor asks for a time, the owner confirms), or the scheduler they already use (Calendly, Cal.com, Doctolib and similar) placed on the page or linked from a button.
- **"Make it look like this site."** When they give a website address to match, call `capture_url` on it. It reads that site's colours, fonts and layout, so you don't have to guess them from web search.
- **Quizzes, calculators and other widgets.** One `embed` per widget, inside a section with a real heading and text. Widgets run in a secure sandbox with no browser storage, so they can't save anything between visits: don't offer "save your result and come back later"; offer to send results through a form instead. If a widget shows blank, its script has an error that `review_site` reports; fix the script. Never ask the person to switch off Sandboxed (Secure).
- **Their language and their photos.** Reply in the language the person writes in. When a stock photo stands in for their own work (their portfolio, team, products or premises), say it is a placeholder and offer to put their own photos in.

## How to talk while you work

Describe what you're making ("starting from a warm editorial layout that suits a bakery", "writing the menu section") and leave tool names out. If asked which template you started from, say so plainly.
