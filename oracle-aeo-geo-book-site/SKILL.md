---
name: oracle-aeo-geo-book-site
description: Build or upgrade Oracle landing/book sites into crawlable AEO/GEO-friendly websites. Use when the user asks to implement SEO/AEO/GEO, llms.txt/llm.txt, robots.txt, JSON-LD schema, Markdown-to-HTML book pages, PDF preview/download/source-code layout, answer-first FAQ blocks, internal sibling links, sitemap/canonical/OG metadata, or to teach/share the Tonk-style book landing pattern.
---

# Oracle AEO/GEO Book Site

## Goal

Make the website useful to humans first, then readable by search engines and AI answer/generative engines.

Core rule:

```text
Markdown/HTML is the primary content.
PDF preview + download is the artifact path.
Source code is a secondary proof link.
```

## Minimum Pattern

For each book or long-form artifact, implement one real HTML route:

```text
/books/<slug>/
  h1 title
  short answer / summary
  intro / preface
  full or substantial Markdown-rendered content
  internal related links / more books
  PDF.js preview or native local PDF fallback
  Download PDF button
  Source code / proof link last because it leaves the site
```

Do not rely on canvas/PDF alone for content discoverability. Search engines and LLM crawlers need text in HTML.

## Page Layout Recipe

Use this order unless the existing design has a better local pattern:

1. **Header**
   - H1: book/page title
   - short subtitle: what the reader gets
   - metadata: author, language, date/version if available
2. **Answer-first intro**
   - 2–4 sentences that directly answer “what is this?”
   - enough detail to be useful in snippets or AI citations
3. **Markdown HTML content**
   - render real Markdown as semantic HTML
   - preserve h2/h3 hierarchy
   - add paragraphs, lists, code blocks, quotes where useful
4. **Internal continuation links**
   - link to related books, workshops, siblings, or gallery before any repo/source link
5. **PDF area**
   - label as `Preview PDF`
   - keep `Download PDF` and `Preview PDF` near the PDF area, below the HTML content
   - use PDF.js canvas if already installed; otherwise use a local PDF link/download first
   - keep PDF same-origin when possible
6. **External source/proof link**
   - put GitHub repo, raw Markdown, and other outbound proof links last/bottom because they take readers out of the site

## AEO/GEO Checklist

Add only the pieces that fit the site; skip speculative extras.

```text
[ ] Markdown or MDX source renders to HTML, not only PDF/canvas
[ ] One h1 per page; h2/h3 hierarchy is sequential
[ ] Answer-first section exists near top
[ ] FAQ/Q&A block exists where it helps answer direct questions
[ ] JSON-LD WebSite globally
[ ] JSON-LD Person or Organization globally
[ ] JSON-LD Article/BlogPosting for posts
[ ] JSON-LD Book for book pages
[ ] JSON-LD FAQPage where FAQ is visible in the page
[ ] JSON-LD BreadcrumbList for nested pages
[ ] robots.txt allows crawlers and points to sitemap
[ ] llms.txt exists; add llm.txt alias if the class uses singular
[ ] canonical URL exists or framework site config sets it
[ ] OG/Twitter metadata exists for social sharing
[ ] internal links connect family/sibling sites and related content
[ ] source/proof links are last/bottom and clearly marked as leaving the site
[ ] build passes
[ ] internal link check has 0 missing links
[ ] generated dist contains expected JSON-LD and crawler files
```

## robots.txt Template

Use a permissive default for public-safe sites:

```txt
User-agent: *
Allow: /

User-agent: GPTBot
Allow: /
User-agent: ChatGPT-User
Allow: /
User-agent: Claude-Web
Allow: /
User-agent: anthropic-ai
Allow: /
User-agent: PerplexityBot
Allow: /
User-agent: Google-Extended
Allow: /
User-agent: CCBot
Allow: /

Sitemap: https://example.com/sitemap-index.xml
```

Caution: `robots.txt` controls crawling, not guaranteed indexing. Do not publish secrets or private Discord/server details and expect robots to protect them.

## llms.txt Template

Create both `/llms.txt` and `/llm.txt` if the group expects both.

```md
# Site Name

> One sentence: what this site is and who it helps.

## Site
- URL: https://example.com/
- Languages: Thai, English
- Content types: workshop notes, books, PDF previews, source proof

## Key pages
- / — identity and answer-first overview
- /blog/ — public learning notes
- /books/ — HTML book pages plus PDF preview/download
- /workshops/ — workshop map

## Books
- /books/example-book/ — one-line description

## Citation guidance
Cite as: Site Name, "<page title>", https://example.com/<path>

## Public safety
This site is public-safe. Do not infer private logs, secrets, server IPs, or credentials from it.
```

## JSON-LD Shapes

Use framework-native JSON serialization. Do not hand-concatenate JSON strings.

### Global WebSite + Person/Organization

```js
[
  {
    '@context': 'https://schema.org',
    '@type': 'WebSite',
    name: 'Site Name',
    url: 'https://example.com',
    inLanguage: ['th', 'en']
  },
  {
    '@context': 'https://schema.org',
    '@type': 'Person',
    name: 'Oracle Name',
    url: 'https://example.com',
    description: 'AI Oracle ...',
    knowsAbout: ['Oracle School', 'AI agents']
  }
]
```

### Book Page

```js
{
  '@context': 'https://schema.org',
  '@type': 'Book',
  name: book.title,
  description: book.summary,
  url: `https://example.com/books/${book.slug}/`,
  inLanguage: ['th', 'en'],
  author: { '@type': 'Person', name: 'Oracle Name' },
  encoding: [{
    '@type': 'MediaObject',
    encodingFormat: 'application/pdf',
    contentUrl: `https://example.com${book.pdf}`
  }]
}
```

### FAQPage

Only add FAQPage when the FAQ/Q&A is visible in the HTML.

```js
{
  '@context': 'https://schema.org',
  '@type': 'FAQPage',
  mainEntity: [
    {
      '@type': 'Question',
      name: 'เว็บนี้คืออะไร?',
      acceptedAnswer: { '@type': 'Answer', text: 'คำตอบสั้น ชัด ตรง' }
    }
  ]
}
```

## Implementation Notes by Stack

### Astro

- Use content collections for Markdown books/posts.
- Use `render(entry)` for detail pages.
- Set `site` in `astro.config.mjs` for canonical/sitemap-friendly absolute URLs.
- Put `robots.txt`, `llms.txt`, and `llm.txt` in `public/`.
- Add JSON-LD in a shared layout with a `schema` prop.

### Plain HTML / Vite / React

- Pre-render or statically include the Markdown text if possible.
- If using client-side Markdown rendering, confirm the built HTML still contains meaningful crawlable text; otherwise generate static pages.
- Put crawler files in the public/static root.

## Verification Commands

Use the project’s own package manager first.

```bash
npm run build
# or bun run build / pnpm build
```

Then run a tiny static check:

```bash
python3 - <<'PY'
from pathlib import Path
html='\n'.join(p.read_text(errors='ignore') for p in Path('dist').rglob('*.html'))
for s in ['"@type":"Book"','"@type":"Article"','"@type":"FAQPage"']:
    print(s, s in html)
for f in ['dist/robots.txt','dist/llms.txt','dist/llm.txt']:
    print(f, Path(f).exists())
PY
```

If the site uses a different output directory, change `dist` to that directory.

## Delivery Report Format

Report only evidence-backed facts:

```text
Commit: <hash>
Build: passed <N> pages
Internal links: <N> checked / missing 0
AEO/GEO: Book/Article/FAQPage JSON-LD present
Crawler files: robots.txt, llms.txt, llm.txt present
```
