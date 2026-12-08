# 📌 Pinned

Pinned is an API that returns pinned repositories for the requested username from GitHub. This is ideal for creating a "Pinned Repositories" section on your website.

```http
GET  https://pinned.berrysauce.dev/get/username
```

Replace `username` with your GitHub username. Pinned will return the JSON in the following format:

```json
[
    {
        "author": "berrysauce",
        "name": "ingredients",
        "description": "🥗 Determine the \"ingredients\" (or technologies) behind a website",
        "language": "Svelte",
        "languageColor": "#ff3e00",
        "stars": 163,
        "forks": 20
    },
    ...
]
```

You can add `?pretty` at the end of your request to get a formatted response.

If Pinned runs into an error, it will return a response with a response code other than `200` and the following format:

```json
{
    "detail": "Error parsing HTML"
}
```

> [!NOTE]  
> This API has a cache in place to protect the origin. With this said, it might take a moment for your pinned repositories to update.

## Fair Use Policy

Pinned is a free public API provided on a best-effort basis. To keep it fast and available for everyone, please adhere to the following rules:

- **No Cache-Busting:** Do not append random query parameters (e.g., `?t=...`) or send `Cache-Control: no-cache` headers to bypass the CDN cache. Responses are cached at the edge and update automatically.
- **Cache Locally:** Where possible, cache responses on your client or server instead of fetching on every single page load.
- **No Automated Scraping or Abuse:** This API is intended for personal websites, portfolios, and legitimate apps—not bulk scraping or high-frequency polling.
- **Rate Limiting:** Excessive traffic, cache-busting, or abusive patterns may be rate-limited or blocked without prior notice to protect service stability.

> [!WARNING]  
> Usernames, origins/websites, or IPs generating excessive traffic, cache-busting, or abusive request patterns will be rate-limited or permanently blocked without prior notice to protect service stability.

## Development

Clone the repository, `cd` into it and run the following commands to install dependencies and run the code:

```
npm install
npm run dev
```

Pinned is deployed on [Cloudflare Workers](https://workers.cloudflare.com/). To deploy Pinned, run the following command:

```
npm run deploy
```
