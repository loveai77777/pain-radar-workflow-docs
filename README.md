# pain-radar-workflow-docs
# Reddit Pain Radar (n8n) — API Access Request Documentation

## Purpose (Benefit to Redditors)
This project helps identify recurring pain points and unanswered questions across a small set of subreddits so that I can build better tools/resources and share helpful, original guides back to relevant communities (without reposting Reddit content).

## What the workflow does
- Runs on a schedule (self-hosted n8n).
- Reads public subreddit RSS feeds (low cost) to discover new posts.
- Scores posts using simple “pain signals” (keyword/phrase based).
- Only when a post is high-signal, fetches its public comment thread via the Reddit Data API (limited depth and limited posts per run).
- Produces a private digest for my own review (Telegram/Email).
- Stores only minimal metadata for internal analysis.

## What it does NOT do
- Does NOT post, comment, vote, or message users on Reddit.
- Does NOT republish Reddit content publicly.
- Does NOT bulk export or scrape large volumes.
- Does NOT sell Reddit data.
- Does NOT use Reddit content to train AI/LLM models.

## Data stored (minimal)
- post_id
- subreddit
- title
- permalink
- timestamp
- signal flags (booleans)
- optional: small excerpt for internal context (can be disabled)

## Rate limiting / expected usage
- Low volume: < 200 requests/day (can be reduced further).
- Burst-limited: max X requests/minute.
- Only fetch comments for a small subset of high-signal posts (e.g., <= 5–10 posts per run).

## Example subreddits (can change)
- r/smallbusiness
- r/marketing
- r/sales
- r/dentistry
- r/HVAC

## Compliance notes
- Clear User-Agent will be used.
- Respect all Reddit rate limits and policies.
- If needed, I can provide additional details privately (workflow screenshots with secrets redacted).
