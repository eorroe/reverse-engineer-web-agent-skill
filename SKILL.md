---
name: reverse-engineer-website
description: "Reverse engineer any website URL by analyzing HTML/CSS, JavaScript, APIs, and DOM structure using curated open-source tools and workflows"
category: reverse-engineering
risk: safe
source: community
source_repo: community-aggregated
source_type: community
date_added: "2026-08-16"
author: Kilo
tags: [reverse-engineering, web-scraping, deobfuscation, browser-automation, api-discovery]
tools: []
---

# Reverse Engineer Any Website

## Overview

This skill provides a comprehensive, tool-agnostic workflow for reverse engineering any website URL. It synthesizes 80+ open-source repositories covering HTML/CSS extraction, JavaScript deobfuscation, browser automation, API traffic interception, web scraping, and archive handling. The skill guides intermediate developers through systematic website analysis—from static site cloning to dynamic SPA reverse engineering and API discovery—using the most effective tools and techniques from the current ecosystem.

## Prerequisites

Before using this skill, ensure the following runtimes are installed:

| Runtime | Version | Purpose |
|---------|---------|---------|
| Node.js | 22.x or 24.x | Most JS/TS tools (webcrack, playwright, puppeteer, browser-mcp, etc.) |
| Python | 3.10+ | Python tools (Scrapling, mitmproxy2swagger, de4js site, etc.) |
| Go | 1.22+ | Go crawlers (colly, katana) |
| Rust | 1.75+ | Obscura headless browser, wakaru |
| Java | 17+ | webmagic framework |
| Git | Latest | Cloning repositories |
| Chrome/Chromium | Latest | Browser automation, scraping |

Optional:
- Docker & Docker Compose (for WebArchiver, DarkRide, maxun)
- mitmproxy (for traffic interception)
- pnpm (for monorepo tools like webcrack, js-deobfuscator)

## When to Use This Skill

- Use when you need to extract the complete HTML/CSS structure of a website
- Use when analyzing or deobfuscating JavaScript code from a live site
- Use when reverse engineering undocumented APIs from network traffic
- Use when automating browser interactions to explore dynamic sites
- Use when archiving websites for offline analysis or preservation
- Use when scraping data from anti-bot protected sites
- Use when converting a live website into a local codebase or design reference
- Use when the user asks to "clone", "scrape", "reverse engineer", or "analyze" a website

## How It Works

### Step 1: Classify the Target Website

Before choosing tools, classify the target:

1. **Static Site**: Server-rendered HTML, minimal JavaScript
2. **Dynamic/SPA**: Heavy JavaScript, client-side rendering (React, Vue, Angular)
3. **Obfuscated JS**: Minified, packed, or obfuscated JavaScript
4. **Authenticated Site**: Requires login, sessions, or tokens
5. **Anti-Bot Protected**: Cloudflare, CAPTCHA, fingerprinting
6. **Archive Needed**: Full site preservation with WARC output

### Step 2: Select the Toolchain

Choose tools based on classification. For each tool below, see the explicit setup commands in the **Tool Setup Reference** section.

#### For Static Sites (HTML/CSS Extraction)

**Primary Tools:**
- **browser-mcp**: MCP server for pixel-perfect HTML/CSS extraction with computed styles
- **node-website-scraper**: Node.js library for recursive website mirroring
- **Website-HTML-Extractor**: Browser-based tool for clean HTML extraction

**Explicit Workflow:**
1. Clone and set up `browser-mcp` (see Tool Setup Reference)
2. Start the MCP server: `cd browser-mcp && npm install && npm run build && npm start`
3. Connect Claude Desktop or compatible MCP client to `browser-mcp`
4. Use MCP tools to extract full HTML source and computed CSS from target URL
5. For recursive asset mirroring, clone and use `node-website-scraper`:
   ```bash
   git clone https://github.com/website-scraper/node-website-scraper.git
   cd node-website-scraper
   npm install
   node -e "const scrape = require('./lib/scraper'); scrape('https://TARGET_URL', { directory: './output', maxDepth: 1 }).then(() => console.log('Done'));"
   ```
6. For clean HTML analysis, open `Website-HTML-Extractor/index.html` in a browser, paste the target URL, and export the cleaned HTML.

#### For Dynamic/SPA Sites (Browser Automation)

