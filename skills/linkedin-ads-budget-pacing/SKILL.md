---
name: linkedin-ads-budget-pacing
description: 'Compares LinkedIn Ads spend with the monthly or flight budget: which campaigns are ahead, behind or stalled, where they will end, the likely cause, and whether a small budget move makes sense. Use when asked "are we on budget on LinkedIn", "why is my LinkedIn campaign not spending", "will the LinkedIn budget run out early" or "where should I move LinkedIn budget". For lead cost and waste use linkedin-ads-audit.'
---

# LinkedIn Ads budget pacing

The user learns whether each campaign will land on its budget.

## Before you start

Ask for what is missing:

- Planned spend per campaign for the month or flight, with start and end dates. Without a plan, assume daily budget × days, or the total budget, spread evenly, and say so.
- The target cost per lead or conversion.
- The date of the last edit to budget, bid, audience or ads.

Leave today out, it is not complete. State the exact dates. This skill changes nothing without a clear yes.

Level names: the tools say campaign group > campaign > creative. Newer screens call these campaign > ad set > ad.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace`. If LinkedIn Ads is not connected, offer a link from `ryze_create_connection_link` (provider `linkedin_ads`) or work from files.
2. Call `linkedin_ads_list_accounts`. With several accounts, ask which one. Note the currency.
3. Call `linkedin_ads_list_campaign_groups` for group budgets and `linkedin_ads_list_campaigns` for status, daily budget, total budget and bid.
4. Call `linkedin_ads_get_performance` with `level: campaign` for three date ranges (`date_from`, `date_to`): period start to yesterday, the last 7 full days and the last 3 full days. Each call returns one total, not daily rows.

If an answer is marked `incomplete`, read one campaign group at a time. If a campaign has no row, call again with its `campaign_id` before you treat its spend as zero. If a tool says a plan is needed, say so once and offer files.

**From files.** Campaign Manager export, report type Ad set performance, time breakdown Daily: date, name, Total Spent, Leads, Conversions. Add a screenshot of the budget and schedule.

## Checks

1. **Where the budget sits.** On the campaign, or shared by the group. For a shared budget, add up its campaigns and judge the group.
2. **Pace.** Expected spend = plan × full days passed / days in the period. Pace = spent / expected. Example: plan 3,000, 10 of 30 days passed, 1,000 expected, 600 spent: pace 60%.
3. **Verdict (rule of thumb).** Stalled: no spend in the last 3 full days while it should run. Behind: pace under 90%. Ahead: over 110%. On track: in between.
4. **Forecast (an estimate).** Spend so far + average daily spend of the last 7 days × days left. Never forecast above a total budget. If the budget runs out early, give the date.
5. **One heavy day is normal.** LinkedIn can spend up to twice the daily budget on one day. For a campaign without an end date it stays within 7 times the daily budget from Monday to Sunday. A total budget is a hard limit.
6. **Why it is behind.** Check in this order. If nothing fits, say so.
   - The campaign or its group is paused, or the flight has not started or has ended.
   - No ad is serving: `linkedin_ads_list_creatives` with the `campaign_id`.
   - It was edited in the last 7 days: too early to judge.
   - The bid is under the range LinkedIn suggests, or the audience is very small. Ask for a screenshot of both.
7. **Can another campaign take more?** Rule of thumb: only if it used at least 95% of 7 × its daily budget in the last 7 days, has 10 or more results this period at or under the target cost, and had no edit in 7 days.
8. **Size of a move.** Rule of thumb: the smallest of three daily amounts: what the slow campaign leaves unused, 20% of its daily budget, and 20% of the other campaign's daily budget. Suggest no move if none passes check 7 or the slow one was edited in the last 7 days.

## Output

1. The answer in 2 to 3 sentences: will the budget land, the largest gap in money, the dates.
2. Table, problems first: campaign, budget, spent, expected, pace, forecast, verdict, cause.
3. Up to three next steps with amounts.
4. What was not checked.

## Changes

This skill can change the daily budget of a campaign that already has one, and switch campaigns on or off.

1. Show the account, the campaign with its id, the old and new value, and the possible cost: up to twice the new daily budget on one day, and the extra spend until the period ends.
2. Wait for a clear yes. For a move between two campaigns, lower the first, then raise the second.
3. Call `linkedin_ads_update_campaign_daily_budget` or `linkedin_ads_set_campaign_status`.
4. Call `linkedin_ads_list_campaigns` again and show the value now in place. Check again after 7 full days.

## Limits

- The server cannot change total or group budgets, bids or schedules. The user does that in Campaign Manager.
- It does not return edit history, suggested bids or audience size.
- In the first 7 days of a flight the forecast is weak.
