---
name: linkedin-ads-insight-tag-check
description: 'Finds out why LinkedIn website conversions are missing or counted twice: compares spend with recorded conversions, then walks through the Insight Tag, the conversion rules and the pages they depend on. Use when asked "LinkedIn shows zero conversions", "check my LinkedIn Insight Tag", "why does LinkedIn show more conversions than we got" or "is LinkedIn tracking working". Not for LinkedIn form leads, which do not need the tag; use linkedin-ads-audit for those.'
---

# LinkedIn Insight Tag check

The user learns which conversions are not recorded or are counted twice, the likely cause, and the exact fix.

The Insight Tag is a small LinkedIn script on the website. A conversion rule tells LinkedIn which page visit or action counts.

## Before you start

- Ask for the symptom: none, too few, or too many conversions.
- Ask for the target cost per conversion. If there are too many, ask for the real count from the form tool or CRM. Counts only, no names or emails.
- Default dates: the last 28 full days. State them.
- This skill reads and explains. It changes nothing in the ad account or on the site.

## Get the data

The server shows results, not the setup. It does not return tag status, Partner ID, conversion rules or their attached campaigns. Those come from the user.

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first, ask which one, and pass it as `workspace`. If LinkedIn Ads is not connected, offer a link from `ryze_create_connection_link` (provider `linkedin_ads`) or work from files.
2. Call `linkedin_ads_list_accounts`. With several accounts, ask which one.
3. Call `linkedin_ads_list_campaigns` and note the objectives.
4. Call `linkedin_ads_get_performance` with `level: campaign` for the 28 days (`date_from`, `date_to`) and for the 28 days before. Use the conversions column, not leads.
5. If conversions stopped, call it again for single weeks, then single days, to find the date.

If an answer is marked `incomplete`, narrow the request. If a tool says a plan is needed, say so once and offer files.

**From files.** Campaign Manager export, report type Ad set performance: name, Total Spent, Clicks, Conversions.

**Always from the user:**

- Screenshots of the conversion tracking page and of each rule: status, page match, attached campaigns. Newer screens call campaigns "ad sets".
- The Partner ID from the Insight Tag page in Campaign Manager.
- A page check. Open the landing page and each thank-you page, accept the cookie banner, open the browser's developer tools, choose Network, filter for `licdn` and then `ads.linkedin.com`, and reload. Send a screenshot of each page. In the Console, `window._linkedin_data_partner_ids` lists the Partner IDs.

## Checks

First, is zero really odd? Expected conversions = spend / target cost. Rule of thumb: with 3 or more expected and none recorded, suspect tracking before the ads. Under 1 expected, it is too early.

Then go through all of these. A site can have more than one cause.

1. **Rule not attached.** The rule must be active and attached to the campaigns. If a rule shows 0, look here first.
2. **Page match too strict.** An "exact" address stops matching when extra parameters are added, including LinkedIn's own `li_fat_id`. "Contains" with a stable part, such as `/thank-you/demo`, is safer.
3. **Tag missing.** Each page should load a script from `snap.licdn.com` and send a request to `px.ads.linkedin.com/collect`. LinkedIn says to expect status 302. A tag in the page source does not prove that it runs.
4. **Wrong account.** The Partner ID on the page must equal the one in this ad account. For event rules, the `conversion_id` in the page code must equal the rule's id.
5. **Counted twice.** Two rules that match the same page, or a page rule plus an event rule for one action, count it twice. Compare with the real count for the same dates.
6. **Blocked or doubled tag.** Look for a cookie banner, a content security policy, curly quotes from copy and paste, or an old second tag.
7. **Page without reload.** On sites that change pages without a full load, a page rule may never fire. The developer can call `window.lintrk('track')` on each page change or use an event rule.
8. **Wrong test.** A click on an ad preview or a direct visit to the page does not record a conversion, so it proves nothing.

Mark each check found, not found or unknown. Without evidence it is unknown, never fine.

## Output

1. The answer in 2 to 3 sentences: what is missing or doubled, the likely cause, the dates.
2. Table: check, what was seen, verdict.
3. Up to three fixes in order, each with the place to click or a short note for the developer.
4. How to confirm: click a live ad in a private window, finish the action, then wait up to 24 hours for the rule to show as active. LinkedIn may bill that click.

## Limits

- Screenshots show one moment. Consent and blocked scripts differ between visitors.
- Even a healthy tag misses some conversions. Never add an estimate to the recorded number.
- Do not judge campaigns on conversions from the broken period.
- Never ask for access tokens or passwords. The developer keeps them.
