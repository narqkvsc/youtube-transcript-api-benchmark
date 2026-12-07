# Best YouTube Transcript API: Which One Survives a Server, What 1,000 Transcripts Actually Cost, and How to Test Before You Pay (Full Plan Table)

Google's own YouTube Data API will not give you the captions of a video you don't own. `captions.download` requires OAuth permission to edit that video and costs 200 quota units per call, which caps you at roughly 50 caption files a day on the default 10,000-unit quota. The free Python library solves the price problem and fails the deployment problem: from AWS, Google Cloud, Azure, Vercel, Render or Railway it returns `RequestBlocked` or `IpBlocked`. That leaves hosted APIs, and the numbers that decide your bill are not the headline price per 1,000. They are what a failed lookup costs, whether your credits expire, and whether the vendor meters you per second.

Social Fetch is one of those hosted options. It charges 5 credits per YouTube transcript found, which works out to about $8.20 per 1,000 transcripts at its top credit rate, sells prepaid credits that never expire from $14 per 1,000, gives 100 free credits, and limits you by credit balance instead of requests per second. Here is the plan table, the arithmetic behind those numbers, and how it stacks up against the transcript-only vendors.

> **Quick pick:** if you need YouTube transcripts plus the channel lists, comments and search around them, the **$29/mo Starter plan** (18,000 credits, about 3,600 YouTube transcripts a month) covers a pipeline indexing a handful of channels. If you are backfilling once and then trickling, buy a prepaid pack instead, because those credits never reset. 👉 [Compare the Starter and pay-as-you-go options](https://socialfetch.dev/r/cash20)

## All Social Fetch plans

| Plan | Credits | Price | What changes | Sign up |
| --- | --- | --- | --- | --- |
| Free | 100 credits, one time | $0, no card | Same endpoints and JSON schema as paid plans; a Turnstile check at signup | [Create a free account](https://socialfetch.dev/r/cash20) |
| Pay-as-you-go pack | 1,000 to 230,000 credits | $14 to $379, one time | Credits never expire, no monthly reset, top pack rate near $1.65 per 1,000 credits | [Buy a credit pack](https://socialfetch.dev/r/cash20) |
| Starter | 18,000 credits/mo | $29/mo | 25 active monitors, top-ups at $1.61 per 1,000 credits | [Start on Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 credits/mo | $79/mo | 100 monitors, 5 team seats, top-ups at $1.58 per 1,000 | [Choose Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 credits/mo | $225/mo | 250 monitors, 25 seats, top-ups at $1.50 per 1,000 | [Choose Scale](https://socialfetch.dev/r/cash20) |
| Pro | 750,000 credits/mo | from $999/mo, by quote | Shared Slack channel, custom endpoints, invoicing, priority capacity | [Ask about Pro](https://socialfetch.dev/r/cash20) |

Divide any credit figure by 5 to get YouTube transcripts that already exist: Starter is about 3,600 a month, Growth 10,000, Scale 30,000. A failed YouTube lookup costs nothing, so that divisor holds even on a messy list of video IDs. Transcripts are also available for TikTok, Instagram, X, Facebook, LinkedIn, Reddit, Rumble and Dailymotion on the same key, and the response shape is the same across platforms, with the text under `data.transcript`.

## Why the official YouTube Data API can't fetch someone else's captions

The block is permission, not price. `captions.download` is documented as needing the authenticated user to have permission to edit the video, so it works on channels you own or manage and nowhere else. `captions.list` will happily tell you which caption tracks a public video has. It will not hand you the text.

The quota makes it worse even for your own channels. At 200 units per download against a default 10,000 units a day, you get about 50 caption files before the API stops answering, and a single bulk run over a 500-video channel needs ten days of quota. Anyone who has tried to index a competitor's channel with the official API has hit this wall in the first hour.

## The free Python library works until you deploy it

`youtube-transcript-api` is MIT licensed, needs no API key and no headless browser, and supports language priority lists and translation. On a laptop it is the fastest way to pull a few hundred transcripts. Its own README warns that YouTube blocks most cloud provider IP ranges and recommends paying for rotating residential proxies. The same applies to `yt-dlp`, which adds `HTTP Error 429: Too Many Requests` and "Sign in to confirm you're not a bot" on batch runs.

Do the arithmetic on the workaround. Residential proxy bandwidth plus the retries plus the engineering time to keep a rotating pool alive usually costs more than the hosted API you were avoiding, and it breaks again the next time YouTube changes something. Free is a real option for a notebook and a bad option for a serverless function or an agent sandbox.

## What 5,000 transcripts actually cost, and where the bill moves

The same 5,000 transcripts run from about $5 to about $50 a month depending on who sells them. Four variables explain the spread.

**Unit price at your volume, not at the entry tier.** Social Fetch's smallest pack is $14 for 1,000 credits, which is $70 per 1,000 YouTube transcripts. At the top pack rate near $1.65 per 1,000 credits it drops to about $8.20, and the vendor quotes credit rates down to $1.35, roughly $6.75 per 1,000 transcripts. Buying the entry pack to run production is the classic way to overpay by a factor of eight.

**Whether failures are billed.** Some vendors charge only for HTTP 200. Social Fetch charges 5 credits for a YouTube lookup that finds a transcript and nothing when it finds none, but a TikTok or Instagram lookup that completes with no transcript still costs the base 5 credits, because the lookup itself succeeded. On TikTok you can set `useAiFallback=true` to transcribe the audio for 10 more credits, charged only when the AI returns text. If your queue is full of videos that turn out to have no captions, this single rule can double or halve your bill compared with a vendor that bills only successes.

**Whether credits expire.** Supadata and TranscriptAPI reset monthly credits. YTAPI, ScrapeCreators and Social Fetch sell packs that never expire. Backfilling 40,000 videos and then adding 2,000 a month is a completely different purchase under those two models: a never-expiring pack is bought once, while a monthly plan charges you for the peak month forever.

**Backfill versus steady state.** Indexing 20 channels at 500 videos each is 10,000 transcripts, or 50,000 Social Fetch credits, so a one-time purchase in the low hundreds of dollars at top pack rates. Keeping it current at 100 new videos a week is 500 credits a week, which the $29 Starter plan absorbs without noticing.

One more lever that rarely appears in comparison tables: request rate. Social Fetch treats credits as the only quota, allows up to 200 concurrent requests per workspace, and asks you to retry with a `Retry-After` header past that without charging. TranscriptAPI's $5 plan allows 200 requests a minute, Bridgly's pay-as-you-go allows 2 a second, and YTAPI throttles an unbought key to 1 request a second and 100 a day. None of those caps will bother a nightly batch job. All of them will bother a user-facing feature.

## How the dedicated transcript APIs compare

Prices below are per 1,000 transcripts, taken from each vendor's own published pricing, and none of these vendors is linked here.

| Provider | Price per 1,000 transcripts | What you should know |
| --- | --- | --- |
| Supadata | $16.67 on the $5/300 plan down to $1.57 on the 30,000-credit plan | AI transcription for uncaptioned video at 2 credits per minute, so a 10-minute clip costs 20 credits. Credits do not roll over. 100 free credits monthly |
| TranscriptAPI | $5.00 for the first 1,000; top-ups $2.50, or $1.50 on annual billing | One credit per successful request, failures free. 200 requests a minute on the $5 plan. MCP server included |
| YTAPI | $4.50 on the 2,000 pack down to $1.58 on the 50,000 pack | One-time packs, credits never expire. Only HTTP 200 bills. No speech-to-text: an uncaptioned video returns 404 |
| GetYouTubeText | $1.00 on Starter, about $0.61 on the 80,000 plan | $5/mo for 5,000. Failures free. Outputs JSON, text, SRT, VTT, Markdown and CSV. MCP server included |
| Scrapingdog | about $1.00 | 5 credits per transcript against $40/mo for 200,000 credits |
| ScrapeCreators | about $1.88 | $47 for 25,000 credits, never expire, cached results free |
| Bridgly | $1.67 to $2.00 | Returns view count, channel and publish date in the same call, plus an `isAutoGenerated` flag. No speech-to-text, no SRT or VTT, no batch endpoint, 2 requests a second |
| Scavio | $5.00 on the Growth plan | Same key covers comments, Shorts, channel uploads and search |

Two things about that list are worth more than the prices.

Most "best YouTube transcript API" articles, including several that rank well, are written by the vendors themselves and put their own product first. That is not a reason to ignore them, since their competitor figures are usually read off real pricing pages, but it is a reason to check who wrote the page before you trust the ranking.

The only third-party benchmark I found tested 20 videos against 48 APIs between 8 November and 2 December 2026 and scored 46 of them, with 127 vendors in its price table. Its most useful finding is not who won: six of the scored APIs returned a response containing no transcript text at all. It also found that 42 of the APIs' terms place conditions on how you may use the data, and 39 allow indefinite retention. If transcripts feed a product rather than a personal notebook, read those terms before you pick on price.

## Test a vendor with your own new videos, not popular ones

Popular videos are cached somewhere at almost every vendor, so every vendor looks fast and reliable when you test with a TED talk. New and low-view uploads are where hosted APIs actually separate, because a cache miss forces a live fetch. Pull 20 of your own recent uploads or 20 obscure videos from the channels you care about, then measure first-request success rate rather than median latency.

Check three behaviours while you are there.

What does an empty result look like? Social Fetch returns HTTP 200 with a lookup status of `not_found` when a video has no transcript. Code that checks only the status code will happily write empty documents into your index and never raise an error.

What happens with language? Social Fetch takes two-letter ISO 639-1 codes such as `language=en` and prefers that track when it exists, but the creator may never have uploaded one, so you get whatever tracks are there. Scavio returns `content: null` plus an `available_languages` list in the same situation. SerpApi silently falls back to the first available language. Pick whichever behaviour your pipeline can handle.

What happens with junk input? A TikTok photo carousel returns `400 transcript_target_not_video` on Social Fetch, so filter non-video URLs before queueing jobs or you will spend time on retries.

## FAQ

**Is there a free YouTube transcript API?**
Social Fetch gives 100 credits once, no card, which is 20 YouTube transcripts. That is enough to check the response shape and the auth flow, not enough to benchmark. The free Python library is genuinely free and genuinely blocked on cloud hosts.

**Do failed requests cost money?**
It depends on the vendor, and the definitions differ. Social Fetch bills 5 credits only when a YouTube transcript is found, charges 5 credits for TikTok and Instagram lookups that complete without finding one, and does not charge for rate-limited retries. YTAPI, TranscriptAPI, GetYouTubeText and Bridgly all state that failures are free.

**Can I run it from a server or a serverless function?**
Yes. That is the reason to pay. Social Fetch has no per-second request quota, allows 200 concurrent requests per workspace, and answers with `Retry-After` under extreme load without charging for the retry.

**What about videos with no captions at all?**
Social Fetch reads caption tracks that already exist and does not transcribe YouTube audio, so an uncaptioned video comes back as `not_found`. TikTok is the exception, with `useAiFallback=true` at 10 extra credits when the AI returns text. If uncaptioned video is a large share of your corpus, Supadata generates transcripts at 2 credits per minute of audio.

**Can I get SRT or VTT files?**
Not from Social Fetch on YouTube. You get plain text plus segments with millisecond offsets, which is enough to build cues yourself, and TikTok returns WebVTT directly. YTAPI and GetYouTubeText output SRT and VTT if that format is the deliverable.

**Does it work with Claude, Cursor or ChatGPT?**
Social Fetch hosts an MCP server that you add with one command in Claude Code and sign in to with OAuth, with an `x-api-key` header as the fallback for clients that cannot complete the OAuth flow. TranscriptAPI, GetYouTubeText and Bridgly also ship MCP servers, so this is table stakes rather than a differentiator.

## Which one to buy, by situation

If you need nothing but YouTube transcript text as cheaply as possible, a transcript-only vendor wins on price and Social Fetch is the wrong purchase. At $0.61 to $1.58 per 1,000 against roughly $8.20, the gap is too wide to argue with.

If your pipeline also needs channel uploads, comments, search results, or the same transcript call for TikTok and Instagram, one key at 5 credits per found transcript removes a second vendor, a second SDK and a second billing relationship. That is what the extra cost buys.

If your volume arrives in bursts, buy prepaid credits. If it arrives every week, take Starter at $29 and top up at $1.61 per 1,000 credits when a backfill lands.

Two things to confirm before you pay. Divide the plan's credit count by 5 and check it against your real monthly transcript volume, because 18,000 credits sounds like a lot and reads as 3,600 transcripts. Then check the billing rule against your actual corpus: if most of your queue is TikTok and Instagram, empty lookups cost you 5 credits each, and a plan sized on YouTube math will run short. Refund terms are listed as 30 days and conditional, so read them before a large pack.

👉 [Start with the 100 free credits and price out your own volume](https://socialfetch.dev/r/cash20)
