# Karuna's Laboratory Website

This is a static GitHub Pages website for Karuna's Laboratory.

The site is intentionally simple:

- `index.html` contains the page structure, text, and links.
- `site.css` contains the typography, colors, layout, and responsive styles.
- `pics/` contains the image assets used by the page.
- No build step is required. GitHub Pages can serve the site directly from the repository root.

## Where to Update Content

Open `index.html` and search for the `CONTENT:` comments.

### Lab Name, Navigation, and Logo

Search for:

```html
<!-- CONTENT: site navigation and lab identity -->
```

Update:

- Lab name
- Faculty/institution subtitle
- Navigation links
- Contact button text
- Logo image path

Logo file:

```text
pics/karuna-logo.png
```

### Homepage Hero

Search for:

```html
<!-- CONTENT: homepage hero -->
```

Update:

- Main headline
- Intro paragraph
- Hero buttons
- Publication, citation, and h-index numbers under `hero-stats`

The hero illustration is `pics/cardiovascular-hero.jpg`.

### About / Principal Investigator

Search for:

```html
<!-- CONTENT: about the PI and lab identity -->
```

Update:

- PI name
- Short biography
- Affiliations

Photo file:

```text
pics/IMG_3795.jpg
```

### Research Pillars

Search for:

```html
<!-- CONTENT: research pillars -->
```

Update the four research directions:

- Clinical research
- Basic research
- Collaboration
- Technology

The Research Atlas and its caption are in this section. The featured atlas is
`pics/research-atlas.png`. A link to `pics/karuna-lab-map.png` keeps the detailed
atlas available.

### Publications and Profile Links

Search for:

```html
<!-- CONTENT: publications and profile links -->
```

Update:

- Publication metrics and the Google Scholar check date
- Selected publications and DOI links
- Google Scholar link
- ResearchGate link
- ORCID link

Current profile links:

```text
Google Scholar: https://scholar.google.com/citations?user=GNqb7rYAAAAJ&hl=en
ResearchGate: https://www.researchgate.net/profile/Narainrit-Karuna
ORCID: https://orcid.org/0000-0002-4050-7469
```

When refreshing Google Scholar metrics, update both `hero-stats` and
`metric-grid` in `index.html`.

### Research Projects

Search for:

```html
<!-- CONTENT: research projects -->
```

Each project is an `<article class="project-card">`.

To add a project, copy one existing project card and update:

- Title
- Description
- Status

Add the `completed` class to the status for published projects.

### Speaking and Presentations

Search for:

```html
<!-- CONTENT: selected speaking entries -->
```

Each talk is an `<article class="talk">`.

Add newest talks at the top.

### Contact

Search for:

```html
<!-- CONTENT: contact and collaboration -->
```

Update:

- Email
- Department
- Faculty
- Address
- Collaboration message

## Image Files

Current image assets:

```text
pics/karuna-logo.png       Lab logo
pics/karuna-lab-map.png    Translational research atlas
pics/research-atlas.png    Research Atlas overview
pics/IMG_3795.jpg          PI photo
pics/cardiateam.jpg        CARDIATEAM collaborators
pics/cardiovascular-hero.jpg  Generated cardiovascular illustration
```

The cardiovascular hero was generated with the built-in ImageGen tool as an
editorial illustration. Generation prompt:

> Use case: stylized-concept. Asset: panoramic homepage hero for an academic cardiovascular research laboratory. Create a premium editorial scientific visualization of a single recognizable human heart formed by fine icy-teal microvascular branches, with warm muted vermilion vessels and wisps of microstructure. Anatomically inspired, translucent and tactile, like a high-resolution microscopy visualization. One clean focal subject, occupying the right half with center at 71% width, largely contained vertically, generous breathing room at the right edge. Left 47% is a nearly uniform deep ink-teal field (#0b2322) for white text added separately in HTML. Dark matte teal background overall, with crisp luminous structure and quietly sophisticated contrast. Ultra-wide 2.4:1 composition. No people, words, labels, charts, grids, floating balls, watermarks, or logos.

## Local Preview

Open `index.html` directly in a browser.

For GitHub Pages, push changes to the repository and the site will update after GitHub rebuilds Pages.
