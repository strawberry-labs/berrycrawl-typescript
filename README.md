# Berrycrawl TypeScript SDK

Official TypeScript SDK for the Berrycrawl API.

```bash
npm install berrycrawl
```

```ts
import { Berrycrawl } from "berrycrawl";

const berrycrawl = new Berrycrawl({ apiKey: process.env.BERRYCRAWL_API_KEY });
const page = await berrycrawl.scrape({ url: "https://example.com" });
```

Documentation: https://docs.berrycrawl.com
