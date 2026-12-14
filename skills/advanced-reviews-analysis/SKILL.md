---
name: advanced-reviews-analysis
description: Fetches Google Play reviews and turns them into an advanced report. Use when the user asks to analyze, summarize, or compare Google Play reviews, understand what users praise or complain about, check recent feedback, or explain low-rated reviews for an app name or package ID.
---

# Advanced reviews analysis

This skill produces a short structured report from a sampled set of Google Play app reviews, covering scope, summary, positives, negatives, feature requests, sentiment dynamics, authenticity, and key ratios, with findings weighted by review likes.

## When to apply

Use this skill when the user wants:

- a summary of what users say about an app;
- recent feedback, sentiment, or "main complaints / most-liked things";
- an analysis of low-star or high-star reviews;

## General flow

1. Define parameters and scope for analysis: app package ID, target language, filters, sorting and limits by reviews count or publishing date
2. Fetch reviews according to the defined parameters
3. Analyze them

## Allowed tools

This skill requires connection to the appgrade MCP.
Use the following tools of it:

| Tool | Purpose |
| --- | --- |
| `find_apps` | Define the app ID when it is not present in the user prompt. |
| `get_app_details` | Estimate the number of reviews; Additionally, get installs and rates count.|
| `get_app_reviews` | Fetch the reviews with metadata.|
| `get_review_history` | Use only when the analysis requires sentiment dynamics — how a single review's text or rating changed over time. |

## From prompt to parameters

Extract parameters from the prompt before calling anything. Ask only when a missing choice changes the result (ambiguous app name, language, or ratings scope).

| Parameter | How to choose |
| --- | --- |
| Reviews limit (execution limit, not an MCP parameter) | Limit how many reviews should be analyzed during the task: apply the limit either by number of reviews or by date range. If the user specifies neither, use limit of 500 reviews. Otherwise apply the user's limit, but never exceed 10,000 reviews. |
| `appId` | Package ID from the prompt, or resolved via `find_apps` when only an app name is given. |
| `sorting` | `NEWEST` is the default — use it unless the prompt asks otherwise. `MOST_RELEVANT` only when the prompt asks for "main themes" or relevance-ranked reviews; `RATING` only when ordering by rating is requested. |
| `rate` | Only when the user explicitly asks to analyze N-star reviews, or "bad" or "good" reviews. One call per star value (`1`–`5`); for a range, call each rating and merge. |
| `deviceType` | Only when a device is named: `PHONE`, `TABLET`, `WATCH`, `CHROMEBOOK`, `TV`, `CAR`. |
| `language` | Language from the prompt; default `en`. |
| `pageSize` | Up to `500` if the user hasn't mentioned a lower limit explicitly. For "all reviews", explain that only a sample is practical and state how many reviews you read. |
| `cursor` | Omit on the first call; pass `nextPageCursor` from the previous response until the sample target is met or the cursor is absent or repeats. |
| `fields` | `text`, `rate`, `postedOn`, `appVersion`, `deviceType`, `likesCount`; add `wasUpdated` when checking edits. |
| date window (no parameter) | No date-range filter exists: choose `NEWEST`, then filter fetched reviews by `postedOn` client-side. |

## Fetching

1. Call `get_app_reviews` with the chosen parameters.
2. Read `reviews` and keep `nextPageCursor`.
3. Paginate by passing `nextPageCursor` back as `cursor` until you reach the chosen `pageSize` sample or the cursor is absent.
4. Stop if a page is empty or the cursor repeats — do not loop.
5. If the request rejects `pageSize`, retry with a smaller value instead of dropping the call.

Rules that keep the analysis honest:

- Always request `fields`; fetching full review objects wastes context.
- Never pull hundreds of reviews "just in case". Pick a sample size from the user's depth request.
- Reviews depend on the `language` setting. State it in the result; do not imply global coverage.
- Reviews are only a subset of ratings. Compare sample findings with all-time stats from `get_app_details` (`avgRate`, `ratesCount`, `rates`, `reviewsCount`) and label each number's source.
- Use `get_review_history` only when sentiment dynamics matter (for example, the user asks whether a review's rating or text changed). Never call it for every review in a sample.

## Analysis

- Weight reviews by likes (`likesCount`): liked reviews should have higher weight than unliked ones — a theme backed by heavily liked reviews is a stronger signal than one with many zero-like mentions.
- Check authenticity: duplicates, copied text, spam, suspiciously short or off-topic reviews.

## Output

Keep the output concise and structured. Include the following:

- **Scope** — how many reviews were analyzed out of the total number (e.g., "500 newest reviews of 1,860,461 in total"), plus date range (if sorted by newest) app, package ID, and language. Each parameter on a new line.
- **Summary** — 1–4 sentences on the overall picture.
- **Positive points** — up to 3 things users praise.
- **Negative points** — up to 3 things users complain about.
- **Feature requests** — up to 3, only if present; omit this point when there are none. Distinguish user complaints from feature requests.
- **Dynamic** — how user sentiment changed over time, kept short (e.g., "sentiment declined", "sentiment inclined upward", "sentiment changed negatively after version 4.2").
- **Authenticity assessment** — how genuine and representative the reviews looks (spam, duplicates, copied text, suspiciously short or off-topic reviews).
- **Custom (optional)** — include only if the user asked for an additional kind of analysis.

Before generating the output, read [output-example.md](references/output-example.md).

Strictly follow its structure, formatting and level of detail.
