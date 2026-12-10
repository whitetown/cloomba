---
title: "30 GB in 15 days: what crawlers cost a server-rendered site"
meta_description: "A hosting bill didn't match our traffic. Measuring what the server actually sent showed three causes, and we fixed all three in one evening."
section: "Build notes"
section_position: 10
position: 30
status: published
generated: from whitetown/cloomba-content — do not edit here, open an issue instead
---

I opened our [Railway](https://railway.com?referralCode=whitetown) usage panel and saw a number that didn't make sense: our web app had sent **30.36 GB of data in just 15 days**, putting us on track for roughly 60 GB a month. Meanwhile, our API, which serves the exact same site data plus both of our mobile apps, had sent only **1.09 GB**.

The traffic didn't match our human user count, which meant our server was spending bandwidth on something else. I decided to tackle it methodically, one step at a time: measure what was actually leaving the server, block useless bots, add compression, and strip unnecessary data from the initial page load.

### What I found in the logs

Before touching any code, I looked at what the server was actually doing. A four-minute slice of our server logs showed 15 incoming requests and zero human visitors: 10 from SemrushBot, 3 from Facebook, and 2 from a client reporting an old version of Chrome. [Cloudflare](https://cloudflare.com)'s 7-day crawler report confirmed the scale: **20,150 successful crawler requests** in a single week.

Digging deeper into the payloads, I found three reasons why those bot visits were costing us so much bandwidth:

1. **Every page carried the entire translation dictionary.** Our site supports multiple languages, and all 2,759 interface strings for a given language, roughly 140 KB, were being serialized directly into every server-rendered HTML page. That single dictionary accounted for 56% of our home page (249 KB), 68% of a help page (229 KB), and 78% of an event page (181 KB). Even a basic "404 Not Found" page weighed 155 KB.
2. **The origin server compressed nothing.** In our host's logs, the bytes sent for the home page matched the raw uncompressed HTML: 250,744 bytes. Our framework's static-file compression was off by default, and rendered pages weren't compressed at all.
3. **Our sitemap was large and uncached.** With 3,633 URLs, each listing 12 language alternates, it weighed **4.4 MB**. It was being fetched about 30 times a day, roughly 140 MB daily for that one file.

There was a reason we hadn't noticed any of this earlier. Every check we had ever run went through Cloudflare, and Cloudflare compresses responses on the way to the visitor. From a browser, everything looked reasonably efficient.

But that is not where the hosting bill is measured. Railway counts what leaves our origin server, and our origin server was sending everything uncompressed. We had been measuring the wrong thing.

### Three fixes in one evening

Once the numbers were clear, we rolled out three changes that evening.

#### 1. Blocking crawlers that bring no value

We reviewed which bots were hitting our routes and separated the ones that help people find Cloomba from the ones collecting data for third-party tools.

We blocked the crawlers of two SEO tools (SemrushBot and AhrefsBot) as well as search engines for markets we don't operate in (Baiduspider and PetalBot). At the same time, we kept Google, Bing, Apple, DuckDuckGo, and Facebook's link-preview fetcher. We also kept access open for all AI crawlers, including training bots, per an earlier decision we made about how we want Cloomba indexed by AI agents.

One small hurdle: Cloudflare's free plan allows five custom WAF rules, and we were already using all five. I added the new crawler conditions to one of our existing rules.

#### 2. Enabling compression at the origin

Next, I turned on Brotli compression at the origin server for dynamic pages, the sitemap, and other text responses, while configuring our build step to pre-compress static assets.

Instead of using Brotli's default quality setting of 11, I set it to **quality 5**. On our pages, quality 11 took around 260 ms per render, whereas quality 5 took about 4 ms: roughly as fast as Gzip, while producing files about 8% smaller.

| Route / File | Uncompressed | After Brotli (Q5) |
| --- | --- | --- |
| Home page | 252 KB | 64 KB |
| Event page | 181 KB | 50 KB |
| Help page | 229 KB | 63 KB |
| Sitemap | 4.4 MB | 30 KB |

After deploying at 23:12, our host's log showed it: an event page that previously left the origin at 188,701 bytes went out at **51,883 bytes**, 3.6 times smaller.

#### 3. Taking the dictionary out of the HTML

Compressing the HTML helped, but we were still sending 2,759 UI strings on every single page load.

The solution was already there. Each language's dictionary existed as its own cached file, which the app fetched whenever a user switched languages. So why were we also putting the same translations into every HTML response?

We decided to use the existing files for the initial render too. Now the server-rendered HTML simply names the page's language, and the browser loads that language's dictionary file, helped by a preload hint so it starts fetching right away. On a fresh connection, Cloudflare serves the compressed English dictionary (36,288 bytes) from its edge cache in about 55 ms, and visitors keep it in their own browser cache across page views.

We deployed this final change at 23:44. Taking the dictionary out dropped a raw event page from 181 KB to 40.7 KB. Combined with origin compression, the host's log then recorded a crawler fetching an event page at just **9,832 bytes**, down from roughly 180 KB earlier that same evening.
