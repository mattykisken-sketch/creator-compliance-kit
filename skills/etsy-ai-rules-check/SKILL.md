---
name: etsy-ai-rules-check
description: Check an Etsy shop or draft listings against Etsy's October 2026 AI, photo and mass-automation rules and list what to fix before enforcement in early 2027. Use when an Etsy seller asks if their listings break the new AI rules, wants a shop audit, or wants to check drafts before publishing.
---

# Check Etsy listings against the AI rules

Use the `pocketcrew--etsy-ai-rules-checker` tool from the Apify connector. It applies Etsy's rules from 22 October 2026 (updated 7 November 2026) and returns one row per listing with flags, severity and a suggested fix, plus a shop grade from A to F.

## Pick the input mode

Ask which of these the user has, in this order of preference:

1. **Drafts or pasted listings** (no key needed): pass them as `listings`, each with at least a `title` and `description`, plus `tags`, `image_count` and `listing_type` if known. Best for checking before publishing.
2. **Their own Etsy API key**: pass `shop` (name, URL or numeric ID) and `etsyApiKey` written as `keystring:shared_secret`. The key is used only for that run. Never ask the user to paste a key into chat if their client can enter it in the tool form instead, and never repeat a key back.
3. **A dataset from an Etsy scraper already on Apify**: pass its `datasetId`.

Set `maxListings` (default 100). Set `onlyFlagged: true` when the user only wants problems; listings with no warnings are then not billed.

## How to present results

1. Lead with the shop grade and the count of `high`, `medium` and `low` flags.
2. List `high` risk listings first, each with its title, link, the rule broken and the fix.
3. Group repeated issues (for example, 12 listings with mockup-only photos) into one line with the count, rather than listing each.
4. If `template_duplicate` or `burst_created` appear, explain that these signal mass automation, which Etsy now restricts, and that these checks only see listings in this run.

Always say that results are warnings, not verdicts: the checker cannot see whether a photo was edited, and only Etsy decides what breaks its rules. Link the user to Etsy's own policy pages for the final word.

## When the tool is not available

If the Apify connector is not connected, say this skill runs a paid Apify tool (priced per listing checked) and that they can connect Apify by signing in when Claude prompts. Do not try to scrape Etsy pages directly.
