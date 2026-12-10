# Emmanuel Adepoju — AI Video Portfolio

A single-page portfolio site for AI video work: advertisements, UGC, product
commercials, explainers, avatar video, 3D animation and short-form editing.
78 finished films, each with its own project page.

## Running it

It is one static page. Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

## Deploying to GitHub Pages

Push to `main`, then in **Settings → Pages** set the source to `main` / `/ (root)`.
`.nojekyll` is included so the `media/`, `posters/` and `stills/` folders are served as-is.

## Layout

    index.html        the whole site: markup, styles and script
    photo.jpg         portrait used in the About section
    photo-sq.jpg      square crop used in the hero
    media/            78 project videos (H.264, long side 720px)
    posters/          one poster frame per video
    stills/           three stills per project, used on project pages

## Editing

Everything editable lives at the top of the `<script>` block in `index.html`:

- `RESUME_URL` — paste a public link to the CV PDF. Until it is set, the
  CV buttons show a reminder instead of a broken download.
- `CASES` — one entry per project: title, format, niche, runtime, the brief,
  the creative concept, the production steps, the result figures and bullets.

Every value written as `[like this]` is a placeholder waiting for a real
number, name or quote. Replace them or delete them; do not ship them.

## Still to fill in

- Result figures in the project pages (`[+XX%]`, `[3.4x]` and similar)
- Two of the three testimonial cards (the third is a real client video)
- `RESUME_URL`
- Social links for LinkedIn, Instagram, TikTok and Fiverr

## Colours

Ink green and antique gold, with a red gradient wash over the background.
Light and dark themes are both defined as CSS custom properties at the top of
`index.html`; the toggle in the navigation remembers the choice.

## Note on the spec piece

The outdoor apparel concept film is self-initiated spec work. It is not
commissioned by, affiliated with or endorsed by any brand, and is labelled that
way on the site. Keep that label if the piece stays in the portfolio.
