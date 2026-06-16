# Simon Li Portfolio

This repository now contains a GitHub Pages portfolio built with Jekyll and the [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) theme.

## Local preview

If you have Ruby and Bundler set up:

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

This site uses the theme as a GitHub Pages-compatible `remote_theme`, with:

- top navigation from `_data/navigation.yml`
- two-column page layout via Minimal Mistakes `single` pages with `author_profile: true`
- repeated contact actions in the left sidebar and footer through `_config.yml`

## Customize next

- Replace the placeholder LinkedIn, GitHub, Instagram, email, and location values in `_config.yml`.
- Add your actual resume PDF at `assets/resume.pdf`.
- Expand the case studies in `ing.md`, `cqu.md`, and `mla.md`.
- Tweak the home and about page copy once you want the portfolio to sound more like you.
