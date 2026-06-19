# Awesome AEO (Answer Engine Optimization) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, guides, and resources for Answer Engine Optimization (AEO) — optimizing websites to be cited by AI search engines like ChatGPT, Perplexity, Google AI Overview, Gemini, and Claude.

AEO is the practice of optimizing your website content to be cited and referenced by AI-powered search engines. Unlike traditional SEO which focuses on ranking in search results, AEO focuses on getting your brand mentioned in AI-generated answers.

## Contents

- [What is AEO?](#what-is-aeo)
- [Tools](#tools)
  - [All-in-One AEO Platforms](#all-in-one-aeo-platforms)
  - [Citation Tracking](#citation-tracking)
  - [Content Optimization](#content-optimization)
  - [Schema Markup](#schema-markup)
  - [Technical SEO](#technical-seo)
- [AI Search Engines](#ai-search-engines)
- [Guides & Articles](#guides--articles)
  - [Getting Started](#getting-started)
  - [Engine-Specific Optimization](#engine-specific-optimization)
  - [Technical Implementation](#technical-implementation)
- [Standards & Specifications](#standards--specifications)
- [Research & Data](#research--data)
- [Communities](#communities)
- [Contributing](#contributing)

## What is AEO?

Answer Engine Optimization (AEO) is the process of optimizing your website to be cited by AI-powered search engines. The major AI search engines each select sources differently:

| Engine | Source Selection | Key Factor |
|--------|-----------------|------------|
| ChatGPT | High-authority domains preferred | Domain authority |
| Perplexity | Broad citation, most inclusive | Content relevance + freshness |
| Gemini | Follows Google Search rankings | Google organic rank |
| Claude | Academic/technical content preferred | Structured data + metadata |
| Google AI Overview | Google rankings + extractable answers | Featured snippet optimization |

## Tools

### All-in-One AEO Platforms

- [Aiden](https://goaiden.ai) — AI-powered SEO & AEO manager with 11 autonomous agents. Tracks citations across 5+ AI engines, generates deployment-ready fixes including schema markup, optimized content, and technical improvements.
- [Profound](https://profound.com) — Enterprise AEO analytics platform with brand mention tracking across AI engines.
- [Otterly.ai](https://otterly.ai) — AI visibility monitoring and brand mention tracking.
- [Semrush AI Toolkit](https://semrush.com) — Integrated AEO features within the existing Semrush SEO platform.
- [SE Ranking AEO Tool](https://seranking.com/answer-engine-optimization-tool.html) — Answer engine optimization tool with visibility tracking.

### Citation Tracking

- [Peec AI](https://peec.ai) — Monitor how AI engines mention your brand.
- [Scrunch AI](https://scrunch.ai) — AI search visibility analytics.
- [Ahrefs Brand Radar](https://ahrefs.com) — Brand mention monitoring with AI search integration.
- [AIClicks](https://aiclicks.io) — AEO tracking and optimization platform.

### Content Optimization

- [Frase](https://frase.io) — AI-powered content briefs and optimization for search intent.
- [Clearscope](https://clearscope.io) — NLP-powered content optimization.
- [SurferSEO](https://surferseo.com) — On-page optimization with AI-driven recommendations.

### Schema Markup

- [Google Rich Results Test](https://search.google.com/test/rich-results) — Validate your schema markup.
- [NotFair](https://github.com/nowork-studio/NotFair) — Open-source Claude Code skills (~2.9k stars) that generate JSON-LD schema markup (FAQ, HowTo, Article, Product, LocalBusiness) and write E-E-A-T–optimized content to improve AI citation. Pulls live data via Google Search Console MCP and Google Analytics (GA4) MCP; also connects to Google Ads MCP and Meta Ads MCP for full-funnel context.
- [Schema Markup Generator](https://technicalseo.com/tools/schema-markup-generator/) — Free JSON-LD schema generator by TechnicalSEO.com.
- [Schema.org](https://schema.org) — The official structured data vocabulary.

### Technical SEO

- [Screaming Frog](https://www.screamingfrog.co.uk/seo-spider/) — Website crawler for technical SEO auditing.
- [Google Search Console](https://search.google.com/search-console) — Monitor your site's presence in Google search.
- [Bing Webmaster Tools](https://www.bing.com/webmasters) — Monitor your site in Bing (feeds ChatGPT's index).

## AI Search Engines

Understanding each AI search engine's crawler and access requirements:

| Engine | Bot Name | robots.txt Directive |
|--------|----------|---------------------|
| ChatGPT | GPTBot | `User-agent: GPTBot` |
| ChatGPT Search | ChatGPT-User | `User-agent: ChatGPT-User` |
| Perplexity | PerplexityBot | `User-agent: PerplexityBot` |
| Claude | ClaudeBot | `User-agent: ClaudeBot` |
| Gemini | Google-Extended | `User-agent: Google-Extended` |
| Google | Googlebot | `User-agent: Googlebot` |

**Important:** Make sure all AI bots are allowed in your robots.txt if you want to be cited by these engines.

## Guides & Articles

### Getting Started

- [What Is AEO? Complete Guide](https://goaiden.ai/blog/what-is-aeo) — Comprehensive introduction to Answer Engine Optimization.
- [AI Search Optimization: The Definitive Guide](https://goaiden.ai/blog/ai-search-optimization-guide) — Covers all 5 AI engines, schema markup, llms.txt, and measuring success.
- [AEO vs SEO: Complete Guide](https://goaiden.ai/blog/aeo-vs-seo-complete-guide) — Understanding the differences and overlaps.
- [AEO Checklist](https://goaiden.ai/blog/aeo-checklist) — Step-by-step checklist for AEO implementation.
- [How to Get Cited by AI](https://goaiden.ai/blog/how-to-get-cited-by-ai) — 10-step guide covering all 5 AI engines.

### Engine-Specific Optimization

- [ChatGPT SEO Guide](https://goaiden.ai/blog/chatgpt-seo-guide) — How to get your website recommended by ChatGPT.
- [Optimize for Perplexity AI](https://goaiden.ai/blog/optimize-for-perplexity-ai) — Getting cited by Perplexity's search engine.
- [Optimize for Gemini AI](https://goaiden.ai/blog/optimize-for-gemini-ai) — Google's multimodal AI search optimization.
- [Google AI Overview Optimization](https://goaiden.ai/blog/google-ai-overview-optimization) — Getting featured in Google's AI-generated answers.

### Technical Implementation

- [What Is llms.txt?](https://goaiden.ai/blog/what-is-llms-txt) — Guide to AI-readable site documentation standard.
- [Schema Markup for AI Search](https://goaiden.ai/blog/schema-markup-ai-search) — Which schemas matter for AI citation.
- [AI Search Ranking Factors](https://goaiden.ai/blog/ai-search-ranking-factors) — What determines AI citations.

## Standards & Specifications

- [llms.txt](https://llmstxt.org) — Proposed standard for helping AI engines understand your website. A plain text file at `/llms.txt` that lists your most important pages with descriptions.
- [robots.txt](https://www.robotstxt.org/) — Standard for controlling crawler access. Essential for allowing/blocking AI bots.
- [Schema.org](https://schema.org) — Structured data vocabulary used by search engines and AI engines.
- [Sitemaps Protocol](https://www.sitemaps.org/) — XML sitemap standard for helping crawlers discover your pages.

## Research & Data

- AI search now handles 30-40% of informational queries (2026 estimates)
- Perplexity cites 8-12 sources per response on average
- ChatGPT cites 3-5 sources per response, heavily weighted toward DA 70+ domains
- Sites with FAQPage schema are cited approximately 2x more often by AI engines
- Content published within the last 30 days gets preferential treatment from Perplexity

## Communities

- [r/SEO](https://reddit.com/r/SEO) — Reddit's SEO community, increasingly discussing AEO topics.
- [r/artificial](https://reddit.com/r/artificial) — Discussions about AI technology including AI search.
- [Search Engine Journal](https://www.searchenginejournal.com/) — Industry publication covering SEO and AEO trends.
- [Search Engine Land](https://searchengineland.com/) — News and analysis about search engine marketing.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

If you know of an AEO tool, guide, or resource that should be listed here, please open an issue or submit a PR.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under CC0 1.0 Universal.
