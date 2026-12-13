<a href="https://vikneshh.vercel.app">
  <img src="./assets/hero.svg" width="100%" alt="Vikneshh N, Full Stack Developer in Chennai. I build web apps that hold up under load: 12,000 simulated buyers, 0 items oversold, p95 latency 250 to 50 ms, 3 LLM fallback tiers, 0.8 s desktop LCP, SEO 100.">
</a>

<p align="center">
  <a href="https://vikneshh.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://vikneshh.vercel.app/Vikneshh_FullStack_Developer.pdf"><b>Résumé</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/vikneshh"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:viknesh3012002@gmail.com"><b>Email</b></a>
</p>

<br>

Full Stack Developer with **2.6+ years** of professional experience, currently Frontend Developer at **LateShipment.com**. I build full stack in React, Node and MongoDB, and in production I've shipped a RAG assistant and a homepage rebuild.
Most of my work comes back to one question: **what happens when it gets busy?** For example, 12,000 buyers hitting one item at once, an LLM provider rate-limiting halfway through an answer, or a homepage that has to paint in under a second.

<br>

## `~/under-load`

<a href="https://github.com/Vikneshh/flashdrop">
  <img src="./assets/flashdrop.svg" width="100%" alt="Flashdrop architecture: k6 buyers, waiting room with rate limits, Nginx, three stateless API servers, Redis Lua stock holds, BullMQ jobs into MongoDB. 0 items oversold, p95 cut 80 percent, 30 percent payment failures with no orders lost.">
</a>

**Flashdrop.** A limited-drop sales engine. I stopped race conditions with atomic Redis Lua scripts, added a virtual waiting room to keep bots and line-skippers out, and kept every paid order through mid-sale server crashes.
[Live demo](https://flashdrop-f62a.onrender.com/) · [Code](https://github.com/Vikneshh/flashdrop)

<br>

<img src="./assets/ellis.svg" width="100%" alt="Ellis AI: questions are answered from a Vectorize index of 600+ pages, with a 3-tier LLM fallback from Groq GPT-OSS 120B to GPT-OSS 20B to Llama 3.1 8B on Workers AI. 10 internal users, $0 per month.">

**Ellis AI.** An internal RAG chatbot at LateShipment.com, rolled out to 10 people. When one model fails over, the next one answers, so it stays up through provider outages and rate limits. Usage analytics live in Cloudflare D1.
<sub>Internal tool, so there's no public repo.</sub>

<br>

<a href="https://www.lateshipment.com">
  <img src="./assets/homepage.svg" width="100%" alt="LateShipment.com homepage, rebuilt from Figma. PageSpeed Insights at launch: Performance 94 mobile and 98 desktop, Accessibility 96, Best Practices 100, SEO 100. 0.8 s desktop LCP, 4 of 4 agentic browsing, 120+ pages of SEO and Core Web Vitals fixes.">
</a>

**LateShipment.com homepage.** I rebuilt it from Figma designs with lazy-loaded media and below-the-fold sections, which got near-zero layout shift. I also work with marketing, SEO and product on redirects, canonicals, schema markup and Core Web Vitals across 120+ sitemap pages.

<br>

<details>
<summary><b>Also built: CommitHub</b>, a matching app for developers, with real-time chat</summary>
<br>

A full stack MERN app where developers browse profiles, like or pass, and match.
It has JWT auth with protected routes, a paginated and filtered feed, bcrypt hashing, and Nodemailer emails on signup and new matches. Matches can chat in real time over Socket.IO and Redux Toolkit. It's deployed on AWS EC2 behind Nginx and PM2.

[Live demo](https://commithubdev.duckdns.org) · [Code](https://github.com/Vikneshh/commithub-backend)
</details>

<br>

## `~/changelog`

```diff
@@ Jul 2024 → now · Frontend Developer · RIP-IT Solutions (LateShipment.com) @@
+ Ellis AI: RAG chatbot, 3-tier LLM fallback, 10 internal users, $0/month
+ Homepage rebuild: PSI 94 mobile / 98 desktop, 0.8 s desktop LCP
+ Technical SEO + Core Web Vitals across 120+ sitemap pages

@@ side projects @@
+ Flashdrop: 3 API servers behind Nginx, 12,000 simulated buyers, 0 oversold
+ CommitHub: MERN + Socket.IO, live on AWS EC2

@@ 2021 → 2024 · BCA · Jamal Mohamed College, Tiruchirappalli @@
```

## `~/stack`

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,react,redux,tailwind,nodejs,express,mongodb,redis,docker,nginx,aws,cloudflare,vercel,git&perline=8" alt="JavaScript, TypeScript, React, Redux, Tailwind CSS, Node.js, Express, MongoDB, Redis, Docker, Nginx, AWS, Cloudflare, Vercel, Git">
</p>

<sub><b>Also:</b> BullMQ · Socket.IO · JWT · Mongoose · Cloudflare Workers, D1 &amp; Vectorize · Groq · RAG · k6 load testing · PM2 · Render · Core Web Vitals · Technical SEO · Accessibility</sub>

<!--
  Now learning: add one line here only if it's true, e.g.
  <sub><b>Now learning:</b> ...</sub>
-->

## `~/activity`

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=Vikneshh&show_icons=true&hide_border=true&hide_title=true&include_all_commits=true&count_private=true&bg_color=0d0f14&text_color=9aa0b4&icon_color=4dd8ff&title_color=eef0f6&ring_color=ff4d8d&border_radius=16" height="165" alt="GitHub stats for Vikneshh">
  <img src="https://streak-stats.demolab.com?user=Vikneshh&hide_border=true&border_radius=16&background=0d0f14&stroke=1f2430&ring=ff4d8d&fire=ffc93c&currStreakNum=eef0f6&sideNums=eef0f6&currStreakLabel=4dd8ff&sideLabels=9aa0b4&dates=5d6378" height="165" alt="GitHub contribution streak for Vikneshh">
</p>

<br>

<p align="center">
  <sub>Every number on this page comes from a load test, an audit, or production. Ask me how I measured any of them.</sub>
</p>
