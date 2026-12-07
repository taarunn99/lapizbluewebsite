<p align="center"><img src=".github/banner.svg" alt="lapizblue.com. WordPress to Next.js, rankings kept." width="100%"/></p>

<p align="center">
  <a href="https://lapizblue.com"><img src="https://img.shields.io/badge/Live-lapizblue.com-3aa0ff?style=for-the-badge" alt="Live site"/></a>
  <a href="https://tarunshukla.com/work/lapizblue-relaunch"><img src="https://img.shields.io/badge/Case_study-tarunshukla.com-0b2147?style=for-the-badge" alt="Case study"/></a>
  <img src="https://img.shields.io/badge/Lighthouse-99%20%2F%2096%20%2F%20100%20%2F%20100-2ea043?style=for-the-badge" alt="Lighthouse 99 96 100 100"/>
</p>

# lapizblue.com

The website of Lapiz Blue General Trading, a construction chemicals and building materials distributor in the UAE. Rebuilt from WordPress to Next.js and live since 24 Dec 2025.

## The challenge

The old site had a mobile Lighthouse score of 66 and about 1,200 pages on Google, most of them ghost pages the old setup made on its own. Buyers find the company by searching the brands it sells, and every one of those addresses held some ranking. Delete them carelessly and the enquiries stop.

## What changed

| | Before | After |
|---|---|---|
| Lighthouse (performance, accessibility, best practices, SEO) | 66 / 83 / 74 / 92 | **99 / 96 / 100 / 100** |
| Pages on Google | about 1,200 | **62 core pages** |
| Page load | | **under 1 second** |
| Rankings | | **kept**, brand searches at position 1 |

1. **Rebuilt** in Next.js with server components by default and small client islands only where something moves.
2. **Redirected** every old address with a 301 to its new home, so no ranking was thrown away.
3. **Moved** hosting and mail records with no downtime for the website or email.

## Inside the site

- Brand and product category pages, About, Contact, Careers, FAQ and legal pages.
- Contact, quote and careers forms with email delivery, plus WhatsApp enquiry buttons with lead logging.
- **Technical data sheet pages:** one page per product with Product, BreadcrumbList and FAQPage structured data, a verified TDS download, a spec table and related products. Built from a manifest with automated checks before anything ships.
- Sitemaps, robots.txt, llms.txt and structured data for Google and AI search.
- Below the fold components load on demand; heavy libraries were removed to keep the first load small.

## Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Run it

```bash
npm install
npm run dev
```

Built by [Tarun Shukla](https://tarunshukla.com).
