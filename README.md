# What's in my bag — Nalini Jain (portfolio site)

A standalone static portfolio site: plain HTML, CSS and JavaScript, no build step, no framework, no external dependencies except the Google Fonts stylesheet.

Rebuilt from the Claude artifact "Site preview with motion — Nalini's bag"
(https://claude.ai/artifacts/WSwLW8Hht8ZPUctYwkSWio). The artifact's own source was
downloaded and kept at `../portfolio-source/artifact_source.html` so the two can be compared.

## Files

    index.html      the whole site: markup, CSS and JS inline, as the artifact had it
    img/            163 images: her portrait, the WhatsApp proof screenshot, 30 photos,
                    one cover per project (44) and 87 deck pages
    README.md

Nothing else is needed. Total size about 59 MB, almost all of it the deck images.

## Run it locally

    cd portfolio
    python3 -m http.server 8000
    # open http://localhost:8000

Opening `index.html` straight from the file system also works.

## Deploy to GitHub Pages

The site is laid out for a user site, so the URLs are root-relative and need no changes:

1. Create a repository named `nalinijain2028-cloud.github.io` under the GitHub account `nalinijain2028-cloud`.
2. Push the contents of this folder (`index.html`, `img/`, `README.md`) to `main`, at the repo root.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. It appears at https://nalinijain2028-cloud.github.io/ in a minute or two.

Any static host works the same way (Netlify drop, Cloudflare Pages, Vercel). No `.nojekyll` is needed
because no file or folder starts with an underscore.

## What the site is

- **The bag** (`#bag`): the landing. Legs in pink heels walk in, drop a handbag; the bag opens and spills three things: the polaroid ("get to know me"), the ruled notepad CV ("my experience") and the pink folder ("the projects"). Replay and sound controls sit in the header.
- **Get to know me** (`#about`): portrait, bio, a quote, a scrolling photo strip of side quests, and a "four chapters, four spikes" chart of the journey.
- **Experience** (`#experience`): nine roles, each with photo strips and LinkedIn praise cards.
- **Projects** (`#projects`): eight folders by category, 44 projects, a cover grid per folder, and a viewer that shows the deck pages beside the write-up. Full-text search across every project.
- **Let's talk** (`#contact`): her school email and LinkedIn.

Routes are hash-based: `#bag`, `#about`, `#experience`, `#projects`, `#contact`,
`#f-<folder>` for a folder and `#p-<project>` for a project.

## What changed from the artifact

Everything visual is the artifact's own markup, CSS and JS. These are the only differences:

1. **Claude's frame runtime removed.** The artifact ships wrapped in Claude's preview harness (a preamble script and a document-writer). That wrapper is gone; the site is the plain document underneath it.
2. **Images local.** They were served from Claude's artifact CDN with a token in the path. All 163 are now in `img/` with the same filenames the code already used, so nothing in the code had to change.
3. **Head tidy-up.** A normal `description`, Open Graph title/description and a small bag favicon replace the Claude-specific search meta tag.
4. **One line of copy made accurate.** The projects intro said "any cover to read every page"; each project currently carries 1 to 4 deck pages, so it now says "flip through the deck".
5. **A note where only a cover exists.** "Is Rental Fashion a New Shiny Distraction?" has no deck pages yet, so its viewer says the full deck is available on request instead of silently showing a single image.
6. **Phone fixes.** All five nav pills fit on one line down to 320 px (they clipped "Projects" before); folders are two per row under 520 px so the paper labels keep their text inside the paper; and `html{overflow-x:clip}` stops the moving photo strips from widening the layout, which had been making phones render the whole site about 17% smaller.

## Known gaps

- **Deck pages are partial.** 88 images across 44 projects: 1 to 4 pages each, not the full decks. Rental Fashion has a cover only. Adding the rest means exporting page images and appending `<id>-p<n>.jpg` files plus the count in `PARTS`.
- **"Read by 20,000+"** appears as a headline credential in the bag, the CV note and the experience. In December she said that figure was really impressions, and a resume reviewer called it a vanity metric. Worth a look before this goes out.
- **"Nazaria"** (the Creative Direction project) is the only place that spelling appears; her society is Nazaakat. Confirm it is the production's real name.
- **Sound** is generated in the browser with the Web Audio API, so there are no audio files to host.
- **Fonts** load from Google Fonts (Bodoni Moda, Jost, Pinyon Script). Offline the site falls back to system serif and sans and looks noticeably plainer; self-hosting the three families would fix that.
- **No analytics, no contact form.** Email and LinkedIn links only.
