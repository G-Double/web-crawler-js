# web-crawler-js
A JavaScript web crawler implementation
# Web Crawler JS

A simple, respectful web crawler in JavaScript/Node.js with robots.txt compliance and rate limiting.

## Installation

```bash
npm install
```

## Usage

```javascript
const WebCrawler = require('./crawler');

const crawler = new WebCrawler({
    maxPages: 10,
    delay: 2000 // 2 seconds between requests
});

async function crawlSite() {
    try {
        const results = await crawler.crawl(['https://example.com']);
        console.log(`Crawled ${results.length} pages`);
        
        results.forEach(result => {
            if (!result.error) {
                console.log(`📄 ${result.title}`);
                console.log(`🌐 ${result.url}`);
                console.log(`🔗 ${result.links.length} links found`);
                console.log('---');
            }
        });
    } catch (error) {
        console.error('Error:', error.message);
    }
}

crawlSite();
```

## Configuration

```javascript
new WebCrawler({
    maxPages: 50,           // Max pages to crawl
    delay: 1000,           // Delay between requests (ms)
    maxDepth: 3,           // Max crawling depth
    sameDomainOnly: true,  // Stay on same domain
    excludePatterns: [     // Skip these URL patterns
        '/admin/', 
        '\\.pdf$'
    ]
})
```

## Methods

- `crawler.crawl(urls)` - Start crawling from seed URLs
- `crawler.getStats()` - Get crawling statistics
- `crawler.reset()` - Reset crawler state

## Features

- ✅ Respects robots.txt automatically
- ✅ Rate limiting with configurable delays
- ✅ Extracts titles, descriptions, links, images
- ✅ Prevents infinite loops
- ✅ Error handling and recovery
- ✅ Domain filtering options

## Ethical Usage

- Always include delays between requests
- Respect website terms of service
- Check robots.txt compliance (handled automatically)
- Don't overwhelm servers

## Requirements

- Node.js >= 14.0.0
- Dependencies: axios, cheerio, robots-parser

## License

MIT
