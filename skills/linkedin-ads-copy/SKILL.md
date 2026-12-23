---
name: linkedin-ads-copy
description: 'LinkedIn ad copy with Ryze AI: write and review intro text, headlines and descriptions for single image ads, with character counts, one idea per version and a plan for the first test. Learns from current ads when results are available. Use when asked "write LinkedIn ad copy", "give me new headlines for my LinkedIn ads", "which of my LinkedIn ads works best" or "is this ad text too long". For a click rate that slides over weeks use linkedin-ads-creative-fatigue.'
---

# LinkedIn Ads copy

The user gets ready-to-paste ad text with character counts, and one clear test to run first.

## Before you start

Ask only for what is missing, in one message:

- The offer, the landing page or form, and the one action the ad should bring.
- Who it is for: job, seniority, company size.
- Proof you may use: numbers with a source, customer names, survey sizes. Also words to avoid.
- The goal that decides: cost per lead or conversion, or click rate if results are not tracked.

This skill only writes text. It changes nothing in the ad account.

## Get the data

The brief is enough to write. Current ads make the new text better.

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace`. If LinkedIn Ads is not connected, offer a link from `ryze_create_connection_link` (provider `linkedin_ads`), or go on with the brief.
2. Call `linkedin_ads_list_accounts`, then `linkedin_ads_list_campaigns`. Ask which campaign the text is for.
3. Call `linkedin_ads_list_creatives` with that `campaign_id`. It shows which post or content each ad promotes. The full ad text may not be in the answer. If it is not, ask the user to paste it.
4. Call `linkedin_ads_get_performance` with `level: creative` and the same `campaign_id` for the last 90 full days (`date_from`, `date_to`). State the dates.

If an answer is marked `incomplete`, use shorter dates. If a tool says a plan is needed, say so once and use files.

**From files.** The brief, the landing page text, and the current ads pasted with their ad IDs. For results, use a Campaign Manager export, report type Ad performance: ad set, ad ID, Total Spent, Impressions, Clicks, Leads, Conversions.

## Checks

For ads that already ran:

1. **Compare like with like.** Compare ads only inside one campaign (called ad set on newer screens). Between campaigns you mostly see the difference in audience.
2. **Enough data?** Rule of thumb: at least 1,000 impressions per ad to compare click rate, and at least 10 expected results per ad to compare results.
3. **Is the gap real?** Click rate = clicks / impressions. With p as the combined click rate, z = (p1 - p2) / sqrt(p × (1 - p) × (1/n1 + 1/n2)), where n is impressions. For one pair of ads, 1.96 or more either way is a clear gap. With 2 to 10 pairs, ask for 2.8. Ads in one campaign do not get a random share of the audience, so call it a reason to test, not proof.
4. **Say which metric won.** A higher click rate does not mean more leads.

For every new line:

5. **Length.** For single image ads LinkedIn gives these limits, spaces included:

| Text | Shown in full up to | Maximum |
|---|---|---|
| Intro text | 150 | 3,000 |
| Headline | 70 | 200 |
| Description | 100 | 300 |

Stay within the first number. Count with code if you can, not by eye.

6. **Point first.** The specific detail comes at the start of the intro text.
7. **Proof.** Every number, name or result comes from the user, the page or the data. Mark anything else `[needs proof]`.
8. **Plain voice.** Write as a colleague in that job would. No title case, no stock phrases, no questions that answer themselves.
9. **Same promise.** The ad and the page or form offer the same thing.
10. **One change.** Each version differs from its control in one thing: the angle, the opening or the proof.

## Output

1. Two sentences: what works now, or that there is no data yet, and what to test first.
2. If there are results, a table: ad, spend, impressions, click rate, results, text length, verdict.
3. Five versions by default, built on three angles: angle, intro text with count, headline with count, what changed.
4. One test: the current ad, the new ad, what stays the same, the metric chosen in advance, the spend limit and the end date. Suggest the A/B test tool in Campaign Manager, because it splits the audience.

The user pastes the text into Campaign Manager. Do not say an ad was created.

## Limits

- The server cannot create ads or edit ad text.
- The length limits above are for single image ads only. For video, carousel, document or message ads, use the counter in the Campaign Manager editor.
- Results do not show why people clicked. Treat patterns from one ad as an idea to test.
- Do not suggest switching off an ad from this comparison alone.
