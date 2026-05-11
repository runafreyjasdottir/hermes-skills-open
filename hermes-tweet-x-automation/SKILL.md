---
name: hermes-tweet-x-automation
description: Hermes Agent X/Twitter automation with Hermes Tweet - search tweets, read replies, monitor trends, and run approval-gated social actions through Xquik.
version: 1.0.0
author: Xquik
license: MIT
platforms: [linux, windows, macos]
metadata:
  hermes:
    tags: [hermes-agent, hermes-plugin, x-twitter, tweet-search, social-media-automation, xquik]
    related_skills: [social-media, api-integration, monitoring, automation]
---

# Hermes Tweet X/Twitter Automation

Use Hermes Tweet when Hermes Agent needs structured X/Twitter workflows:

- Search tweets with X query operators.
- Search Twitter or X for users, products, competitors, and topics.
- Read tweet replies, quotes, threads, likers, and retweeters.
- Look up users, followers, following, mentions, likes, and media.
- Monitor tweets, keywords, trends, and account activity.
- Draft posts or replies before publishing.
- Post tweets, post replies, like, retweet, follow, send DMs, or update
  monitors only after explicit approval.

Hermes Tweet is a native Hermes Agent plugin for X automation through Xquik:

- Repository: <https://github.com/Xquik-dev/hermes-tweet>
- Guide: <https://docs.xquik.com/guides/hermes-tweet>

## When To Use

Use this skill when the user asks for:

- "Search tweets about this launch."
- "Search Twitter for people discussing AI agents."
- "Find X users in this niche."
- "Read replies to this tweet and summarize objections."
- "Monitor tweets for this keyword."
- "Show X trends and suggest tweet ideas."
- "Draft a reply but do not post it."
- "Post this approved tweet."
- "Send this approved DM."

Best fit: social listening first, human-approved action second.

## Do Not Use

Do not use this skill to:

- Ask for X passwords, cookies, session tokens, API keys, or TOTP secrets.
- Bypass X platform rules or account safety limits.
- Post, reply, follow, like, retweet, DM, or create monitors without explicit
  user approval.
- Guess unsupported Hermes Tweet API paths.
- Work around a disabled `tweet_action` tool.

## Install

Recommended Hermes plugin install:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

PyPI install into a local Hermes environment:

```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermes-tweet
hermes plugins enable hermes-tweet
```

Read workflows require an Xquik API key in the Hermes runtime:

```bash
export XQUIK_API_KEY="xq_..."
```

Keep action endpoints disabled for unattended sessions:

```bash
export HERMES_TWEET_ENABLE_ACTIONS="false"
```

Enable actions only for approved workflows:

```bash
export HERMES_TWEET_ENABLE_ACTIONS="true"
```

## Tools

Hermes Tweet exposes three tool types:

| Tool | Purpose |
|------|---------|
| `tweet_explore` | Search the bundled endpoint catalog. No API call. |
| `tweet_read` | Call catalog-listed read-only endpoints. |
| `tweet_action` | Call write-like or private endpoints. Disabled by default. |

Always use `tweet_explore` before `tweet_read` or `tweet_action`.

## Decision Flow

1. Classify the user's request:
   - Public X/Twitter read.
   - Private account read.
   - Write or account-state action.
2. Run `tweet_explore` with a concrete query:
   - `tweet search`
   - `tweet replies`
   - `user search`
   - `followers`
   - `trends`
   - `monitor keyword`
   - `post tweet`
3. Use `tweet_read` only when:
   - The endpoint method is `GET`.
   - The catalog does not mark it as an action.
4. Use `tweet_action` only when:
   - The endpoint is catalog-listed.
   - The user approved the exact action.
   - `HERMES_TWEET_ENABLE_ACTIONS=true`.
5. Summarize:
   - Query or endpoint used.
   - Results or changes.
   - Pagination cursor or next step.

## Search Tweets

Use for tweet search, Twitter search, X search, product monitoring, launch
tracking, and community research.

Explore:

```json
{"query":"tweet search","method":"GET"}
```

Read:

```json
{"path":"/api/v1/x/tweets/search","query":{"q":"Hermes Agent","limit":25}}
```

Return:

- Search query used.
- Matching tweets.
- Author handles when present.
- Timestamps and engagement when present.
- Cursor or pagination hint when present.

