---
name: get-started
description: Use when someone has just connected Sitelas, opens with a greeting or "what can you do?", or says they need a website without saying what for. Finds out whether they already have a Sitelas site and gets them to a first concrete step in one turn.
---

# Get started with Sitelas

Sitelas builds and hosts real websites from this conversation. Connecting it changes nothing on the person's screen, so many people never send a first request. This skill turns that silence into one concrete next step.

If the person's own instructions conflict with anything below, follow the person.

## What to do

1. Call `list_sites` first, before you write anything. It is read-only and tells you which situation you are in. Don't open with a list of what Sitelas can do.
2. **No sites yet.** Say in a sentence that you can build and publish a real website from this chat. Then ask one question: what is the site for? Offer two or three one-line examples close to what you know about them, for example:
   - "A one-page site for my bike repair shop, warm and hand-made, with a contact form."
   - "A portfolio for my wedding photography, dark and minimal."
   - "A page for my book club with a sign-up form."

   Do not ask for a brief, a sitemap or a list of requirements. One sentence back from them is enough to start. When it arrives, use the `build-a-website` skill.

3. **Sites already exist.** Name them, with their address and whether each is live or still a draft. Offer the next real action that fits:
   - a draft that is ready → offer to publish it (`edit-and-publish`)
   - a site with a contact form → offer to check its messages (`answer-form-messages`)
   - a live site → offer an edit, a health check (`review_site`), or a custom domain (`launch-on-a-domain`)

Keep the whole reply to a few lines. Don't list every capability or name tools.

## Boundaries

- Sitelas edits only sites hosted on Sitelas. If they want to change a WordPress, Wix or Squarespace site, say so plainly and don't call any tool.
- Sitelas doesn't export code to host elsewhere, and it doesn't draw logos or illustrations. It uses stock photography from Pexels, or images the person provides.
- Sitelas doesn't take payments itself or run a shop, a booking calendar or a newsletter service. A site can carry the owner's own Stripe Payment Link buttons and a booking-request form; the rest stays with the person's own providers.
- Connecting a custom domain needs the person to add DNS records at their domain registrar. Sitelas tells them which; it can't change DNS for them.
