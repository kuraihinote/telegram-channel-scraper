# Telegram Channel Scraper — Python & Node.js examples

Get posts from any public Telegram channel: text, date, views, reactions, photos, videos, links, hashtags and forwards, with no Telegram account, phone number or API key — as JSON, CSV or Excel — by calling the **[Telegram Channel Scraper](https://apify.com/viable_crewel/telegram-channel-scraper)** on Apify from your own code.

This repository contains ready-to-run **Python** and **Node.js** examples. The scraper itself runs in the Apify cloud: no browser, proxies or servers to manage on your side.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-blue)](https://apify.com/viable_crewel/telegram-channel-scraper)

## What you can do with it

- Export a channel's history to CSV or Excel
- Monitor news, crypto or brand channels for new posts
- OSINT and research datasets
- Feed posts into sentiment analysis or an LLM

## Quick start (no code)

1. Open the Actor: **https://apify.com/viable_crewel/telegram-channel-scraper**
2. Click **Try for free** — the input is prefilled, so one click on **Start** shows real results in seconds.
3. Export the results as CSV, Excel or JSON.

## Quick start (code)

Get your API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

**Python** ([examples/python/run_actor.py](examples/python/run_actor.py))

```bash
cd examples/python
pip install -r requirements.txt
export APIFY_TOKEN=your_token   # Windows PowerShell: $env:APIFY_TOKEN="your_token"
python run_actor.py
```

**Node.js** ([examples/node/run_actor.mjs](examples/node/run_actor.mjs))

```bash
cd examples/node
npm install
export APIFY_TOKEN=your_token
node run_actor.mjs
```

**cURL** — run and get the results as CSV in one request:

```bash
curl -X POST "https://api.apify.com/v2/acts/viable_crewel~telegram-channel-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{"channels": ["durov", "telegram"], "maxPostsPerChannel": 100}'
```

## Example input

```json
{
    "channels": [
        "durov",
        "telegram"
    ],
    "maxPostsPerChannel": 100
}
```

## Input reference

| Field | Type | Description |
|---|---|---|
| `channels` | array | Public Telegram channels: @username, username, or a link like https://t.me/durov or https://t.me/s/durov. Groups, private channels and invite links (t.me/+...) … |
| `searchText` | string | Optional. Keep only posts that match this text, using Telegram's own search in each channel, e.g. "bitcoin" or "#announcement". |
| `oldestPostDate` | string | Optional. Stop at posts older than this. A date like 2026-11-01, or a relative time like "7 days", "24 hours" or "2 weeks". |
| `maxPostsPerChannel` | integer | Stop after saving this many posts for each channel, newest first. 0 = no limit (the whole channel history). |
| `onlyNewPosts` | boolean | Remember which posts were delivered for each channel (in the named key-value store "telegram-channel-scraper-state" in your account) and output only newer posts… |

## Example output (one record)

```json
{
  "channel": "cointelegraph",
  "channelTitle": "Cointelegraph",
  "channelSubscribers": 327000,
  "channelUrl": "https://t.me/cointelegraph",
  "postId": 73810,
  "postUrl": "https://t.me/cointelegraph/73810",
  "date": "2026-12-08T09:46:27Z",
  "text": "JUST IN: The European Commission proposes a transaction ban on ...",
  "views": 4990,
  "reactionsTotal": 50,
  "paidReactions": null,
  "reactions": [
    {
      "emoji": "🔥",
      "customEmojiId": null,
      "count": 29
    }
  ],
  "mediaType": "album",
  "photos": [
    "https://cdn5.telesco.pe/file/..."
  ],
  "videos": [],
  "documents": [],
  "poll": null,
  "linkPreview": null,
  "links": [
    "https://cointelegraph.com/..."
  ],
  "mentions": [],
  "hashtags": [],
  "emails": [],
  "forwardedFrom": null,
  "forwardedFromUrl": null,
  "replyToPostId": null,
  "author": null,
  "isEdited": false,
  "scrapedAt": "2026-12-08T14:00:00Z"
}
```

## n8n workflow

Ready-to-import n8n workflow using the official Apify node (`@apify/n8n-nodes-apify`):

- [Telegram channel keyword alerts to Slack](workflows/n8n/telegram-keyword-alerts-to-slack.json)

In n8n: **Workflows > Import from file**, add your Apify API credential, then follow the sticky note. No keys are stored in the file.

## Make scenario

Make blueprint (Apify "Watch Actor Runs" > "Get Dataset Items" > Google Sheets "Add a Row"):

- [telegram-channel-scraper.blueprint.json](workflows/make/telegram-channel-scraper.blueprint.json)

In Make: create a scenario, then **... > Import Blueprint**, pick the file, connect your own Apify and Google accounts and choose the sheet. No keys are stored in the file.

## Pricing

Pay per result: **$1.00 per 1,000 posts**, plus a tiny start fee. No subscription; failed sources cost nothing. New Apify accounts get free monthly credit to try it.

## More

- Full documentation and live runs: **https://apify.com/viable_crewel/telegram-channel-scraper**
- Works with n8n, Make, Zapier, Google Sheets, webhooks and the Apify MCP server for AI agents.
- Issues with the scraper itself: open an issue on the [Actor page](https://apify.com/viable_crewel/telegram-channel-scraper/issues).

## License

The example code in this repository is MIT licensed.
