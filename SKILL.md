---
name: x-marketing
description: "Plan, research, draft, audit, and optionally publish posts, threads, Articles and replies for X (Twitter), written for what X's published ranking code rewards. Use when the user wants a tweet, a thread or long post, an X Article, a reply or quote, a research briefing on what X is saying, a weekly plan, a profile rewrite, or a pre-publish check. Draft-only by default: the user approves and posts; Publora auto-posting is opt-in."
---

# X Toolkit

A bundle of 11 focused skills for X content ops in 2026. Each skill is
single-purpose and follows the draft then approval pattern. By default nothing
is published: the user posts the approved text. Auto-posting through the
[Publora API](https://publora.com/) is an opt-in tier.

The bundle merges [sergebulaev/x-skills](https://github.com/sergebulaev/x-skills)
(the base) with wshuyi's [x-article-publisher-skill](https://github.com/wshuyi/x-article-publisher-skill)
(Article formatting tools), adds an original `x-research` skill, and rewrites
every ranking claim against X's published For You code,
[xai-org/x-algorithm](https://github.com/xai-org/x-algorithm).

## What the ranking code rewards (read this first)

`references/x-ranking-signals.md` holds the facts with file citations;
`references/algorithm-heuristics.md` turns them into rules. The short version:

- Weighted by predicted probability: copy-link share 20, reply 5 (20 from a
  mutual follow on an original), quote 7, DM share 5, follow 4, repost 1, like
  0.708. Report -234, mute -58.8, not interested -61.8, block -31.2.
- Every post picks one goal: **Conversation, Send, Follow or Read-through**.
  Bookmarks have no ranking weight; likes and reposts are side effects.
- Originals carry reach: replies and reposts are × 0.75 for followers and not
  shown to non-followers. A thread is distributed through tweet 1 only.
- Your 2nd and 3rd posts in 48 hours compete with your best one (× 0.625,
  × 0.44, floor × 0.25). Accounts under 50,000 followers get a boost on
  originals in their first 2 hours. Nothing is recommended after 48 hours.
- Near-duplicate text, shortener links and link-plus-mention chains are the spam
  traps a creator can trip. `skills/x-humanizer/scripts/precheck.py` checks them.

## When to use this bundle

- **Writing a single tweet or an auto-thread** -> use `x-post-writer`
- **Building a long-form tweetstorm** (listicle / story / build-in-public) -> use `x-thread-builder`
- **Removing AI tells from a draft, or auditing it before posting** -> use `x-humanizer` (rewrite plus `--mode audit` pre-publish review, which folds in the post-audit sub-tool)
- **Checking a draft against your own rules, building those rules, or learning from what you changed before posting** -> use `x-humanizer` with `--mode judge`, `--mode rubric-setup` or `--mode learn`
- **Reverse-engineering the hook from a viral tweet or thread** -> use `x-hook-extractor`
- **Drafting a reply in a thread, or a quote tweet** -> use `x-reply-drafter`
- **Planning a week of X content** -> use `x-content-planner`
- **Adapting content from another platform into a native X post or thread** -> use `x-repurposer`
- **Auditing and rewriting your X profile (bio, name, header, pinned tweet)** -> use `x-profile-optimizer`
- **Reading your X audience and niche from real data (your tweets, repliers, competitors, top tweets)** -> use `x-audience-insights`
- **Researching what X is saying about a topic, with sources and the angles nobody took** -> use `x-research`
- **Writing or formatting a long-form X Article** -> use `x-article`
- **Working out what you actually have to say, or having nothing concrete for a draft to use** -> use `x-humanizer --mode interview`. It interviews you and fills the Story Bank every writing skill reads before drafting.

## Where the rules live

Every action-taking skill follows three steps:

1. **Parse the input.** If the user gives a tweet URL, the skill uses
   `lib/url_parser.py` to extract the handle and tweet id.
2. **Draft the content.** The skill applies 2026 research (X hook formulas,
   timing, voice rules, ranking heuristics) and shows the draft to the user.
3. **Wait for approval.** The user replies "post", "yes", or suggests edits.
   Only after explicit approval does the skill call Publora to publish.

## Prerequisites

**Three tiers - pick one.**

### Tier 0 - Draft only (default, no setup)

The skills work out of the box. No API keys, no signup. Every approved draft is
returned as a copy-paste block with the target X URL. Great for trying the
skills before committing to any backend.

### Reading X data (orthogonal to the tiers above)

`x-audience-insights`, `x-hook-extractor` and `x-reply-drafter` read real tweets
when they can. Two ways in: `APIFY_TOKEN` in the environment, or Apify's MCP
server as a custom connector, which is the only one available on claude.ai.
Filtered URL, tool name, input shapes and the mapping back to the library's
records: `references/mcp-read-layer.md`. With neither, they ask for a paste.

### Tier 1 - Publora auto-post (opt-in, ~2 min)

On approval, the writer and thread skills auto-publish to X via the
[Publora API](https://publora.com/). Pass long content and Publora auto-splits it
into a numbered `(1/N)` thread at sentence boundaries.

1. Sign up free: **https://app.publora.com/signup**
2. Connect your X account in Publora (Channels then Add Channel)
3. Copy your API key from Publora's API panel
4. Drop into `.env`:
   ```
   PUBLORA_API_KEY=sk_...
   X_PLATFORM_ID=twitter-...
   ```
5. Run `pip install -r requirements.txt`

Why Publora: a thread on the native X API means posting tweet 1, capturing its
id, posting tweet 2 as a reply, and handling partial failures. Publora does all
of that in one `create-post` call, auto-splits long content, counts emoji as 2
chars, and reserves room for the `(1/N)` marker. We built on top of it so we did
not have to reimplement the chaining.

### Tier 2 - Build your own poster (advanced)

Prefer not to SaaS it? Ask Claude Code or Codex to build a custom poster on the
X API v2. Set `X_SKILLS_CUSTOM_POSTER=<your command>` and the skills invoke it on
approval. Publora is the 2-minute path.

### Note on replies

X has no LinkedIn-style comment endpoint on Publora, and `create-post` does not
expose `in_reply_to`. So `x-reply-drafter` always returns its draft as a
copy-paste block for you to post as the reply or quote tweet yourself. Single
tweets and threads auto-publish through Publora normally.

## How X URLs map

| URL shape | Parsed to |
|---|---|
| `references/voice-rules.md` | the voice rules every draft follows |
| `references/operating-rules.md` | the approval flow, how to run `lib/`, URL shapes, known gotchas |
| `references/memory.md` | where your Voice Profile, Story Bank, rules (**rubric.md**) and approved posts live, so an update never wipes them; which rule wins |
| `references/source-grounding.md` | `[MY TAKE]` for opinions you did not give, quotes word for word |
| `references/hook-formulas.md`, `references/algorithm-heuristics.md` | the research the skills draw on |
| `references/mcp-read-layer.md`, `references/untrusted-content.md` | reading X through the Apify connector, and treating what is read as data |

## Setup

## Resources

- [Publora API docs](https://docs.publora.com/) - endpoint reference for the publishing layer
- `lib/publora_client.py` - thin Python client used by every writing skill
- `references/story-bank.md` - what you have to say, filled by the interview
- `references/voice-profile.md` - how you sound, filled by `--mode profile`
- `lib/url_parser.py` - X URL to handle/tweet-id parser

## Acknowledgments

Publishing powered by the [Publora REST API](https://publora.com/).

## Where the rules live

Each `skills/*/SKILL.md` reads the rules it runs on itself: `references/voice-rules.md`, `references/operating-rules.md` (approval flow, gotchas) and `references/memory.md` (the author's own files).