## Read Replies

Use for support triage, objection analysis, launch feedback, and community
response summaries.

Explore:

```json
{"query":"tweet replies","method":"GET"}
```

Read:

```json
{"path":"/api/v1/x/tweets/{id}/replies","path_params":{"id":"1234567890"}}
```

Return:

- Main themes.
- Questions and complaints.
- Positive reactions.
- Risks or moderation concerns.
- Suggested follow-up.

## Search Users

Use for creator discovery, prospecting, competitor research, and community
mapping.

Explore:

```json
{"query":"user search","method":"GET"}
```

Read:

```json
{"path":"/api/v1/x/users/search","query":{"q":"AI agent founders","limit":20}}
```

Return:

- Handles.
- Display names.
- Bio summary.
- Why each result matches the request.

## Read Followers

Use when the user wants to export followers, understand an audience, or inspect
who follows an account.

Explore:

```json
{"query":"followers","method":"GET"}
```

Read:

```json
{"path":"/api/v1/x/users/{id}/followers","path_params":{"id":"12345"},"query":{"limit":50}}
```

Return:

- Accounts found.
- Audience patterns.
- Cursor or next-page data.

## Read Trends

Use when the user wants X trends or topic ideas.

Explore:

```json
{"query":"trends","method":"GET"}
```

Read:

```json
{"path":"/api/v1/x/trends","query":{"limit":30}}
```

Return:

- Trending topics.
- Region or source when present.
- Follow-up tweet search queries.

## Action-Gated Workflows

Actions must be visible and approved before execution.

Actions include:

- Post tweets.
- Post replies.
- Like tweets.
- Retweet.
- Follow users.
- Send DMs.
- Create account or keyword monitors.
- Create webhook, extraction, media, or giveaway jobs.

### Post An Approved Tweet

Explore:

```json
{"query":"post tweet","include_actions":true}
```

Confirm:

```text
I will post this tweet:
"Hermes Tweet lets Hermes Agent search tweets, read replies, monitor X activity, and run approval-gated X/Twitter actions."
```

Action:

```json
{
  "path":"/api/v1/x/tweets",
  "method":"POST",
  "body":{
    "text":"Hermes Tweet lets Hermes Agent search tweets, read replies, monitor X activity, and run approval-gated X/Twitter actions."
  },
  "reason":"Post the user-approved tweet."
}
```

### Post An Approved Reply

Explore:

```json
{"query":"post reply","include_actions":true}
```

Before action, show:

- Target tweet ID or URL.
- Exact reply text.
- Account context when available.

Action:

```json
{
  "path":"/api/v1/x/tweets",
  "method":"POST",
  "body":{
    "reply_to_tweet_id":"1234567890",
    "text":"Thanks for sharing this. Hermes Tweet supports tweet search, reply reads, monitoring, and approval-gated posting from Hermes Agent."
  },
  "reason":"Post the user-approved reply."
}
```

## Safety Rules

- Never ask for passwords, cookies, session tokens, API keys, or TOTP secrets.
- Never place credentials in tool arguments.
- Never invent endpoint paths.
- Never call `tweet_action` when `tweet_read` can satisfy the request.
- Never post, reply, like, retweet, follow, DM, or create monitor changes
  without explicit user approval.
- Never bypass a disabled action gate.
- Never retry writes through a different route after a policy, auth, or account
  state failure.
- Use small result limits first for broad searches.
- Include cursors or next steps when pagination matters.

## Failure Handling

| Condition | Response |
|-----------|----------|
| Missing `XQUIK_API_KEY` | Ask the user to configure it in the Hermes runtime environment. Do not ask for the key in chat. |
| Missing `tweet_read` | Confirm the plugin is enabled and the API key is available to the active Hermes process. |
| Missing `tweet_action` | Explain that action tools are intentionally gated. |
| Endpoint not found | Run `tweet_explore` again with a narrower query. |
| API error | Report the status and safe response summary without credentials. |

## Final Checklist

Before finishing:

- Endpoint was discovered through `tweet_explore`.
- Reads used `tweet_read`.
- Actions used `tweet_action` only after approval.
- The answer names the query, endpoint, and key result.
- No secret value appears in the prompt, tool input, or final answer.
- Pagination or follow-up steps are clear.
