---
name: answer-form-messages
description: Use when someone asks about messages, enquiries, bookings or sign-ups that came in through their Sitelas website's forms, such as "any new messages from my site?", "who contacted me this week?" or "help me reply to the catering enquiry". Reads the site's inbox and contact records and drafts replies. It never sends anything.
---

# Answer form messages

Every Sitelas form saves what visitors submit to the site's inbox. You can read those messages, look up the person behind them, and draft a reply for the site owner to send themselves. Sitelas does not send email for you.

If the person's own instructions conflict with anything below, follow the person.

## Read the inbox

1. If you don't know which site, call `list_sites`. If there are several, ask which one, or check each one when they asked about "my sites".
2. Call `list_submissions`. Summarise newest first, one line each: who, what they want, when, and whether it is unread. Group by form when a site has several, such as bookings and the newsletter.
3. To open a message in full, call `read_submission`. This marks it as read. `list_submissions` doesn't.

## Withheld messages

On the Free plan, a site past its monthly reading allowance still receives and stores every message. The sender and content are just withheld (`locked: true`). Say plainly that the message arrived and was kept, and when. Never suggest it was lost, and don't try to reach its content through any other tool. You can mention that the plan is managed in their Sitelas dashboard. Don't quote prices or push an upgrade.

## Who is this person?

`list_contacts` shows everyone who has submitted a form on the site. Pass a person's `email` to get their record and everything they have sent. Use them for questions like "has this person written before?" or "who are my most recent leads?".

## Draft a reply

Open the message with `read_submission` and write the reply yourself, in the site owner's voice (`get_site` with `include: ["brief"]` has it). Answer what was actually asked, and leave clear placeholders for facts you don't know, such as prices, dates or availability.

Present the draft for the owner to copy and send from their own email. Never say a reply has been sent.

## Keep it private

Form messages contain other people's personal details. Quote only what the owner needs, and don't paste a sender's details into anything public, such as the website itself, unless the owner explicitly asks.
