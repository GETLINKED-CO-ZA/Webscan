# LINK Business Intelligence

A LINK-branded website investigator that crawls publicly accessible pages and prepares a Google Business Profile information pack.

## What it does
- Accepts a public website URL.
- Checks the homepage, internal links, sitemap.xml and robots.txt sitemap hints.
- Visits up to 35 relevant public pages by default (configurable).
- Extracts business name, contact details, social profiles, services, products, locations, opening hours and page summaries.
- Produces a Google Business Profile preparation report with evidence, suggestions and missing-information checks.
- Exports the report as JSON or a printable PDF via the browser's Print dialog.

## Important limitations
- A website crawl cannot reveal pages that are private, password-protected, blocked, unlinked and absent from sitemaps, or otherwise undiscoverable.
- Some websites block automated requests, require JavaScript rendering, or publish incomplete information. This version uses server-side HTML fetching; it does not run a full browser.
- Google Business Profile categories and eligibility must be confirmed by the business owner in Google. The tool suggests categories; it does not publish or edit a Google profile.
- Opening hours and business attributes are reported only when found. Never treat an AI suggestion as verified fact.
- Only crawl websites you own or have permission to inspect. Respect robots.txt, website terms and applicable privacy laws.

## Deploy to Vercel
1. Download and unzip this project.
2. Create a GitHub repository, for example `link-business-intelligence`.
3. Upload **all files and folders inside this ZIP** to the repository root (not the containing folder).
4. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy. No build command is required.
5. Optional AI writing: in Vercel open **Project → Settings → Environment Variables** and add `OPENAI_API_KEY` with your own API key. Optionally add `OPENAI_MODEL` (default `gpt-4o-mini`). Redeploy after adding environment variables.

## Run locally
Requires Node.js 20 or later.
```bash
npm install
cp .env.example .env
npm run dev
```
Then open the local URL shown by Vercel.

## Configuration
- `MAX_PAGES`: maximum pages to inspect (default 35, hard cap 60).
- `CRAWL_TIMEOUT_MS`: per-page request timeout (default 12000).
- `OPENAI_API_KEY`: optional key for AI-assisted synthesis.

## Privacy
Submitted URLs and fetched page content are processed by the Vercel function. If an OpenAI key is configured, extracted website content is also sent to OpenAI to generate the report. Do not submit sites containing private or confidential information. The app does not store reports in a database.
