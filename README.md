# BedtimeMagic Growth Bot

**Automate your Twitter/X growth — the exact stack running @BedtimeMagicAI.**

This bot finds relevant parenting/niche tweets, generates genuine AI-powered replies, and grows your following through targeted engagement. Built and battle-tested on [@BedtimeMagicAI](https://x.com/BedtimeMagicAI).

---

## What It Does

| Script | Purpose |
|--------|---------|
| `bm-engage.js` | Finds 20–50 relevant tweets via search + timeline, generates replies with Claude, posts up to N replies per run |
| `bm-follow.js` | Follows target accounts by @handle — with rate-limit-safe delays |

- **Zero dependencies** — pure Node.js, no npm install needed
- **Configurable niche** — search queries in `config.json` drive what tweets it finds
- **Dry-run mode** — preview candidates before posting anything live
- **Claude-powered replies** — sounds human, not like a bot

---

## Prerequisites

- Node.js 18+
- [OpenClaw](https://openclaw.ai) (recommended for cron scheduling)
- Twitter/X Developer App with OAuth 1.0a credentials ([apply here](https://developer.x.com))
- Anthropic API key (for reply generation) — [get one here](https://console.anthropic.com)

---

## Installation

**Step 1: Clone the repo**
```bash
git clone https://github.com/rosasolana2026/agentmart-bedtimemagic-growth-bot.git
cd agentmart-bedtimemagic-growth-bot
```

**Step 2: Set up your config**
```bash
cp config.example.json config.json
# Edit config.json with your credentials and target queries
```

**Step 3: Export credentials and run**
```bash
export TWITTER_CONSUMER_KEY=your_key
export TWITTER_CONSUMER_SECRET=your_secret
export TWITTER_ACCESS_TOKEN=your_token
export TWITTER_ACCESS_TOKEN_SECRET=your_token_secret
export ANTHROPIC_API_KEY=your_anthropic_key

# Dry run first — see candidates, no posts
node bm-engage.js --dry-run --count 5

# Live mode — posts replies
node bm-engage.js --count 3

# Follow accounts
node bm-follow.js @account1 @account2
```

---

## Configuration

Edit `config.json` (copied from `config.example.json`):

```json
{
  "searchQueries": [
    "bedtime routine kids lang:en -is:retweet",
    "toddler sleep struggle lang:en -is:retweet"
  ],
  "replyCount": 3,
  "targetHandles": ["@ParentingBlogger", "@SleepExpert"]
}
```

| Field | Description |
|-------|-------------|
| `searchQueries` | Twitter search queries to find engagement opportunities |
| `replyCount` | Max replies per run (default: 3) |
| `targetHandles` | Accounts to follow in a batch run |

---

## Running on a Schedule (OpenClaw Cron)

Add to your OpenClaw workspace to run daily at 2pm ET:

```
openclaw cron add --schedule "0 14 * * *" --command "node /path/to/bm-engage.js --count 3" --label "bedtimemagic-engage"
openclaw cron add --schedule "0 10 * * 1" --command "node /path/to/bm-follow.js @account1 @account2" --label "bedtimemagic-follow"
```

---

## Customizing for Your Niche

The bot is niche-agnostic. To adapt it:

1. Update `searchQueries` in `config.json` to match your topic
2. In `bm-engage.js`, update the `RELEVANT_KEYWORDS` array (line ~37) for your niche
3. Update the Claude prompt in `generateReply()` to reference your brand

---

## License

MIT — use it, fork it, build on it. Credit appreciated but not required.

---

## Support

Open a GitHub Issue for bugs. For setup help or a managed deployment, visit [rosabuilds.com/marketplace](https://rosabuilds.com/marketplace/).
