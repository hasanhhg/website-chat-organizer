# Chat Organizer

Landing page and docs for **[Chat Organizer](https://chat-organizer.com)**, a free
Chrome extension that automatically sorts your **Claude.ai** and **ChatGPT** chats
into projects in one click.

**[chat-organizer.com](https://chat-organizer.com)** · **[Add to Chrome](https://chromewebstore.google.com/detail/bipbaacophbcpboieghjoigjlbemchcm)**

## What it does

Hundreds of unsorted chats and no way to find anything? Chat Organizer scans up to
your 200 most recent chats on Claude.ai or ChatGPT, works out what each unorganized chat is about
using a multilingual keyword wordlist plus AI for ambiguous titles, and shows you a
full preview before anything moves. One click applies the plan, sorting approved matches
into the right project and cleaning up empty projects automatically.

- No API key, no account, no setup
- Works on both **claude.ai** and **chatgpt.com**, pick the platform in the popup
- Nothing is ever deleted, chats are only moved
- Chat content never leaves your browser; only short titles are sent for AI
  categorization when needed
- Zero tracking, zero telemetry shipped in the extension itself

## Guides

- [How to organize Claude.ai chats](https://chat-organizer.com/how-to-organize-claude-chats.html)
- [How to organize ChatGPT chats](https://chat-organizer.com/how-to-organize-chatgpt-chats.html)
- [How to find old ChatGPT conversations](https://chat-organizer.com/how-to-find-old-chatgpt-conversations.html)
- [Best AI chat organizers compared](https://chat-organizer.com/best-ai-chat-organizer.html)
- [Privacy policy](https://chat-organizer.com/privacy.html)
- [Changelog](https://chat-organizer.com/changelog.html)

## Measurement: events and UTM links

GA4 measurement ID `G-EZG37BF12B`. `consent.js` loads Google Analytics and Microsoft
Clarity only after a visitor clicks Accept (Consent Mode v2, choice in localStorage
`co-consent`). All 20 sitemap pages include the shared script, including the three guides
and the comparison page.
Local previews never load either measurement service. Visitors can reopen Cookie settings
and withdraw consent; withdrawal clears analytics cookies and reloads the page.

### Events the site sends

| Event | Key event | Parameters | When |
|---|---|---|---|
| `add_to_chrome` | yes | `button_location`: `nav`, `hero`, `mid_band`, `bottom_cta`, `article` or `footer` | a click on any Chrome Web Store link |
| `language_select` | no | `selected_language` | a choice in the language menu |

GA4 adds `page_view`, `session_start`, `first_visit`, `user_engagement`, `scroll`,
`click` (outbound links) and the rest of enhanced measurement on its own. `purchase`
exists as a key event in every GA4 property and cannot be deleted; nothing is sold here,
so it never counts. The separate Chrome Web Store GA4 property `536839144` receives
Store events. Its `install` event is a key event from 2026-10-20. A website CTA click
and a Store install are separate measures; these reports do not match individual people.

Rules for a new event:

- Lowercase snake_case, `object_action`, at most 40 characters. Never rename an existing
  event: the history and the key event break.
- A new `button_location` value goes into `locationMap` in `consent.js`, never a new event.
- Register a new parameter as a custom dimension before it goes live. GA4 does not report
  parameters backwards.
- Never a chat title, project name or anything else from the extension in an event.

### UTM links

Every link you place yourself that points to this site from outside (a post, a video,
a directory listing, an ad, a mail) gets these three, always lowercase, words joined
with a hyphen:

| Parameter | Allowed values | Example |
|---|---|---|
| `utm_source` | the platform or place: `reddit`, `x`, `linkedin`, `youtube`, `producthunt`, `github`, `hackernews`, `newsletter`, or the directory's domain name | `reddit` |
| `utm_medium` | only: `social` (ordinary post), `paid_social` (paid post), `cpc` (paid search), `email`, `referral` (a directory, article or partner site), `video` (a link under a video) | `social` |
| `utm_campaign` | `yyyy-mm-subject` | `2026-10-chatgpt-launch` |
| `utm_content` | optional, to tell two links in one post apart | `top-comment` |

Example: `https://chat-organizer.com/?utm_source=reddit&utm_medium=social&utm_campaign=2026-10-chatgpt-launch`

- Only these `utm_medium` values: GA4 sorts channels on that word, and a home-made one
  lands in "Unassigned" and spoils the channel report.
- Never put UTM on links inside the site: keep campaign tags for incoming links so
  attribution stays clear.

Store links from this website use `utm_source=chat-organizer.com`, `utm_medium=referral`,
`utm_campaign=2026-10-website` and a page/button `utm_content`. This gives the Store
a complete campaign label. The old `ext_sidebar / (not set)` traffic came from a
link absent from the current sources, so its old labels cannot be repaired retroactively.

## Verification

Run `node --check consent.js` and `python check-analytics.py` (Python Playwright with
Chromium installed). The browser check covers consent on all sitemap pages, translated
privacy links, guide CTA events, withdrawal and previews without sending analytics.

## Lessons (read before similar work)

**Build**
- `build_i18n.py` owns the 13 `/{lang}/index.html` pages AND `sitemap.xml`. Edit `index.html`,
  then run the build; never hand-edit its output. A new page goes into the list in
  `write_sitemap()`, or the next build silently drops it from the sitemap (happened 2026-11-12).
- The per-language `utm_content` labels (`nl-hero`, `ar-nav`) were once hand-edited into the
  output, so a rebuild reset them to `index-*`. The build now writes them itself (2026-11-12).
  After every build, `git diff --ignore-cr-at-eol` should show only what you meant to change.
- A new page also goes into `llms.txt` and the page count in `check-analytics.py`.

**Growth**
- 3 of 4 Store installs come from this website (Store GA4 property 536839144, `install` by
  `sessionSource`), not from Store search. Site traffic is the lever. Measured 2026-11-12:
  106 of 140 installs in 28 days came from chat-organizer.com, 14 from chatgpt.com.
- Search Console impressions for "best ...", "chrome extension for ...", "... tools" went to the
  homepage at position 4 to 8 with zero clicks: wrong page type for that intent. That is why
  `best-ai-chat-organizer.html` exists.
- Facts about rival tools come only from their own Store listing or pricing page, with the
  check date on the page. Recheck them every three months; prices change.

**Measurement**
- GA4 and Clarity only see visitors who click Accept, so they undercount. In the 28 days to
  2026-11-29, Google search alone sent 270 clicks while GA4 counted 62 sessions. For totals read
  Search Console and the Cloudflare worker calls; use GA4 for which buttons people click.
- All five feeds (GA4, Search Console, Bing, Clarity, Cloudflare) come from `sitedesk portal
  snapshot --site chat-organizer.com`, and the Store property 536839144 through `sitedesk ga4`.
  Weekly active users and uninstalls exist only in the Chrome Web Store developer dashboard.

**Cloudflare**
- Cloudflare is the registrar and the DNS for chat-organizer.com, nothing more. The site
  records are DNS only (grey cloud): visitors go straight to GitHub Pages, which also does the
  HTTPS redirect. So the zone's SSL, TLS, HSTS, cache and bot settings do nothing for this
  site. Checked 2026-11-30 (no `cf-ray` header, A records are GitHub's own IPs).
- Before anyone turns the proxy on: set minimum TLS to 1.2, Always Use HTTPS on and SSL to
  Full (strict) first (on 2026-11-30 they stood at 1.0, off and Full), and check that
  Cloudflare's AI crawler blocking does not override our `robots.txt`.
- The saved Cloudflare key can read zone settings and the `claude-organizer` Worker, not DNS
  records, DNSSEC, rules or bot settings. Read DNS from public lookups; the rest needs the
  dashboard.
- Worker health on 2026-11-30: the AI check answered correctly 3 of 3 times and a call without
  the client token got 403. Its error count alone proves nothing (see the extension's notes).

## Decisions

- 2026-11-12: Added one honest comparison page (`best-ai-chat-organizer.html`) for the
  "best AI chat organizer" searches, with a "we make Chat Organizer" disclosure and Chat
  Organizer's own limits listed. Rejected: rewriting the homepage title for CTR (no evidence the
  title was the problem) and several near-duplicate "X alternative" pages (thin, and Google
  treats them as one topic). No FAQ or HowTo markup on it: Google no longer shows those results.
  Review its clicks against this baseline around 2026-12-10.
- 2026-10-20: Reuse the shared consent script on the guides and label their CTA clicks
  `article`; separate page-specific trackers would drift. Keep preview hosts out of
  production measurement and permit withdrawal from every page.
- 2026-11-11: Keep `ad_storage`, `ad_user_data` and `ad_personalization` denied, also after
  Accept. The banner only asks for analytics cookies and the site runs no Google Ads. GA4's
  tag diagnostics therefore shows "Urgent: 0% consent rate detected in some regions". That
  warning is about ad signals only and is expected. Rejected: granting ad consent on Accept,
  because the banner never asked for it and it would undercut the privacy-first positioning.

## About this repo

This repo holds the static marketing site (GitHub Pages, custom domain
`chat-organizer.com`). The extension itself is a separate, private repository.

Not affiliated with Anthropic or OpenAI. Claude is a trademark of Anthropic, PBC;
ChatGPT is a trademark of OpenAI.
