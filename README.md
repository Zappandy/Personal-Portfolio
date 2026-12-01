# Personal Portfolio — Andres Gonzalez

Repository: [Zappandy/Personal-Portfolio](https://github.com/Zappandy/Personal-Portfolio)

---

## Running locally

No build step. Pure HTML/CSS/JS.

```bash
# From the repo root
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

---

## Project structure

```
.
├── index.html          # Portfolio landing page, research, projects, and experience
├── style.css           # Shared styles for the portfolio and writing pages
├── writing/            # Writing section hub
├── musings/            # Musings index
├── learning/
│   └── index.html      # Learning log index
├── content/            # Markdown sources for writing and project notes
├── assets/             # Project images
└── build.py            # Generates writing pages from Markdown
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
- [ ] Choose a host and public URL before publishing. No deployment URL is set yet; a Netlify config is present in the repository.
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
`POSTS:START/END` markers), and updates the Writing-hub entry counts ("3 entries" /
"Coming soon"). Commit the `.md` **and** the generated `.html`. Full guide: `content/README.md`.

Drafts and private notes live in `private/` (gitignored — never built or deployed).

**Suggested first posts:**
- Practical SLURM tips from working on HPC
- A technical explainer on FSDP vs DDP (you've run both at scale)
- A write-up on the climate LLM paper

## Roadmap

If Writing grows past ~30 posts and `build.py` starts feeling limiting, consider a static site generator such as Eleventy or Hugo using the same `style.css`.

### Learning section
Expand `learning/index.html` into a proper log. Each entry is a short note: what you read, what you built, what surprised you. Group entries by topic (e.g. "Distributed Systems", "NLP Architecture", "Scientific ML"). The learning log doubles as evidence of continuous growth — useful for hiring managers and your own reference.

### Project / hackathon evidence images
Each project card should open a detail view (or link to a dedicated page) with:
- A screenshot or diagram of what you built
- A short "what I did / what I learned" paragraph
- Links to the repo, a demo (if any), and any write-up

To add images: create a `projects/` directory, add a subfolder per project with an `index.html` and image assets. Make the project card's entire surface area a link (`<a>` wrapping the card) pointing to that page. The detail page inherits `style.css` and the nav/footer pattern.

**For the Preply hackathon**, a screenshot of the agent routing flow or API response would work well. **For the HuggingFace hackathon**, a diagram of the inventory agent pipeline or a demo GIF.

### Additional future work
- **Dark/light mode toggle** — the site is currently dark-hero + light-content. A full dark mode toggle is a small JS addition and looks impressive on Apple hardware.
- **CV/PDF download** — add a "Download CV" button in the hero CTA row linking to a PDF export of your resume.
- **Google Scholar / ORCID link** — once you have more papers, link your Scholar profile from the publications section header.
- **Animations** — subtle scroll-triggered fade-in for cards (`IntersectionObserver` + a CSS class). Adds polish without breaking the clean aesthetic.
