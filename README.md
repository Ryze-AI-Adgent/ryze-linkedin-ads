# LinkedIn Ads by Ryze AI

See where your LinkedIn Ads money goes and what to fix first. Your AI assistant checks spend, leads and conversions, tells you whether the budget will land, shows which ads are wearing out, finds gaps in conversion tracking and writes new ad text. You get short tables with the numbers behind each point. It works with your live account or with files you upload.

Ryze AI is independent of LinkedIn. LinkedIn does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my LinkedIn Ads for the last 28 days and tell me what to fix first."
- "Will we spend our LinkedIn budget this month, and which campaigns are behind?"
- "Why is the click rate on my LinkedIn ads dropping?"
- "LinkedIn shows zero conversions. What is wrong?"
- "Write five LinkedIn ads for our webinar, aimed at finance directors."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `linkedin-ads-audit` | "Which LinkedIn campaigns waste money?" | Problems ranked by money, with evidence and next steps |
| `linkedin-ads-copy` | "Give me new headlines for this ad" | Ad text with character counts and one test to run. You paste it in yourself |
| `linkedin-ads-budget-pacing` | "Are we on budget on LinkedIn?" | Pace, forecast and likely cause per campaign, and a budget move if it makes sense |
| `linkedin-ads-creative-fatigue` | "Which LinkedIn ads should I replace?" | A call per campaign: refresh, widen, hold or not enough data |
| `linkedin-ads-insight-tag-check` | "Check my LinkedIn Insight Tag" | The likely cause of missing or double conversions, and how to fix it |

If you ask for it and approve it, the assistant can switch campaign groups, campaigns and ads on or off, and change a campaign's daily budget.

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and a LinkedIn login that can open your ad account.
- **For files:** a Campaign Manager export with spend, impressions, clicks, leads and conversions. For ad text, a short brief is enough.

Some numbers are not available through the live connection, such as frequency, form opens and Insight Tag status. The skills ask you for a screenshot or an export of those.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
