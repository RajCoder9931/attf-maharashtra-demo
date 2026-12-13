# attf-maharashtra-demo

Client pitch demo: a redesigned ATTF Maharashtra website, built by Ravi Raj Tiwari (Sarvia AI).

This is not the official ATTF Maharashtra website. All copy and photographs belong to ATTF Maharashtra and are taken from https://attfmaharashtra.org/.

Live preview: https://rajcoder9931.github.io/attf-maharashtra-demo/

## What it is

A static single-page site: React 18, Tailwind CSS, Framer Motion, built with Vite and served from GitHub Pages with hash routing.

- 11 main pages plus a page for each of the 23 para sports
- Volunteer and contact forms with a required consent tick; sending opens the visitor's own email app addressed to attfmaharashtra@gmail.com, nothing is stored
- Donate now opens ATTF Maharashtra's own Razorpay page
- Content, district contacts and photographs lifted from attfmaharashtra.org (December 2026)

## Build

```
npm install
npm run build     # outputs dist/
```

Publish the contents of `dist/` at the repository root.
