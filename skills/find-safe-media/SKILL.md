---
name: find-safe-media
description: Find free images, video or audio the user may use in monetized videos, blogs, ads or products, with a ready-to-paste credit line for each file. Use when the user needs stock-free media, asks whether a file is safe to use commercially, or needs attribution text.
---

# Find safe-to-use media

Use the `pocketcrew--credit-ready-media-finder` tool from the Apify connector. It searches Wikimedia Commons, Openverse, NASA and the Met Open Access collection at once and returns the licence, a credit line and risk flags for every file.

## Steps

1. Turn the request into short search terms, one subject per query ("red fox", "moon rover"). Two to five queries is usually enough.
2. Pick `mediaType`: `image` (all sources), `video` (Commons, NASA) or `audio` (Openverse).
3. Keep the safe defaults unless the user says otherwise: `commercialOnly: true`, `allowShareAlike: false`, `allowNoDerivatives: false`, `excludeAiGenerated: true`.
   - Turn on `allowShareAlike` only if the user accepts that their edited work must carry the same licence.
   - Turn on `allowNoDerivatives` only if they will use the file unedited (no crop, no cut).
4. Set `maxResultsPerQuery` to what the user needs (default 20). Each result is billed, so do not ask for 50 when they want 3.
5. Run the tool, then show the best files first: risk `low` before `medium`, then larger `width`.

## How to present results

For each file give: title, a link to `page_url`, the licence in plain words, and the `credit` line exactly as returned. Collect all credit lines at the end in one block the user can paste into a video description or page footer.

Always say:
- The licence data comes from each library and is not a legal guarantee; check the source page before high-stakes use.
- NASA items carry no licence label. NASA media is generally not copyrighted, but logos, people and third-party material have their own rules.
- Files flagged `high` risk need a manual look before use.

## When the tool is not available

If the Apify connector is not connected or the user has no Apify account, say that this skill runs a paid Apify tool (a fraction of a cent per result), and that they can connect Apify by signing in when Claude prompts, or use the tool directly on the Apify Store.
