# Personal Portfolio — Andres Gonzalez

Repository: [Zappandy/Personal-Portfolio](https://github.com/Zappandy/Personal-Portfolio)

---

## Running locally

```bash
# If you edited Markdown content (musings / learning):
uv run build.py

# Serve the site
python3 -m http.server 8080
```

Then open `http://localhost:8080`. For pure HTML/CSS changes, skip the build step and serve directly.

---

## Project structure

```
.
├── index.html              # Portfolio landing page
├── style.css               # Shared styles
├── writing/                # Writing section hub
├── musings/                # Musings index + generated post pages
├── learning/               # Learning log index + generated post pages
├── projects/               # Project detail pages (hand-maintained HTML)
│   ├── data-pipeline/
│   │   └── index.html
│   └── graph-transformer/
│       └── index.html
├── content/                # Markdown sources for Writing (musings + learning only)
│   ├── musings/
│   ├── learning/
│   └── README.md           # Frontmatter guide for posts
├── assets/                 # Images and static assets
└── build.py                # Generates Writing pages from Markdown; run before pushing
```

---

## Design decisions

### Stack
Vanilla HTML/CSS/JS — no framework, no build step, no dependencies. Chosen deliberately: instant load, deployable anywhere (GitHub Pages, Netlify, a USB stick), and fully auditable by anyone reading the source. The complexity budget is visual, not technical.

### Liquid Glass
Follows Apple's iOS 26 / macOS 26 design language. Key properties applied throughout:

| Element | Treatment |
|---|---|
| Navigation | Dark translucent bar with a soft blur |
| Cards (publications, experience, projects) | Translucent white with a light blur and soft border |
| Interest tags / skill pills | Frosted glass pills |
| Buttons | Primary blue and translucent secondary styles |

The hero uses a deep navy-teal gradient (`#060d1a` base + layered radial gradients). The research and experience sections use a light blue-tinted background.

### Layout
- **Hero**: Two-column introduction with a swappable code card. Collapses to one column on mobile.
- **Content**: Research and selected projects appear before experience in one scrollable page.
- **Code card**: Two examples, one about FSDP and one about LoRA fine-tuning.

### Typography
System font stack (`-apple-system, BlinkMacSystemFont…`) for native rendering on Apple hardware. Monospace (`SF Mono, Fira Code`) for skill tags and the code card.

### Tone
The site leads with a short introduction, then research and projects, followed by work experience.

---

## Before sharing

- [x] EGU 2026 abstract link is live: [EGU26-12821](https://meetingorganizer.copernicus.org/EGU26/EGU26-12821.html)
- [ ] Confirm the public email address. The site currently uses `nanoandres24@hotmail.com`.
- [x] Keep the two current hackathon projects; no third project for now.
- [x] Deployed on Netlify. Build command removed — generated HTML is committed; Netlify serves files directly.
- [x] Keep Writing and Learning linked while the first posts are in progress.

---

## Writing workflow (Markdown → HTML)

The **Writing** section (Musings + Learning Log) is generated from Markdown by `build.py`,
in an isolated env managed by [uv](https://docs.astral.sh/uv/).

```bash
# one-time: provision the env (downloads Python + markdown)
uv sync

# write a post: content/musings/<slug>.md  (see content/README.md for frontmatter)
uv run build.py        # → musings/<slug>.html + refreshed index + hub badge counts
```

`build.py` writes the styled HTML pages, regenerates the index listings (between the
`POSTS:START/END` markers), and updates the Writing-hub entry counts. Commit the `.md`
**and** the generated `.html`. Full guide: `content/README.md`.

Drafts and private notes live in `private/` (gitignored — never built or deployed).

### Project pages

Project detail pages live at `projects/<name>/index.html` and are **hand-maintained HTML** —
edit them directly. They share `style.css` and the site's nav/footer pattern.
`content/projects/` and the notes-injection pipeline in `build.py` are retired;
the pipeline code is kept commented out for reference.

## Roadmap

If Writing grows past ~30 posts and `build.py` starts feeling limiting, consider a static site generator such as Eleventy or Hugo using the same `style.css`.

### Learning section
Expand `learning/index.html` into a proper log. Each entry is a short note: what you read, what you built, what surprised you. Group entries by topic (e.g. "Distributed Systems", "NLP Architecture", "Scientific ML"). The learning log doubles as evidence of continuous growth — useful for hiring managers and your own reference.

### Additional future work
- **Dark/light mode toggle** — the site is currently dark-hero + light-content. A full dark mode toggle is a small JS addition and looks impressive on Apple hardware.
- **CV/PDF download** — add a "Download CV" button in the hero CTA row linking to a PDF export of your resume.
- **Google Scholar / ORCID link** — once you have more papers, link your Scholar profile from the publications section header.
- **Animations** — subtle scroll-triggered fade-in for cards (`IntersectionObserver` + a CSS class). Adds polish without breaking the clean aesthetic.
