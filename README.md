# Kyle Mogan Portfolio Website

Source repository for **Kyle Mogan's** personal portfolio and CV website, built with [Jekyll](https://jekyllrb.com/) (based on the [al-folio](https://github.com/alshedivat/al-folio) theme) and deployed to GitHub Pages.

- **Live URL:** https://kmogs17.github.io

## Site Structure

| Path                                | Description                                                    |
| ----------------------------------- | -------------------------------------------------------------- |
| `_config.yml`                       | Global Jekyll site settings, plugins, and theme configuration. |
| `_pages/about.md`                   | Home / About page (`/`).                                       |
| `_pages/projects.md`                | Projects index (`/projects/`).                                 |
| `_pages/cv.md`                      | Curriculum Vitae page (`/cv/`), rendered from `resume.json`.   |
| `_pages/news.md`                    | Announcements archive (`/news/`).                              |
| `_pages/404.md`                     | Custom 404 redirect page.                                      |
| `_projects/`                        | Project detail pages (professional and personal).              |
| `_news/`                            | News and announcement entries shown on the home page.          |
| `_data/`                            | Structured site data (`socials.yml`, fallback `cv.yml`).       |
| `_layouts/`, `_includes/`, `_sass/` | Jekyll templates and styles.                                   |
| `assets/`                           | Images, fonts, PDF resume, CSS, JS, and `json/resume.json`.    |

## Local Development

### Prerequisites

- Ruby `3.3` and Bundler (`bundle install`)
- Node.js and npm (`npm install`) for Prettier formatting checks
- ImageMagick (optional, used in CI to generate responsive WebP images)

### Serve locally

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

### Build for production

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

Output is written to `_site/`.

### Formatting

CI runs Prettier on pushes and pull requests to `main`:

```bash
npm install
npx prettier . --check
```

To auto-format:

```bash
npx prettier . --write
```

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds the site with Jekyll, runs PurgeCSS, and deploys `_site/` to GitHub Pages.

## License

This site is based on the [al-folio](https://github.com/alshedivat/al-folio) theme, licensed under the [MIT License](LICENSE).
