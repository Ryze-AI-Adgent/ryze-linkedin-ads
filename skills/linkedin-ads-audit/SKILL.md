---
name: linkedin-ads-audit
description: 'Reviews a LinkedIn Ads account and ranks the problems by the money they touch: missing results, spend without leads, cost per lead above target, ads that are on but not serving, and cheap leads that sales rejects. Use when asked "audit my LinkedIn Ads", "why are my LinkedIn leads so expensive", "which LinkedIn campaigns waste money" or "what should I fix first on LinkedIn". For progress against a monthly budget use linkedin-ads-budget-pacing.'
---

# LinkedIn Ads audit

The user gets a short list of problems, ranked by money, with the evidence and one next step for each.

## Before you start

- Ask for the target cost per lead or conversion, if there is one. Ask what sales counts as a good lead.
- Default dates: the last 28 full days, ending yesterday, against the 28 days before. Always state the exact dates.
- Level names: the tools say campaign group > campaign > creative. Newer Campaign Manager screens call the same levels campaign > ad set > ad. Say this once.
- This skill reads data and suggests changes. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace`. If LinkedIn Ads is not connected, offer a link from `ryze_create_connection_link` (provider `linkedin_ads`) or work from files.
2. Call `linkedin_ads_list_accounts`. With several accounts, ask which one. Note its currency.
3. Call `linkedin_ads_list_campaign_groups` and `linkedin_ads_list_campaigns` for status, objective and budgets.
4. Call `linkedin_ads_get_performance` with `level: campaign`, once for each period (`date_from`, `date_to`).
5. For the campaigns with the most spend, call it again with `level: creative` and `campaign_id`, and call `linkedin_ads_list_creatives` with the same `campaign_id`.

If an answer is marked `incomplete`, use shorter dates or one campaign group at a time. A missing row is unknown, not zero. If a tool says a plan is needed, say so once and offer files.

**From files.** Campaign Manager export, report type Ad set performance, for both periods: name, Total Spent, Impressions, Clicks, Leads, Conversions. An Ad performance export adds the ad level. Remove total rows.

## Checks

1. **Pick the right result.** Read the objective. For lead generation campaigns use leads from LinkedIn forms. For website conversion campaigns use conversions. Never add the two. Compute cost per lead yourself: spend / leads. Judge awareness and traffic campaigns on their own goal, not on leads.
2. **Are results recorded?** If website conversions are zero across the account, or stopped on one date, check tracking first with linkedin-ads-insight-tag-check. Do not call that spend wasted.
3. **Spend without results.** Expected results = spend / target cost. Without a target, use the account's own cost for the same result and say so. Rule of thumb: under 1 expected, too early to say. From 1 to 3 expected and none recorded, watch. With 3 or more expected and none recorded, pause candidate. First check that the form or landing page works.
4. **Cost against target.** Judge a campaign only if one result more or less would not change the verdict. Otherwise write "not enough data". Rule of thumb: 10 or more results at 1.5 times the target or higher is a clear problem.
5. **What moved the cost.** Compare both periods. If cost per click rose, look at bids, audience and ads. If results per click fell, look at the form, the page or tracking. Name a possible cause, not a proven one.
6. **Setup.** Look for active campaigns inside a paused group, active campaigns with no serving creative, and campaigns that rely on one creative.
7. **Lead quality.** Ask for lead and qualified lead counts per campaign from the CRM, for the same dates. Counts only, no names. Cost per qualified lead = spend / qualified leads. Leave out leads that sales has not had time to review. The cheapest leads are often not the best buy, so do not move budget on cost per lead alone.

## Output

1. The answer in 2 to 3 sentences: biggest problem, money involved, dates and currency.
2. Table: campaign, spend, results, cost per result, change, verdict.
3. Up to three next steps, each with the amount it touches.
4. A "not checked" list with the file that would settle each item.

## Changes

This plugin can switch campaign groups, campaigns and creatives on or off, and change a campaign's daily budget.

1. Show the account, the object with its id, the old value, the new value and the possible cost. Pausing a group stops all its campaigns. Switching something on starts spending, on one day up to twice the daily budget.
2. Wait for a clear yes to that exact change. Make one change at a time.
3. Call `linkedin_ads_set_campaign_group_status`, `linkedin_ads_set_campaign_status`, `linkedin_ads_set_creative_status` or `linkedin_ads_update_campaign_daily_budget`.
4. List the object again and show the value now in place.

Recommend pausing, not removal. Archive or delete only if the user asks for it in plain words. Deleting a campaign cannot be undone.

## Limits

- The server does not return form opens, reach, frequency, job titles or Audience Network results. Ask for an export or mark them "not checked".
- It cannot change bids, targeting, total budgets or ad text.
- With few results, say the data is too small and suggest no cuts.
