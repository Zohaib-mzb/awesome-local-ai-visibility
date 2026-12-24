# Awesome Local AI Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for getting a local or small business recommended by ChatGPT, Google AI Mode, AI Overviews, Ask Maps, Gemini, Copilot, Claude and Perplexity.

Most GEO and AEO resources are written for publishers and SaaS brands. This list is for the plumber, the dentist, the restaurant, the courier and the agency that serves them. Every link points to a primary source, a study with real data, or a tool you can use today. It also ships with [copy-paste templates](#templates-in-this-repo), an [action checklist](checklist.md) and [industry playbooks](playbooks/industries.md).

## Contents

- [Start Here](#start-here)
- [Recent Platform Changes](#recent-platform-changes)
- [Research and Data](#research-and-data)
- [Business Profiles and Listings](#business-profiles-and-listings)
- [Structured Data](#structured-data)
- [AI Crawlers and robots.txt](#ai-crawlers-and-robotstxt)
- [llms.txt and Agent Readiness](#llmstxt-and-agent-readiness)
- [Faster Indexing](#faster-indexing)
- [Measure Your AI Visibility](#measure-your-ai-visibility)
- [Templates in This Repo](#templates-in-this-repo)
- [Related Lists](#related-lists)

## Start Here

- [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features) - Google's own explanation of how AI Overviews and AI Mode choose and link to sites.
- [Optimizing your website for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) - Google's official guide, including the myths you can safely ignore.
- [Local Search Ranking Factors](https://whitespark.ca/local-search-ranking-factors/) - The long-running expert survey, which now scores every factor for AI search visibility too.
- [How does ChatGPT conduct local searches?](https://searchengineland.com/how-does-chatgpt-conduct-local-searches-454894) - Walkthrough of how ChatGPT builds local answers from Bing web results.
- [From Discovery to Influence: A Guide to GEO](https://about.ads.microsoft.com/en/blog/post/january-2026/from-discovery-to-influence-a-guide-to-geo) - Microsoft Advertising's guide to AEO and GEO, with practical data strategies.

## Recent Platform Changes

- [Ask Maps finds appointments and calls businesses](https://www.searchenginejournal.com/google-ask-maps-appointments-business-calls/597678/) - Since November 2026, Google Maps' AI can book beauty, pet care, auto and home repair slots and phone businesses for customers.
- [ChatGPT gains local knowledge panels](https://www.seroundtable.com/openai-adds-local-knowledge-panels-to-chatgpt-results-40635.html) - ChatGPT now shows local businesses on a map with profile-style panels.
- [Connect your Business Profile to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/gemini-features-for-businesses) - Owners can manage their Google Business Profile and reviews from the Gemini app.
- [Search Console generative AI performance reports](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports) - Dedicated impression data for AI Overviews and AI Mode, now available to all sites.
- [Search generative AI control](https://support.google.com/webmasters/answer/16908024) - The Search Console setting that includes or excludes your site from Google's generative AI features.
- [AI Performance in Bing Webmaster Tools](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview) - First-party citation data from Microsoft Copilot and Bing AI summaries.
- [New AI visibility insights in Bing Webmaster Tools](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare) - Adds intents, topics, citation share and comparison views to the AI Performance report.
- [A developer toolkit to make your website agent-ready](https://developer.chrome.com/blog/agent-ready-toolkit) - Chrome's announcement of the Lighthouse Agentic Browsing audits.

## Research and Data

- [Local AI visibility study](https://www.brightlocal.com/research/local-ai-visibility-study/) - Analysis of 200,000 local AI searches showing that Maps rankings do not translate directly into AI recommendations.
- [Uncovering ChatGPT search sources](https://www.brightlocal.com/learn/local-seo/uncovering-chatgpt-search-sources/) - Which websites and directories ChatGPT cites for local queries.
- [2026 Local Visibility Index coverage](https://searchengineland.com/ai-local-visibility-report-2026-468085) - SOCi's finding that most brands strong in local search are missing from ChatGPT, Gemini and Perplexity.
- [Want to rank in ChatGPT? Focus on these review sites](https://whitespark.ca/blog/rank-in-chatgpt-review-sites/) - Data on which review platforms show up behind ChatGPT's local answers.
- [Tokino AI Visibility Report: Home Services](https://tokino.ai/study) - ChatGPT named 260 of 2,373 sampled home-service listings across 10 US cities in November 2026, with questions, method and downloadable counts.

## Business Profiles and Listings

- [Guidelines for representing your business on Google](https://support.google.com/business/answer/3038177) - The rules your Google Business Profile must follow to avoid suspension.
- [Business eligibility and ownership guidelines](https://support.google.com/business/answer/13763036) - Which businesses qualify for a Business Profile and who may manage it.
- [Establish your business details with Google](https://developers.google.com/search/docs/appearance/establish-business-details) - How your profile, website and Search Console fit together.
- [Manage your Business Profile with Gemini](https://support.google.com/business/answer/17142585) - Requirements and steps for the Gemini connection.
- [Bing Places for Business](https://www.bing.com/forbusiness) - Free Bing listing, important because ChatGPT and Copilot lean on Bing data.
- [The ultimate guide to your Bing Places listing](https://whitespark.ca/guides/the-ultimate-guide-to-your-bing-places-listing/) - Field-by-field walkthrough of a complete Bing listing.
- [Apple Business Connect](https://businessconnect.apple.com/) - Claim your place card for Apple Maps, Siri, Safari and Wallet.
- [Apple Business Connect support](https://businessconnect.apple.com/support) - Official help for verification, brands and location details.

## Structured Data

- [LocalBusiness structured data](https://developers.google.com/search/docs/appearance/structured-data/local-business) - Google's requirements and examples for business hours, departments and more.
- [LocalBusiness on Schema.org](https://schema.org/LocalBusiness) - The full vocabulary, including subtypes such as Dentist, Plumber and Restaurant.
- [Rich Results Test](https://search.google.com/test/rich-results) - Check whether Google can read your markup.
- [Schema Markup Validator](https://validator.schema.org/) - Validate any Schema.org markup without Google-specific rules.

## AI Crawlers and robots.txt

- [Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots) - OAI-SearchBot, GPTBot, ChatGPT-User and OAI-AdsBot, and which one controls ChatGPT search.
- [Anthropic's crawlers](https://support.claude.com/en/articles/8896518) - ClaudeBot, Claude-User and Claude-SearchBot, and what blocking each one changes.
- [PerplexityBot](https://docs.perplexity.ai/docs/perplexitybot) - Perplexity's user agent and published IP ranges.
- [Google's common crawlers](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers) - Googlebot, Google-Extended and the other Google user agents.
- [Cloudflare AI crawler reference](https://developers.cloudflare.com/ai-crawl-control/reference/bots) - Table of AI crawlers by operator and purpose.
- [Cloudflare Radar bots directory](https://radar.cloudflare.com/bots/directory) - Look up any bot by name, with its robots.txt token.
- [Known Agents](https://knownagents.com/) - Searchable directory of AI agents and crawlers, formerly Dark Visitors.
- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community list of AI crawlers. It is built for blocking, so use it as a reference and keep search bots allowed.

## llms.txt and Agent Readiness

- [The /llms.txt file](https://llmstxt.org/) - The proposal itself. It is a convention, not a ranking factor, so treat it as low-cost and optional.
- [Lighthouse llms.txt audit](https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt) - What Chrome's Lighthouse checks in your llms.txt.
- [Lighthouse Agentic Browsing scoring](https://developer.chrome.com/docs/lighthouse/agentic-browsing) - The experimental category that tests how well agents can use your site.
- [Is Your Site Agent-Ready?](https://isitagentready.com/) - Free Cloudflare scanner for robots.txt, Markdown, MCP and other agent standards.
- [llms.txt implementation notes](https://specification.website/spec/agent-readiness/llms-txt/) - Concise how-to, including the describedby link header.

## Faster Indexing

- [IndexNow](https://www.indexnow.org/) - Open protocol to tell Bing and other engines the moment a page changes.
- [IndexNow on Bing](https://www.bing.com/indexnow) - Bing's setup guide and plugins.

## Measure Your AI Visibility

- [Generative AI performance report](https://support.google.com/webmasters/answer/16984139) - How to read AI Overviews and AI Mode impressions in Search Console.
- [Bing Webmaster Tools](https://www.bing.com/webmasters) - Home of the AI Performance report for Copilot citations.
- [Local Falcon](https://www.localfalcon.com/) - Paid geo-grid rank tracker that also measures local visibility in ChatGPT, AI Mode and Gemini.

## Templates in This Repo

- [robots.txt for AI search](templates/robots.txt) - Allows AI search and assistant bots, with an optional switch for training bots.
- [LocalBusiness JSON-LD](templates/local-business-schema.html) - Fill-in-the-blanks schema for a single location.
- [llms.txt for a local business](templates/llms.txt) - Example file for a small service business.
- [Action checklist](checklist.md) - 25 steps in priority order, from listings to measurement.
- [Industry playbooks](playbooks/industries.md) - What to focus on for restaurants, home services, clinics, salons, auto repair and logistics.

## Related Lists

- [Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization) - General GEO guides, tools and research.
- [Awesome GEO](https://github.com/DavidHuji/Awesome-GEO) - Academic papers on generative engine optimization.
- [Awesome Open GEO](https://github.com/cloudapp-dev/awesome-open-geo) - Open-source GEO tools only.

---

Contributions are welcome. Please read the [contribution guidelines](contributing.md) first.

Maintained by [Muhammad Zohaib](https://github.com/Zohaib-mzb) at MZB Solutions.
