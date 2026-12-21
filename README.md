# Awesome LLM Web Crawling

A curated list of open source crawlers, content extractors, HTML-to-Markdown converters, browser tools and standards for turning web pages into clean text that language models can use.

When a language model or an AI agent needs information from the web, it cannot use a raw web page well: the useful text is buried among menus, adverts, scripts and styling, and many pages only fill in their content after JavaScript runs. Getting from a URL to something a model can read usually takes several steps: fetching or crawling the pages politely, rendering them in a browser if needed, pulling out the main content, converting it to Markdown or plain text, and sometimes asking a model to extract structured data. This list collects open projects for each of those steps, plus the search tools, datasets and standards (such as robots.txt and llms.txt) that go with them. It focuses on tools for feeding models, retrieval systems and agents; for general-purpose scraping see the [related lists](#related-lists).

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are related to the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Crawlers and crawling frameworks](#crawlers-and-crawling-frameworks)
- [LLM-based extraction](#llm-based-extraction)
- [HTML to Markdown and main-content extraction](#html-to-markdown-and-main-content-extraction)
- [Documents and PDFs](#documents-and-pdfs)
- [Browsers and browser automation](#browsers-and-browser-automation)
- [MCP servers for web access](#mcp-servers-for-web-access)
- [Web search](#web-search)
- [Web-scale data](#web-scale-data)
- [Standards and crawling etiquette](#standards-and-crawling-etiquette)
- [Related lists](#related-lists)

## Crawlers and crawling frameworks

- [CartIQ Crawler](https://github.com/cartiq-ai/cartiq-crawler) - Sitemap-driven e-commerce crawler that classifies pages and extracts product data with small local language models (maintained by the list authors' affiliates).
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Python crawler that renders pages in a browser and returns Markdown and structured data prepared for language models.
- [Crawlee](https://github.com/apify/crawlee) - Node.js library for building crawlers with plain HTTP or headless browsers, with queues, retries and proxy rotation.
- [Crawlee for Python](https://github.com/apify/crawlee-python) - Python version of Crawlee for HTTP and browser-based crawling.
- [Firecrawl](https://github.com/firecrawl/firecrawl) - Self-hostable API that crawls websites and returns LLM-ready Markdown or structured data (AGPL-3.0).
- [mdcrawl](https://github.com/Skelf-Research/mdcrawl) - Self-hosted service that converts web pages to Markdown, caches them and runs sitemap or link crawls, with optional LLM extraction (maintained by the list authors).
- [Scrapy](https://github.com/scrapy/scrapy) - Mature Python framework for writing crawlers and extracting data from websites.
- [Spider](https://github.com/spider-rs/spider) - Web crawler and scraper library written in Rust, with Markdown output.

## LLM-based extraction

- [LLM Scraper](https://github.com/mishushakov/llm-scraper) - TypeScript library that turns a web page into structured data defined by a schema, using a language model.
- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) - Python library that builds scraping pipelines from a natural-language prompt and a language model.
- [Stagehand](https://github.com/browserbase/stagehand) - SDK for extracting data from and acting on web pages with a mix of code and natural-language instructions.

## HTML to Markdown and main-content extraction

- [html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) - Go library and command-line tool that converts HTML, or whole websites, to Markdown.
- [html2text](https://github.com/Alir3z4/html2text) - Python script and library that converts HTML into Markdown-formatted text (GPL-3.0).
- [Jina Reader](https://github.com/jina-ai/reader) - Service that converts any URL into LLM-friendly text, available as source code and as a hosted prefix URL.
- [markdownify](https://github.com/matthewwithanm/python-markdownify) - Python library that converts HTML to Markdown with configurable handling of tags.
- [Readability](https://github.com/mozilla/readability) - Standalone version of the library behind Firefox Reader View, which extracts the main content of a page.
- [Trafilatura](https://github.com/adbar/trafilatura) - Python library and command-line tool for crawling and for extracting main text and metadata from web pages.
- [Turndown](https://github.com/mixmark-io/turndown) - JavaScript library that converts HTML to Markdown.

## Documents and PDFs

- [Docling](https://github.com/docling-project/docling) - Python toolkit that parses PDFs, Office files and HTML into structured documents and Markdown for generative AI.
- [MarkItDown](https://github.com/microsoft/markitdown) - Python tool from Microsoft that converts files and Office documents to Markdown.
- [MinerU](https://github.com/opendatalab/MinerU) - Tool that converts PDFs and Office documents into Markdown or JSON for language models (Apache-2.0 with additional terms).

## Browsers and browser automation

- [Browser Use](https://github.com/browser-use/browser-use) - Python library that lets AI agents control a web browser to read pages and complete tasks.
- [Lightpanda](https://github.com/lightpanda-io/browser) - Headless browser written from scratch for AI agents and automation (AGPL-3.0).
- [Playwright](https://github.com/microsoft/playwright) - Browser automation framework for Chromium, Firefox and WebKit, widely used to render JavaScript-heavy pages before extraction.

## MCP servers for web access

- [Fetch MCP](https://github.com/zcaceres/fetch-mcp) - MCP server that fetches URLs and returns them as HTML, JSON, plain text or Markdown.
- [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server) - MCP server that gives agents Firecrawl's search, scrape and crawl tools.
- [MCP reference fetch server](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) - Reference MCP server that fetches a web page and converts it to Markdown for a model.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - MCP server from Microsoft that lets agents drive a browser through Playwright using the page's accessibility tree.

## Web search

- [DDGS](https://github.com/deedy5/ddgs) - Python metasearch library that aggregates results from several web search services.
- [SearXNG](https://github.com/searxng/searxng) - Self-hostable metasearch engine with a JSON API, often used as the search backend for agents (AGPL-3.0).

## Web-scale data

- [cc-pyspark](https://github.com/commoncrawl/cc-pyspark) - Examples and tools for processing Common Crawl data with Python and Spark.
- [Common Crawl](https://commoncrawl.org/) - Free, open archive of web crawl data collected since 2008 and used to build many language model training sets.
- [DataTrove](https://github.com/huggingface/datatrove) - Hugging Face library for large-scale text extraction, filtering and deduplication of web data.

## Standards and crawling etiquette

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community list of AI crawler user agents, with ready-made robots.txt and server rules.
- [Google robots.txt parser](https://github.com/google/robotstxt) - Google's C++ library for parsing and matching robots.txt rules.
- [llms.txt](https://github.com/AnswerDotAI/llms-txt) - Proposal and tools for an /llms.txt file that gives language models a concise guide to a website.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) - IETF standard that defines robots.txt rules crawlers are expected to follow.

## Related lists

- [awesome-ai-web-scraping](https://github.com/h4ckf0r0day/awesome-ai-web-scraping) - AI-powered scraping tools, LLM-friendly crawlers and MCP servers.
- [awesome-crawler](https://github.com/BruceDone/awesome-crawler) - Web crawlers and spiders in many languages.
- [awesome-web-scraping](https://github.com/lorien/awesome-web-scraping) - Libraries, tools and APIs for web scraping and data processing.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf-Research, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first. Please list only tools meant for lawful, polite crawling; projects whose main purpose is evading bot protection are out of scope.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
