---
name: edit-and-publish
description: Use when someone wants to change a website they already have on Sitelas — copy, images, colours, sections, pages, navigation or SEO — or wants to publish, unpublish or undo a publish. Every change lands on a private draft. The live site changes only when the person explicitly says to publish.
---

# Edit and publish a Sitelas site

Every edit writes to the site's draft. The live address keeps showing the last published version until `publish` runs. Publishing changes what the public sees, so it needs the person's explicit go-ahead every time.

If the person's own instructions conflict with anything below, follow the person.

## Find the site and what's on it

- Call `list_sites` if you don't know which site they mean. If they have several, ask which one.
- Call `get_site` with `include: ["brief"]` before writing copy or changing the design, so new work matches the site's existing voice, colours and fonts.
- Call `get_page` to find the exact pieces of text and images to change. Before any change to the header or footer structure, call `get_page` with `view: "structure"` to see how it's nested.

## Make the change with the narrowest tool

| They want                                          | Use                                                                              |
| -------------------------------------------------- | -------------------------------------------------------------------------------- |
| Change words, links, button text or an image       | `patch_nodes`, all changes in one call                                           |
| Swap several photos                                | `replace_images_from_search`                                                     |
| Use a photo they attached                          | `upload_image` with `base64` and `image_target` (the spot from `get_page`)       |
| Use their own photo that isn't attached            | `get_editor_link` with `image_target`: a one-time link that adds it to that spot |
| Add a section                                      | `add_section`                                                                    |
| Remove or reorder things                           | `remove_nodes`, `move_nodes`                                                     |
| Add, copy, rename or delete a page                 | `add_page` (with `copy_of` to copy), `update_page`, `delete_page`                |
| Change colours or fonts site-wide                  | `set_theme`                                                                      |
| Blog posts, projects, team members and other lists | `list_content_items`, `add_content_item`, `edit_content_item`                    |
| How a list of them shows: order, count, card look  | `patch_nodes` on the list (see `lists` in `get_page`), `set_card_design`         |
| Search titles and descriptions                     | `update_seo`                                                                     |

A new page doesn't appear in the menu on its own. Add a menu link with `insert_nodes`, or tell the person it isn't linked yet. Rename a page's address only with `update_page`, which also updates links and redirects the old address.

Several of a kind go in one call: `edit_content_item` with `edits` for many items, `delete_page` with `slugs`, `delete_collection` with `content_types`, `remove_nodes` with every id. Use `delete_page`, `delete_content_item` and `delete_site` only when the person has asked for that deletion. Confirm before deleting a whole site.

## Pictures, payments and other sites' looks

- **Pictures of the site.** If your reply shows a picture of the site, take it with `screenshot_page` of the real site, or show none. Never illustrate the site with an image from web search. It is another business's photo, and the person will take it for theirs.
- **Payments.** Sitelas never takes or holds money. It can place one payment button per item that opens a Stripe Payment Link the owner creates and gives you; ask for the link and never invent one. Only `buy.stripe.com` and `billing.stripe.com` links work; any other link shows nothing to visitors. There is no cart, multi-item checkout, stock or order tracking. If the person needs a full shop, say plainly that it needs a dedicated e-commerce platform, and offer the payment-link buttons or an enquiry form instead.
- **Bookings and appointments.** Sitelas has no booking calendar: a site can't show free slots, take a reservation or stop double bookings. Say that first, before describing any booking flow. Then offer what it can do: a booking-request form (the visitor asks for a time, the owner confirms), or the scheduler they already use (Calendly, Cal.com, Doctolib and similar) placed on the page or linked from a button.
- **"Make it look like this site."** When they give a website address to match, call `capture_url` on it. It reads that site's colours, fonts and layout, so you don't have to guess them from web search.
- **Colour changes.** `set_theme` recolours what follows the theme. Elements with a fixed colour don't follow it, and `review_site` counts them. After a colour change, take a `screenshot_page` and confirm the new colour actually shows before saying it changed; patch the elements that kept the old colour.
- **Widgets.** A blank quiz or calculator has a script error that `review_site` reports as broken_widget; fix the script with `patch_nodes`. Widgets can't save anything between visits. Never ask the person to switch off Sandboxed (Secure).

## Show the change, then ask

1. Call `read_rendered_page` on the page you changed and confirm the change is there.
2. Share the preview link. Say plainly that the live site still shows the previous version.
3. Ask whether to publish.

## Publishing

- Call `publish` only after a clear yes, such as "publish it" or "make it live". "Change X" is not permission to publish X.
- To publish or take down a single page on a site that is already live, use `publish` or `unpublish` with its `page_slug`.
- Use `unpublish` (take the site offline) and `undo` with `what: "last_publish"` (go back to the previous published version) only when the person asks for exactly that.
- If `publish` is refused because of their plan (`billing_gate`), pass the message on as it is. Never take another site offline to make room.
- After publishing, give the live address and stop. Don't publish again unless they ask.

If they'd rather make a small change themselves, `get_editor_link` gives them the visual editor for the right page.

If `upload_image` says the attached photo's data stops early, the file is too large to pass through the chat: don't resend it, give them a `get_editor_link` with `image_target` instead. In Claude Code, a photo on disk goes up with `upload_image` and `mode: "link"`.

When you give someone a one-time photo link, Sitelas can't tell you when they have used it. When they say they're done, check the spot's image in `get_page` before saying it worked.
