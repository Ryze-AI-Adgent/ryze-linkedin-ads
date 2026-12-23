---
name: linkedin-ads-creative-fatigue
description: 'LinkedIn Ads creative fatigue check with Ryze AI: compare click-through rate (CTR) week by week, and tell ad fatigue from a used-up audience or a shift in delivery. Gives one call per campaign: refresh, widen, hold or not enough data. Use when asked "are my LinkedIn ads fatigued", "why is my LinkedIn CTR dropping", "which LinkedIn ads should I replace" or "is my LinkedIn audience used up". For new text use linkedin-ads-copy.'
---

# LinkedIn Ads creative fatigue

The user learns which ads really lost strength.

## Before you start

- Ask when each campaign started and when its audience, bid or ads last changed. The server does not return these dates.
- **First week:** the first full week, Monday to Sunday, after the start or the last big change. If nobody knows, use the week 5 weeks before the latest one and say so.
- **Latest week:** the last full week. State both date ranges.
- Level names: the tools say campaign > creative. Newer Campaign Manager screens say ad set > ad.
- This skill changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace`. If LinkedIn Ads is not connected, offer a link from `ryze_create_connection_link` (provider `linkedin_ads`) or work from files.
2. Call `linkedin_ads_list_accounts`. With several accounts, ask which one.
3. Call `linkedin_ads_get_performance` with `level: creative` for the first week, the latest week and up to four weeks in between (`date_from`, `date_to`). Each call returns one total per ad.
4. Call `linkedin_ads_list_creatives` to see each ad's campaign, its status and whether it is serving.

Judge up to five campaigns with the most spend.

If an answer is marked `incomplete`, add a `campaign_id`. A missing row is unknown, not zero. If a tool says a plan is needed, say so once and offer files.

**From files.** Campaign Manager export, report type Ad performance, one file per week, time breakdown All: ad set, ad ID, Total Spent, Impressions, Clicks, Leads, Conversions.

**Always ask for this.** The server does not return frequency or audience penetration (the share of the audience that saw the ads). Ask for a Campaign Manager screenshot of frequency for both weeks and penetration for the last 30 days.

## Checks

Click rate = clicks / impressions, from the totals. Never average daily rates.

1. **Enough data?** Rule of thumb: at least 10 clicks in both weeks. If not, the call is "not enough data".
2. **Is the drop real?** With p as the combined click rate, z = (first rate - latest rate) / sqrt(p × (1 - p) × (1/n1 + 1/n2)), where n is impressions. The drop counts when z is 2 or more. Example: 210 clicks from 35,000 impressions, then 132 from 33,000: z is about 3.7, a real drop.
3. **Slide or step?** Read the weeks in between. A steady slide fits fatigue. A sudden step points to an edit, a new audience or a new bid. Ask what changed.
4. **One ad or all?** If one ad fell and the others held, that ad may be worn out. If all fell together, the cause is more likely shared: audience, bid or season. Get the screenshot before you suggest new ads.
5. **Shift in delivery.** The campaign rate can fall while every ad holds, because a weaker ad got more impressions. That is not fatigue.
6. **Audience used up?** Only with the screenshot. Rule of thumb: frequency up 20% or more, together with 30-day penetration of 35% or more. New ads would then go to the same people.
7. **Clicks hold but results fall.** Not fatigue. Check the form or landing page. For website conversions use linkedin-ads-insight-tag-check.

One call per campaign:

| Call | When |
|---|---|
| Refresh | A real, steady drop, and the audience is not used up. Without the screenshot, call it provisional. |
| Widen | Frequency rose and the audience is used up. |
| Hold | No real drop, a sudden step, or a shift in delivery. |
| Not enough data | Check 1 failed. |

## Output

1. The answer in 2 to 3 sentences: what to refresh first and the spend behind it.
2. Table: campaign, ad, click rate first and latest, z, weekly spend, call, reason.
3. Up to three next steps. Refresh: add one or two new ads before you switch the old one off. Widen: a new or broader audience, set by the user in Campaign Manager.
4. What was not checked.

## Changes

This skill can switch creatives on or off. It cannot create new ones.

1. Check that another ad in the campaign is serving. Pausing the only one stops the campaign.
2. Show the account, the campaign, the ad with its id, the old and new status, and the possible cost. An ad that is switched on spends from the campaign budget.
3. Wait for a clear yes, then call `linkedin_ads_set_creative_status`.
4. Call `linkedin_ads_list_creatives` again and show the new status.

Recommend pausing, not archiving.

## Limits

- LinkedIn calls frequency and penetration modelled numbers. Treat them as a direction.
- The data shows a change, not its cause. Holiday weeks do not compare well.
- There is no fixed "good" click rate here. Each ad is compared with its own past.
