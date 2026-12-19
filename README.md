# forbzai-website

Landing page for Forbzai's AI phone receptionist offer for HVAC businesses (forbzai.com).

Static site, no build step: `index.html` plus images, icons and the hero video. Serve the folder as it is (Cloudflare Pages or Workers static assets, output directory `/`).

- `robots.txt` and `sitemap.xml` for search engines
- `_headers` sets caching for images and video, and basic security headers
- Booking link and demo number are set at the top of the main script (`BOOK_URL`, `DEMO_LINE`)
