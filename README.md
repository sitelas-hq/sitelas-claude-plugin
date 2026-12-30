# Website Builder by Sitelas

![Sitelas](.claude-plugin/icon.png)

Build, edit and publish real websites from Claude. [Sitelas](https://sitelas.com) is
the website builder for AI agents: describe a site, review it on a private preview
link, and publish it on your own address when you say so.

This plugin works in Claude chat, Cowork and Claude Code.
It bundles the Sitelas connector with five skills that tell Claude how to use it well.

## Install and connect

1. Add **Website Builder by Sitelas** from the plugins page in Claude (or `/plugin` in Claude Code).
2. On the plugin's page, connect **Sitelas** under Connectors and sign in to Sitelas
   (free). Approve access in the browser window that opens.
3. Ask Claude, for example:

> Build a warm, hand-made one-page website for my bike repair shop, with opening hours and a contact form.

### Or add the Sitelas marketplace

This repository is also a plugin marketplace that lists both Sitelas plugins: this one,
and **Business Websites by Sitelas** for local trades and services.

- **Claude (web, desktop):** on the plugins page, choose **Add marketplace** and enter
  `sitelas-hq/sitelas-claude-plugin`.
- **Claude Code:**

  ```
  /plugin install sitelas --marketplace sitelas-hq/sitelas-claude-plugin
  ```

  or, for the business plugin:

  ```
  /plugin marketplace add sitelas-hq/sitelas-claude-plugin
  /plugin install sitelas-business-websites@sitelas
  ```

Install one of the two: both connect the same Sitelas account.

## What's inside

**Connector.** `.mcp.json` points Claude at the Sitelas MCP server,
`https://sitelas.com/api/mcp`, the same server as the Sitelas listing in the Claude
connector directory. You sign in with OAuth; the plugin holds no keys or tokens.

**Skills.**

- `get-started`: when you have just connected or only say hello, finds your sites and gets you to a first concrete step.
- `build-a-website`: picks a designer-made template, customizes every word and image for your business, checks the result and shares a preview before anything goes live.
- `edit-and-publish`: changes copy, images, colours, sections, pages and SEO on a private draft; publishes, unpublishes or undoes only when you say so.
- `answer-form-messages`: reads the messages your site's forms collect and drafts replies for you to send yourself.
- `launch-on-a-domain`: connects your own domain, walks you through the DNS records, sets search titles and descriptions, adds your analytics IDs and points you to your sitemap.

## What it does and doesn't do

- The plugin itself runs no code on your machine: no hooks, no scripts, no local server.
  Everything Claude does goes to the Sitelas server under your own Sitelas account, and
  Sitelas handles it as its [privacy policy](https://sitelas.com/privacy) describes.
- Changes land on a draft. The live site changes only when you tell Claude to publish.
- Sitelas edits only sites hosted on Sitelas. It doesn't export code, draw logos or run a shop.
- Form messages contain visitors' personal details. Claude reads them only when you ask
  and never sends email for you.

Docs: [sitelas.com/docs/agents](https://sitelas.com/docs/agents) ·
Privacy: [sitelas.com/privacy](https://sitelas.com/privacy) ·
Terms: [sitelas.com/terms](https://sitelas.com/terms) ·
Support: contact@sitelas.com

MIT licensed. Made by Code Axiom LLC.
