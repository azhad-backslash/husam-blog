# Husam's Blog

A minimal personal blog built with [Astro](https://astro.build), Markdown, and Tailwind CSS.

## Pages

- `/` — Homepage with recent posts
- `/blog` — All posts
- `/about` — About page

## Commands

| Command         | Action                              |
| --------------- | ----------------------------------- |
| `npm install`   | Install dependencies                |
| `npm run dev`   | Start dev server at `localhost:4321` |
| `npm run build` | Build for production                |
| `npm run preview` | Preview the production build      |

## Writing a post

Create a new `.md` file in `src/content/blog/`:

```markdown
---
title: 'My Post Title'
description: 'A short summary'
pubDate: 'Jun 22 2026'
heroImage: '../../assets/blog-placeholder-1.jpg'
---

Your content here.
```

## Deploy to Vercel

The code is on GitHub: https://github.com/azhad-backslash/husam-blog

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub
2. Import the `husam-blog` repository
3. Vercel auto-detects Astro — click **Deploy** (no extra settings needed)
4. After deploy, update `site` in `astro.config.mjs` with your Vercel URL (e.g. `https://husam-blog.vercel.app`)

## Dark mode

Use the sun/moon toggle in the header. Your preference is saved in the browser.
