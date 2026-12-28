# Catalin Jora

Personal site and writing at [jocatalin.com](https://jocatalin.com).

Local AI, ops to AI engineering, sovereign cloud, entrepreneurship, and co-op consulting.

## Local development

Requires [Hugo](https://gohugo.io/) 0.173.2 or newer.

```bash
hugo server
```

Production build:

```bash
hugo --gc --minify
```

The site is deployed on Netlify from the `master` branch.

## Content

- Posts live in `content/` under a section such as `writing/`
- About page: `content/about-me.md` (`/about-me/`)
- Writing index: `content/writing/_index.md` (`/writing/`)
- Old meetup URLs under `/tech-event/` redirect to the homepage