**Primary Tools:**
- **selenium**: Multi-language browser automation (Java, Python, JS, C#)
- **obscura-headless-browser**: Lightweight Rust-based headless browser with stealth mode
- **iframer-toolkit**: AI-agent browser with session persistence and CAPTCHA solving
- **puppeteer**: Chrome automation via DevTools Protocol
- **playwright**: Cross-browser automation (Chromium, Firefox, WebKit)

**Explicit Workflow:**
1. Install Playwright:
   ```bash
   npm install -g playwright
   playwright install chromium
   ```
2. Create `re.js`:
   ```javascript
   import { chromium } from 'playwright';
   const browser = await chromium.launch({ headless: true });
   const page = await browser.newPage();
   await page.goto('https://TARGET_URL', { waitUntil: 'networkidle', timeout: 60000 });
   const html = await page.content();
   const screenshot = await page.screenshot({ path: 'page.png' });
   await browser.close();
   console.log('HTML length:', html.length);
   ```
3. Run: `node re.js`

**Anti-Bot Considerations:**
- Use `webcloner-js` for Cloudflare bypass and proxy support
- Use `obscura-headless-browser` for built-in stealth mode
- Use `iframer-toolkit` for CAPTCHA solving via Anthropic vision

#### For JavaScript Analysis (Deobfuscation)

**Primary Tools:**
- **webcrack**: Deobfuscate obfuscator.io, unminify, unpack webpack/browserify bundles
- **de4js**: Browser-based deobfuscator supporting 10+ obfuscation formats
- **js-deobfuscator**: Automated Babel AST-based deobfuscation pipeline
- **deobfuscate-js**: 15 AST passes, benchmark-leading deobfuscation
- **synchrony**: Zero-config cleaner for javascript-obfuscator output
- **restringer**: Modular 40+ pass deobfuscation framework
- **wakaru**: Rust-based decompiler for minified/transpiled bundles

**Explicit Workflow:**
1. Extract JavaScript from the target site using browser DevTools or Playwright:
   ```javascript
   const scripts = await page.evaluate(() => Array.from(document.querySelectorAll('script')).map(s => s.src || s.textContent));
   ```
2. Detect obfuscation type by inspecting the script manually or with `javascript-obfuscator` detection
3. Run `webcrack` first for bundle unpacking and general deobfuscation:
   ```bash
   git clone https://github.com/j4k0xb/webcrack.git
   cd webcrack
   pnpm install
   pnpm build
   npx webcrack input.js -o output/
   ```
4. Use `js-deobfuscator` for automated pipeline:
   ```bash
   git clone https://github.com/kuizuo/js-deobfuscator.git
   cd js-deobfuscator
   pnpm install
   pnpm build
   npx js-deobfuscator input.js -o output.js
   ```
5. Use `restringer` for custom modular deobfuscation:
   ```bash
   git clone https://github.com/HumanSecurity/restringer.git
   cd restringer
   npm install
   npx restringer deobfuscate input.js -o output.js
   ```
6. Use `wakaru` as final step to recover readable code from minified output:
   ```bash
   git clone https://github.com/pionxzh/wakaru.git
   cd wakaru
   cargo build --release
   ./target/release/wakaru input.js -o output.js
   ```

#### For API Discovery (Traffic Interception)

**Primary Tools:**
- **mitmproxy2swagger**: Convert mitmproxy captures to OpenAPI specs
- **reverse-api-engineer**: AI-driven browser exploration → typed API clients
- **api-reverse-engineer**: Chrome extension for fetch/XHR capture
- **reversee**: Electron reverse proxy with request editing
- **xepor**: Flask-like routing for mitmproxy addons
- **websiteinterceptor**: Playwright + Claude for autonomous API discovery

**Explicit Workflow:**
1. Install mitmproxy:
   ```bash
   pip install mitmproxy
   ```
2. Start mitmproxy with certificate setup:
   ```bash
   mitmproxy --set console_eventlog_verbosity=error
   ```
3. Configure system/browser proxy to `localhost:8080`
4. Browse the target site; mitmproxy will capture all traffic
5. Save capture: press `w` then `a` in mitmproxy to write to `capture.flow`
6. Convert to OpenAPI spec:
   ```bash
   git clone https://github.com/alufers/mitmproxy2swagger.git
   cd mitmproxy2swagger
   pip install -r requirements.txt
   mitmproxy2swagger capture.flow -o openapi.yaml
   ```
7. Edit `openapi.yaml` to refine schemas, then generate client with `openapi-generator`

**Alternative (Chrome extension):**
1. Install `api-reverse-engineer` Chrome extension from Chrome Web Store or load unpacked from cloned repo
2. Click extension icon to start recording
3. Browse target site
4. Stop recording and download JSONL capture file

**Alternative (AI-driven):**
```bash
git clone https://github.com/nottelabs/reverse-api-engineer.git
cd reverse-api-engineer
pip install -r requirements.txt
reverse-api-engineer --url https://TARGET_URL --output client.py
```

#### For Web Scraping & Crawling

**Primary Tools:**
- **Scrapling**: Python framework with anti-bot bypass and adaptive parsing
- **webmagic**: Java modular crawler framework
- **node-crawler**: Node.js queue-based crawler
- **maxun**: No-code platform for turning sites into APIs
- **colly**: Go high-performance crawler
- **katana**: Go CLI crawler with headless mode

**Explicit Workflow (Scrapling):**
```bash
git clone https://github.com/D4Vinci/Scrapling.git
cd Scrapling
pip install -e .
# Basic usage
python -c "from scrapling import Fetcher; f = Fetcher(); r = f.get('https://TARGET_URL'); print(r.find_all('h2'))"
```

**Explicit Workflow (Katana):**
```bash
git clone https://github.com/projectdiscovery/katana.git
cd katana
go build -o katana ./cmd/katana
./katana -u https://TARGET_URL -headless -depth 2 -output results.txt
```

#### For Archive Handling

**Primary Tools:**
- **grab-site**: WARC-based web crawler with dashboard
- **WebArchiver**: Modern Node.js archiving with Playwright
- **pywebarchive**: Convert Safari `.webarchive` files
- **InternetArchiveExtractor**: Bulk Wayback Machine extraction
- **Browser.Reverse.Engineering.Toolkit**: Capture → Crawl → Reconstruct pipeline

**Explicit Workflow (WebArchiver):**
```bash
git clone https://github.com/muldercw/WebArchiver.git
cd WebArchiver
docker compose up -d
# Access UI at http://localhost:3000
# Or use CLI:
npm install
npm run build
node dist/cli.js crawl https://TARGET_URL
```

**Explicit Workflow (grab-site):**
```bash
git clone https://github.com/ArchiveTeam/grab-site.git
cd grab-site
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
grab-site --depth 2 --concurrency 2 https://TARGET_URL
```

### Step 3: Execute the Workflow

**Complete Example: Reverse Engineering a SPA**

Create `re-spa.js`:
```javascript
import { chromium } from 'playwright';
import fs from 'fs';

const TARGET_URL = process.argv[2] || 'https://example.com';
const OUTPUT_DIR = process.argv[3] || './output';

fs.mkdirSync(OUTPUT_DIR, { recursive: true });

const browser = await chromium.launch({ headless: true });
const page = await browser.newPage();

const apiCalls = [];
page.on('request', request => {
  if (request.url().includes('/api/')) {
    apiCalls.push({
      url: request.url(),
      method: request.method(),
      headers: request.headers()
    });
  }
});

await page.goto(TARGET_URL, { waitUntil: 'networkidle', timeout: 60000 });

const html = await page.content();
const scripts = await page.evaluate(() => {
  return Array.from(document.querySelectorAll('script'))
    .map(s => s.src || s.textContent);
});

fs.writeFileSync(`${OUTPUT_DIR}/page.html`, html);
fs.writeFileSync(`${OUTPUT_DIR}/scripts.json`, JSON.stringify(scripts, null, 2));
fs.writeFileSync(`${OUTPUT_DIR}/api-calls.json`, JSON.stringify(apiCalls, null, 2));

await browser.close();
console.log(`Extracted ${html.length} bytes of HTML`);
console.log(`Found ${scripts.length} script tags`);
console.log(`Captured ${apiCalls.length} API calls`);
console.log(`Output saved to ${OUTPUT_DIR}/`);
```

Run:
```bash
npm install -g playwright
playwright install chromium
node re-spa.js https://spa-example.com ./output
```

### Step 4: Analyze and Document

After extraction:
1. Review HTML structure for UI components
2. Analyze deobfuscated JS for business logic
3. Map API endpoints and request/response schemas
4. Document authentication flows
5. Identify data models and storage patterns

## Step 5: Write the Layman's Explanation Document

After extraction and analysis (Steps 1–4), produce the deliverable: **ONE markdown
file** named `[site-name]-breakdown.md` (e.g. `acme-store-breakdown.md`), saved in
the output directory from Step 3. This file IS the "structured report" — not a
chat summary, not a bullet list in a message. A reverse-engineering job is not
done until this file exists.

**Who it's for:** anyone — assume the reader has never built a website. Not
"intermediate developers." If a developer reads it, the plain version still
serves them; the reverse is not true.

### 5.1. Detect the tech stack (do this before writing)

Work through this checklist and record each finding with one sentence of evidence:

1. **Frontend framework** — search the HTML/JS for fingerprints: `__NEXT_DATA__`
   or `/_next/` (Next.js), `__NUXT__` or `/_nuxt/` (Nuxt/Vue), `data-reactroot`
   (React), `ng-version` (Angular), `data-v-` attributes (Vue), `astro-` /
   `data-astro` (Astro), Svelte class hashes (Svelte). If none match, say so —
   it's likely hand-written or older-style code.
2. **Rendering model** — server-rendered (full HTML in the response) vs
   client-rendered/SPA (near-empty HTML shell + a JS bundle that fetches data).
   State which, in one sentence.
3. **CSS approach** — Tailwind utility classes (`flex`, `px-4`), Bootstrap
   classes (`container`, `row`, `col-md-`), CSS-in-JS (`styled-components`,
   emotion), or plain `.css` files. Name it.
4. **Backend / API style** — from the captured traffic: REST
   (`/api/users/123` returning JSON), GraphQL (one `/graphql` endpoint with
   query bodies), tRPC, WebSockets (`ws://`), or plain server-rendered forms.
   Name it and give one example endpoint.
5. **Auth pattern** — cookies vs tokens (`Bearer` in the Authorization header)
   vs OAuth (redirects to google/github) vs none. One sentence.
6. **Hosting / infrastructure** — from response headers and DNS: `server:`,
   `x-powered-by`, Vercel/Netlify/Cloudflare/AWS fingerprints, CDN hints. Say
   what you found and what you couldn't tell.
7. **Data model clues** — LocalStorage/IndexedDB keys in the browser, API
   shapes that reveal the main "things" the site stores (users, posts, orders...).
   Describe concepts, not table names.

### 5.2. Document template (use these exact headings)

# How [Site Name] Works — Plain-Language Breakdown

1. **What this site is, in one paragraph** — who it's for, what they do there.
   No jargon.
2. **How it works for the visitor** — walk through the 3–5 main things a user
   does, step by step, in everyday words.
3. **How it's built (the tech stack)** — short bullets naming each layer from
   5.1 (frontend framework, rendering, styling, API style, auth, hosting),
   each with its evidence. Every technical term gets a one-line plain
   definition on first use.
4. **How the pieces talk to each other** — numbered steps showing what happens
   when a user does the most important action (click, search, login):
   browser → ? → ? → response. Numbered steps or a tiny diagram, not prose.
5. **How you could build this yourself** — this is what turns the teardown into
   something actionable. For each major part of the site: the stack you'd use
   (name the actual framework/library, not "a frontend framework"), the
   approach in 3–5 plain steps, and which patterns from this site to copy —
   each pattern with what it is in plain words, why it's good, and the
   concrete file or endpoint where you found it. Write it so the reader could
   hand this section to a developer (or an AI) and get a working clone started.
6. **What to watch out for** — anything unusual, risky, or hard to copy (heavy
   obfuscation, bot protection, private undocumented APIs). Plain words.

**Example of the finished tone** (from a fictional shoe store's breakdown.md):

> ### How the pieces talk to each other
>
> When you click "Add to cart":
>
> 1. The button in your browser sends a short message ("add shoe #42, size 10")
>    to the store's computer — this message system is called an API.
> 2. The store's computer checks that shoe #42 in size 10 is still in stock.
> 3. It saves the shoe to your cart (a list it keeps for you) and sends back
>    "done, cart now has 3 items."
> 4. Your browser updates the little cart number at the top — without reloading
>    the page. That no-reload update is the site's best trick, and it's worth
>    copying (see "How you could build this yourself").
>
> ### How you could build this yourself
>
> **The cart (no page reload).** Use React for the page and a simple REST API
> (`POST /api/cart` to add items, `GET /api/cart` to read the cart). Steps:
> (1) button click sends the shoe ID and size to `/api/cart`; (2) server checks
> stock and saves to the cart; (3) server replies with the new cart count;
> (4) React updates the number on screen. Copy the pattern from
> `app.js` (the `updateCartBadge()` function) — it updates only the badge
> instead of re-rendering the whole page, which keeps the site feeling fast.

### 5.3. Writing rules (mandatory)

- **Plain language first, technical detail second.** Every section starts in
  everyday words with a concrete example ("for example, when you click
  'Buy'..."). Technical depth goes in a clearly labeled "Technical detail"
  block AFTER the plain version — a block the reader can skip without losing
  the thread.
- **Who it's for is the test:** if someone who has never built a website can't
  follow section 1–4, rewrite them. The technical blocks exist for the curious;
  the plain version must stand alone.
- Every technical term gets a one-sentence plain definition on first use
  (e.g. "an API — the part of the site that hands data to the page").
- No unexplained acronyms (SPA, SSR, CDN, JWT — define or don't use).
- One concrete example per concept, always.
- Short paragraphs, headings, numbered steps — never walls of prose.
- If a finding is uncertain, write "I couldn't confirm X" rather than guessing.

## Tool Selection Criteria

| Criterion | Recommended Tools |
|-----------|------------------|
| **Static site cloning** | browser-mcp, node-website-scraper |
| **Dynamic/SPA scraping** | playwright, selenium, obscura-headless-browser |
| **Anti-bot bypass** | webcloner-js, Scrapling, obscura-headless-browser |
| **JS deobfuscation** | webcrack, deobfuscate-js, js-deobfuscator |
| **Bundle unpacking** | webcrack, wakaru |
| **API discovery** | mitmproxy2swagger, reverse-api-engineer, websiteinterceptor |
| **Archive/WARC** | WebArchiver, grab-site, InternetArchiveExtractor |
| **No-code/agent** | maxun, iframer-toolkit, agent-skill-wannengcopy |
| **DOM/LLM tooling** | dom-distill, domdig |

## Best Practices

- ✅ Always respect `robots.txt` and site terms of service
- ✅ Use proxy rotation for large-scale scraping
- ✅ Implement rate limiting to avoid overwhelming servers
- ✅ Cache responses to avoid redundant requests
- ✅ Use headless browsers for JS-heavy sites
- ✅ Run deobfuscation in isolated VMs (isolated-vm, sandboxes)
- ✅ Document findings in structured reports
- ❌ Don't scrape sites without permission
- ❌ Don't execute untrusted obfuscated code without sandboxing
- ❌ Don't bypass authentication for unauthorized access
- ❌ Don't ignore rate limits or DDoS protection mechanisms

## Limitations

- This skill does not guarantee success against all anti-bot systems
- Obfuscation techniques evolve; tools may need updates
- Legal restrictions vary by jurisdiction and site terms
- Dynamic sites with heavy obfuscation may require manual analysis
- This skill does not replace security audits or penetration testing frameworks
- Stop and ask for clarification if the target site requires authentication you don't have

## Security & Safety Notes

- Always run JavaScript deobfuscation tools in isolated environments (VMs, containers, `isolated-vm`)
- Never execute untrusted obfuscated code directly in your main environment
- Be aware of licensing restrictions (some tools use GPL-3.0, others MIT/Apache-2.0)
- API reverse engineering should only be performed on sites you own or have explicit permission to test
- Proxy and traffic interception tools may capture sensitive data—handle with care
- Some anti-bot bypass techniques may violate site terms of service

## Common Pitfalls

- **Problem:** Trying to scrape a SPA with simple HTTP requests
  **Solution:** Use Playwright/Selenium to execute JavaScript first
- **Problem:** Deobfuscation fails on heavily obfuscated code
  **Solution:** Combine tools: webcrack (unpack) → js-deobfuscator (AST passes) → wakaru (recover)
- **Problem:** Getting blocked by anti-bot systems
  **Solution:** Use webcloner-js or Scrapling with proxy rotation and stealth mode
- **Problem:** Missing API endpoints hidden behind authentication
  **Solution:** Use browser automation to log in first, then capture traffic
- **Problem:** Large sites running out of memory
  **Solution:** Use disk-based queue tools like grab-site or katana with pagination
- **Problem:** License conflicts in derivative works
  **Solution:** Check tool licenses (GPL tools require GPL derivatives; MIT/Apache are permissive)

## Tool Setup Reference

This section provides explicit clone, setup, and basic run commands for every tool referenced in this skill.

### HTML/CSS Extraction & Website Cloning

#### browser-mcp
```bash
git clone https://github.com/hupeng9995/browser-mcp.git
cd browser-mcp
npm install
npm run build
npm start
# MCP server runs on stdio; connect via MCP client configuration
```

#### node-website-scraper
```bash
git clone https://github.com/website-scraper/node-website-scraper.git
cd node-website-scraper
npm install
node -e "const scrape = require('./lib/scraper'); scrape('https://TARGET_URL', { directory: './output', maxDepth: 1, urls: ['**/*.css', '**/*.js', '**/*.png', '**/*.jpg'] }).then(() => console.log('Done'));"
```

#### Website-HTML-Extractor
```bash
git clone https://github.com/aamirmursleen/Website-HTML-Extractor.git
cd Website-HTML-Extractor
# Open index.html in a browser:
# - Paste target URL
# - Click "Extract"
# - Download cleaned HTML
```

#### webcloner-js
```bash
git clone https://github.com/maornissan/webcloner-js.git
cd webcloner-js
npm install
npm run build
# CLI usage:
node dist/cli.js https://TARGET_URL -o ./cloned-site
# Or with proxy:
node dist/cli.js https://TARGET_URL -o ./cloned-site --proxy http://PROXY_HOST:PORT
```

#### ditto.site
```bash
git clone https://github.com/ion-design/ditto.site.git
cd ditto.site
npm install
npm run build
# Start API server:
npm run start:api
# Or use CLI:
npm run cli -- https://TARGET_URL
```

#### website-clone
```bash
git clone https://github.com/zebbern/website-clone.git
cd website-clone
pip install requests beautifulsoup4
python clone.py https://TARGET_URL
```

#### website-cloner
```bash
git clone https://github.com/ZKAW/website-cloner.git
cd website-cloner
python main.py https://TARGET_URL
```

#### fetch-css
```bash
git clone https://github.com/silverwind/fetch-css.git
cd fetch-css
npm install
node -e "const fetchCss = require('./fetch-css'); fetchCss('https://TARGET_URL').then(css => console.log('CSS length:', css.length));"
```

#### extract-css
```bash
git clone https://github.com/projectwallace/extract-css.git
cd extract-css
npm install
# Start HTTP endpoint:
node server.js
# Then request: curl "http://localhost:3000/extract?url=https://TARGET_URL"
```

### Browser Automation & Control Frameworks

#### playwright
```bash
npm install -g playwright
playwright install chromium firefox webkit
# Create script:
cat > re.js << 'EOF'
import { chromium } from 'playwright';
const browser = await chromium.launch({ headless: true });
const page = await browser.newPage();
await page.goto('https://TARGET_URL', { waitUntil: 'networkidle' });
const html = await page.content();
await browser.close();
console.log('HTML length:', html.length);
EOF
node re.js
```

#### puppeteer
```bash
npm install -g puppeteer
# Create script:
cat > re.js << 'EOF'
const puppeteer = require('puppeteer');
(async () => {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();
  await page.goto('https://TARGET_URL', { waitUntil: 'networkidle' });
  const html = await page.content();
  await browser.close();
  console.log('HTML length:', html.length);
})();
EOF
node re.js
```

#### selenium
```bash
# Python example:
pip install selenium webdriver-manager
cat > re.py << 'EOF'
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get('https://TARGET_URL')
html = driver.page_source
driver.quit()
print('HTML length:', len(html))
EOF
python re.py
```

#### obscura-headless-browser
```bash
git clone https://github.com/nxpatterns/obscura-headless-browser.git
cd obscura-headless-browser
cargo build --release
# Fetch a page:
./target/release/obscura fetch https://TARGET_URL -o page.html
# Scrape with stealth:
./target/release/obscura scrape https://TARGET_URL --stealth
# Start MCP server:
./target/release/obscura mcp
```

#### iframer-toolkit
```bash
git clone https://github.com/EduardoFazolo/iframer-toolkit.git
cd iframer-toolkit
npm install
npm run build
iframer-toolkit install deps
# Browse interactively:
iframer-toolkit browse https://TARGET_URL
# Or use MCP server:
iframer-toolkit mcp
```

### JavaScript Deobfuscation & Unpacking

#### webcrack
```bash
git clone https://github.com/j4k0xb/webcrack.git
cd webcrack
pnpm install
pnpm build
# Deobfuscate obfuscator.io output:
npx webcrack obfuscated.js -o deobfuscated.js
# Unpack webpack bundle:
npx webcrack bundle.js -o unpacked/
# List available transformers:
npx webcrack --help
```

#### de4js
```bash
git clone https://github.com/lelinhtinh/de4js.git
cd de4js
# Option 1: Open in browser
# Open index.html in browser, paste code, select decoder
# Option 2: Docker
docker compose up
# Open http://localhost:4000
```

#### js-deobfuscator
```bash
git clone https://github.com/kuizuo/js-deobfuscator.git
cd js-deobfuscator
pnpm install
pnpm build
# CLI usage:
npx js-deobfuscator input.js -o output.js
# With options:
npx js-deobfuscator input.js -o output.js --rename --cleanup
```

#### deobfuscate-js
```bash
git clone https://github.com/pljeroen/deobfuscate-js.git
cd deobfuscate-js
npm install
npm run build
# Run full pipeline:
npx deobfuscate input.js -o output.js
# Run specific passes:
npx deobfuscate input.js -o output.js --passes unpack,string-array,control-flow
```

#### synchrony
```bash
git clone https://github.com/relative/synchrony.git
cd synchrony
npm install -g .
# Run:
synchrony deobfuscate ./file.js -o clean.js
```

#### restringer
```bash
git clone https://github.com/HumanSecurity/restringer.git
cd restringer
npm install
# Run with default pipeline:
npx restringer deobfuscate input.js -o output.js
# Custom pipeline:
npx restringer deobfuscate input.js -o output.js --passes safe:1-10,unsafe:1-5
```

#### decode-js
```bash
git clone https://github.com/echo094/decode-js.git
cd decode-js
npm install
# Target obfuscator:
npm run deob
# Target sojson:
npm run deso
# Target jsconfuser:
npm run deconf
```

#### wakaru
```bash
git clone https://github.com/pionxzh/wakaru.git
cd wakaru
cargo build --release
# Decompile:
./target/release/wakaru input.js -o output.js
# With aggressive recovery:
./target/release/wakaru input.js -o output.js --level aggressive
```

#### obfuscator-io-deobfuscator
```bash
git clone https://github.com/ben-sb/obfuscator-io-deobfuscator.git
cd obfuscator-io-deobfuscator
npm install
npm run build
npx obfuscator-io-deobfuscator input.js -o output.js
```

#### unminify
```bash
git clone https://github.com/shapesecurity/unminify.git
cd unminify
npm install
node bin/unminify.js --safety=unsafe input.js > output.js
```

#### jsClean
```bash
git clone https://github.com/phosphore/jsClean.git
cd jsClean
npm install
node jsClean.js inputfile.js --expandArray > cleaned.js
```

#### reverse-machine
```bash
git clone https://github.com/mariolqn/reverse-machine.git
cd reverse-machine
npm install
# Set OPENAI_API_KEY or ANTHROPIC_API_KEY in .env
# Run with LLM:
npx reverse-machine input.js -o output/ --llm openai
# Cost estimation:
npx reverse-machine input.js -o output/ --cost
```

#### js_recover
```bash
git clone https://github.com/skuznetsov/js_recover.git
cd js_recover
npm install
node app.js input_script.js
# Output: input_script.js.out
# Re-run for deeper recovery:
node app.js input_script.js.out
```

#### jsunveil
```bash
git clone https://github.com/kareemheshaam/jsunveil.git
cd jsunveil
npm install
# Full deobfuscation:
node src/cli.js input.js -o clean.js
# Triage only (dump string map):
node src/cli.js input.js --strings
```

#### javascript-deobfuscator
```bash
git clone https://github.com/ben-sb/javascript-deobfuscator.git
cd javascript-deobfuscator
npm install
npm run build
npx javascript-deobfuscator input.js -o output.js
```

### API Reverse Engineering & Traffic Capture

#### mitmproxy2swagger
```bash
git clone https://github.com/alufers/mitmproxy2swagger.git
cd mitmproxy2swagger
pip install -r requirements.txt
# 1. Capture traffic:
mitmproxy -w capture.flow
# 2. Convert to OpenAPI:
mitmproxy2swagger capture.flow -o openapi.yaml
# 3. Refine openapi.yaml manually, then generate client:
openapi-generator generate -i openapi.yaml -g python -o client/
```

#### reverse-api-engineer
```bash
git clone https://github.com/nottelabs/reverse-api-engineer.git
cd reverse-api-engineer
pip install -r requirements.txt
# Set API key:
export ANTHROPIC_API_KEY=your_key
# Run:
reverse-api-engineer --url https://TARGET_URL --output client.py
# Or interactive mode:
reverse-api-engineer interactive
```

#### api-reverse-engineer
```bash
git clone https://github.com/ctala/api-reverse-engineer.git
cd api-reverse-engineer
# Load as unpacked extension in Chrome:
# 1. Open chrome://extensions/
# 2. Enable "Developer mode"
# 3. Click "Load unpacked" and select this directory
# 4. Click extension icon to start/stop recording
# 5. Download JSONL capture
```

#### reversee
```bash
git clone https://github.com/galusben/reversee.git
cd reversee
npm install
npm run build
# Start desktop app:
npm start
# Or headless mode with MCP:
npm run mcp
```

#### xepor
```bash
git clone https://github.com/xepor/xepor.git
cd xepor
pip install -e .
# Create mitmproxy addon script:
cat > addon.py << 'EOF'
from xepor import Xepor, Route
from mitmproxy.http import HTTPFlow

api = Xepor()

@api.route("/api/.*")
def handle_api(flow: HTTPFlow):
    print("API call:", flow.request.url)
    # Modify request/response here
    flow.response.text = flow.response.text.replace("old", "new")

api.run()
EOF
mitmproxy -s addon.py
```

#### websiteinterceptor
```bash
git clone https://github.com/swyxio/websiteinterceptor.git
cd websiteinterceptor
npm install
# Set API key:
export ANTHROPIC_API_KEY=your_key
# Run:
npm start -- https://TARGET_URL
# Output: TypeScript API client in ./output/
```

#### jshookmcp
```bash
git clone https://github.com/vmoranv/jshookmcp.git
cd jshookmcp
pnpm install
# Start stdio server:
pnpm start
# Or HTTP daemon:
pnpm start -- --mode http --port 3000
```

#### goRE
```bash
git clone https://github.com/hex0punk/goRE.git
cd goRE
go build -o gore ./cmd/gore
# Run with config:
./gore -config config.yaml
```

#### rekit
```bash
git clone https://github.com/b-erdem/rekit.git
cd rekit
pip install -e .
# Capture HAR and generate client:
rekit hargen input.har -o client.py
# Frida HTTP hooking:
rekit apktap -p PROCESS_NAME
```

### Web Scraping & Crawling Frameworks

#### Scrapling
```bash
git clone https://github.com/D4Vinci/Scrapling.git
cd Scrapling
pip install -e .
# Basic fetch:
python -c "from scrapling import Fetcher; f = Fetcher(); r = f.get('https://TARGET_URL'); print(r.title)"
# Stealthy fetch:
python -c "from scrapling import StealthyFetcher; f = StealthyFetcher(); r = f.get('https://TARGET_URL'); print(r.status_code)"
```

#### webmagic
```bash
git clone https://github.com/code4craft/webmagic.git
cd webmagic
mvn clean install
# Create processor:
cat > MyProcessor.java << 'EOF'
import us.codecraft.webmagic.Page;
import us.codecraft.webmagic.Site;
import us.codecraft.webmagic.Spider;
import us.codecraft.webmagic.processor.PageProcessor;

public class MyProcessor implements PageProcessor {
    private Site site = Site.me();
    public void process(Page page) {
        page.putField("title", page.getHtml().xpath("//title/text()"));
    }
    public Site getSite() { return site; }
    public static void main(String[] args) {
        Spider.create(new MyProcessor()).addUrl("https://TARGET_URL").run();
    }
}
EOF
mvn exec:java -Dexec.mainClass="MyProcessor"
```

#### node-crawler
```bash
git clone https://github.com/bda-research/node-crawler.git
cd node-crawler
npm install
cat > crawl.js << 'EOF'
const { Crawler } = require('./src');
const crawler = new Crawler({
  concurrency: 2,
  rateLimit: 1000,
  callback: (error, res, done) => {
    if (error) throw error;
    console.log('Crawled:', res.request.uri.href);
    done();
  }
});
crawler.queue('https://TARGET_URL');
crawler.on('finish', () => console.log('Done'));
EOF
node crawl.js
```

#### ultimate-web-scraper
```bash
git clone https://github.com/cubiclesoft/ultimate-web-scraper.git
cd ultimate-web-scraper
php composer.phar install
cat > scrape.php << 'EOF'
<?php
require_once 'src/Support/autoload.php';
use \CubicleSoft\UltimateWebScraper\Scraper;
$scraper = new Scraper();
$page = $scraper->scrapePage('https://TARGET_URL');
echo $page['body'];
?>
EOF
php scrape.php
```

#### requests-html
```bash
git clone https://github.com/psf/requests-html.git
cd requests-html
pip install -e .
cat > scrape.py << 'EOF'
from requests_html import HTMLSession
session = HTMLSession()
r = session.get('https://TARGET_URL')
r.html.render()  # Downloads Chromium on first run
print(r.html.find('title', first=True).text)
EOF
python scrape.py
```

#### chopper
```bash
git clone https://github.com/jurismarches/chopper.git
cd chopper
pip install -e .
# Extract specific element with CSS context:
python -m chopper https://TARGET_URL "xpath:////article" --css
```

#### maxun
```bash
git clone https://github.com/getmaxun/maxun.git
cd maxun
docker compose up -d
# Access UI at http://localhost:3000
# Create robot via UI, or use CLI:
npm run cli -- scrape https://TARGET_URL
```

#### QExplore
```bash
git clone https://github.com/salmansherin/QExplore.git
cd QExplore
pip install -r requirements.txt
python qexplore.py --url https://TARGET_URL --browser chrome
```

#### colly
```bash
git clone https://github.com/gocolly/colly.git
cd colly
go get -d ./...
cat > crawl.go << 'EOF'
package main
import "github.com/gocolly/colly/v2"
func main() {
  c := colly.NewCollector()
  c.OnHTML("title", func(e *colly.HTMLElement) { println(e.Text) })
  c.Visit("https://TARGET_URL")
}
EOF
go run crawl.go
```

#### katana
```bash
git clone https://github.com/projectdiscovery/katana.git
cd katana
go build -o katana ./cmd/katana
./katana -u https://TARGET_URL -headless -depth 2 -output results.txt
```

### Archive & DOM Tools

#### domdig
```bash
git clone https://github.com/fcavallarin/domdig.git
cd domdig
npm install
# Scan target:
node domdig.js -u https://TARGET_URL
# With login sequence:
node domdig.js -u https://TARGET_URL -l login.json
```

#### dom-distill
```bash
git clone https://github.com/skirianov/dom-distill.git
cd dom-distill
npm install
npm run build
# Use in Node.js:
node -e "const { distill } = require('./dist'); const result = distill('<html>...</html>'); console.log(result.tree);"
# Use with Playwright:
# await page.evaluate(() => window.domDistill.distill(document.documentElement));
```

#### domato
```bash
git clone https://github.com/googleprojectzero/domato.git
cd domato
# Generate HTML:
python generator.py html > test.html
# Generate JS:
python generator.py javascript > test.js
# Custom grammar:
python generator.py -g custom.txt > output.html
```

#### domcssdump
```bash
git clone https://github.com/jnpn/domcssdump.git
cd domcssdump
npm install
# Dump URL:
node dump-url.js https://TARGET_URL ./output
# View diff:
npx serve ./output
# Open explorer.html in browser
```

#### grab-site
```bash
git clone https://github.com/ArchiveTeam/grab-site.git
cd grab-site
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
grab-site --depth 2 --concurrency 2 https://TARGET_URL
# View dashboard:
gs-server
```

#### WebArchiveExtractor
```bash
git clone https://github.com/robrohan/WebArchiveExtractor.git
cd WebArchiveExtractor
# Build (macOS):
xcodebuild
# Use CLI:
./WebArchiveExtractor input.webarchive -o ./extracted
```

#### webarchiveplayer
```bash
git clone https://github.com/ikreymer/webarchiveplayer.git
cd webarchiveplayer
pip install -r requirements.txt
# Start replay server:
python serve.py ./archives/
# Open http://localhost:8090
```

#### pywebarchive
```bash
git clone https://github.com/bmjcode/pywebarchive.git
cd pywebarchive
pip install -e .
# Extract file:
python -m webarchive.extractor input.webarchive -o ./extracted
```

#### InternetArchiveExtractor
```bash
git clone https://github.com/WEB-CHILD/InternetArchiveExtractor.git
cd InternetArchiveExtractor
pip install -r requirements.txt
# Download mode:
python -m internetarchiveextractor download --cdx input.csv --output ./warcs
# Convert mode:
python -m internetarchiveextractor convert --input ./warcs --output output.warc.gz
```

#### WebArchiver
```bash
git clone https://github.com/muldercw/WebArchiver.git
cd WebArchiver
docker compose up -d
# Access UI at http://localhost:3000
# Or manual install:
npm install
npm run build
node dist/cli.js crawl https://TARGET_URL
```

#### unwebarchiver
```bash
git clone https://github.com/hteumeuleu/unwebarchiver.git
cd unwebarchiver
# Follow README for build instructions
# Extract:
./unwebarchiver input.webarchive -o ./output
```

#### Browser.Reverse.Engineering.Toolkit
```bash
git clone https://github.com/Dvurechensky/Browser.Reverse.Engineering.Toolkit.git
cd Browser.Reverse.Engineering.Toolkit
npm install
# 1. Capture:
node capture.js https://TARGET_URL -o ./capture
# 2. Crawl:
node crawl.js ./capture -o ./crawl
# 3. Reconstruct:
node reconstruct.js ./crawl -o ./report
```

#### WebPlotDigitizer
```bash
git clone https://github.com/automeris-io/WebPlotDigitizer.git
cd WebPlotDigitizer
docker compose up --build
# Open http://localhost:8080
# Or use hosted version: https://automeris.io/WebPlotDigitizer/
```

### Auxiliary & Specialized Tools

#### DarkRide
```bash
git clone https://github.com/DarkRideApp/DarkRide.git
cd DarkRide
docker compose up -d
# Access UI at http://localhost:3001
# Connect Android device via ADB:
adb devices
```

#### WebTwin
```bash
git clone https://github.com/sirioberati/WebTwin.git
cd WebTwin
pip install -r requirements.txt
python app.py
# Open http://localhost:5000
# Enter target URL and download ZIP
```

#### zip-page-extractor
```bash
git clone https://github.com/sarahcssiqueira/zip-page-extractor.git
cd zip-page-extractor
pip install -r requirements.txt
python extract.py https://TARGET_URL -o output.zip
# Or use Flask UI:
python app.py
```

#### agent-skill-wannengcopy
```bash
git clone https://github.com/wuxie888/agent-skill-wannengcopy.git
cd agent-skill-wannengcopy
# This is a skill definition for AI agents (Claude Code, Codex)
# Copy SKILL.md to your agent skills directory:
cp SKILL.md ~/.config/kilo/skills/wannengcopy/SKILL.md
# Use with agent: "Clone example.com using wannengcopy skill"
```

## Related Skills

- `@analyze-implementation` - For analyzing how existing code implements features
- `@cross-check-code-samples` - For validating implementations against reference code
- `@debug-apply-strategies` - For systematic debugging of reverse-engineered code
- `@explain-code` - For understanding complex deobfuscated code
