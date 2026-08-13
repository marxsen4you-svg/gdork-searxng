# gdork-searxng

A CLI tool for Google-dork-style searches (`site:`, `filetype:`, `intitle:`, `inurl:`, etc.), backed by a self-hosted [SearXNG](https://docs.searxng.org/) instance instead of scraping `google.com` directly.

This is a fork of the original [`gdork`](https://www.npmjs.com/package/gdork) by Mark Wayne Menorca, which drove a headless Puppeteer/Chrome browser against Google's search results page. That approach gets blocked almost immediately by Google's bot detection (CAPTCHA / HTTP 429), so this fork replaces the scraping layer with a query against a local SearXNG metasearch instance, which aggregates results from multiple backend engines (DuckDuckGo, Wikipedia, Google CSE, etc.) and forwards search operators to them.

## Prerequisites

- Node.js >= 18
- Docker (for running SearXNG)

## Setup

1. **Start SearXNG:**

   ```sh
   docker compose up -d
   ```

2. **Enable the JSON API** (disabled by default). Append this to the generated `searxng/settings.yml`:

   ```yaml
   search:
     formats:
       - html
       - json
   ```

3. **Restart the container** to pick up the config change:

   ```sh
   docker compose restart
   ```

4. **Install gdork:**

   ```sh
   npm install
   npm link   # makes the `gdork` command available globally
   ```

## Usage

```sh
gdork -q "your search query"
gdork -q "filetype:pdf site:nasa.gov moon landing"
gdork -a   # show advanced dork operator help
```

By default, gdork talks to SearXNG at `http://127.0.0.1:8080`. Override with the `GDORK_SEARXNG_URL` environment variable if your instance runs elsewhere:

```sh
GDORK_SEARXNG_URL=http://searxng.example.com gdork -q "your query"
```

## Why not just use the Google Custom Search or Brave Search APIs?

Those are valid alternatives if you'd rather not self-host anything — see [SearXNG's engine list](https://docs.searxng.org/admin/engines/configured_engines.html) if you want to add either as a backend engine instead of (or alongside) the defaults.

## License

ISC — see [LICENSE](LICENSE). Original work by Mark Wayne Menorca; SearXNG backend integration added in this fork.
