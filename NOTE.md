# Challenge Writeup

**What I picked:** 
Removing a duplicate, redundant image preload tag for the LCP (Largest Contentful Paint) image on the Product Details Page (PDP) in `layout/theme.liquid`.

**Why it's the highest-impact thing here:** 
Performance directly impacts conversion rates, particularly on mobile. Having two `<link rel="preload">` tags targeting the exact same hero image—but with different `imagesrcset` and `imagesizes` logic—forces the browser to evaluate and often download *two* different resolutions of the same heavy asset simultaneously. This completely undermines the purpose of the preload, causing the very render-blocking bandwidth contention it was intended to solve. Fixing this immediately improves perceived load times (LCP) globally across all product pages, making it a high-leverage, zero-risk fix compared to an unnecessary UI redesign.

**What I did:** 
I audited `layout/theme.liquid` and identified two separate LCP preload blocks. I removed the older, less-optimized block (lines 16-26) which was blindly preloading the 1200w variant, and preserved the more robust, carefully breakpoint-optimized block (lines 86-111) that accurately references the Mo Chef PDP trace.

**What I'd do next:** 
Audit third-party apps for render-blocking JavaScript (e.g. leveraging `defer-third-party.liquid` more aggressively) and verify that all below-the-fold carousel images in `cart-drawer.liquid` have `loading="lazy"` properly applied.
