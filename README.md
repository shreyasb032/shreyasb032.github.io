# shreyasb032.github.io

Source for [shreyasb032.github.io](https://shreyasb032.github.io), the personal website of Shreyas Bhat. It is a Jekyll site hosted on GitHub Pages.

## Where things live

- `_pages/`: the home page (`about.md`), CV and list pages
- `_publications/`, `_talks/`, `_projects/`: one Markdown file per entry
- `files/`: PDFs of papers and slides
- `images/`: photos, figures and logos
- `_config.yml`: site settings and sidebar profile
- `_data/navigation.yml`: links in the top menu

To add a publication or talk, copy an existing file in `_publications/` or `_talks/`, edit the fields at the top, and put any PDFs in `files/`. The entry then appears on its list page and the CV.

## Preview locally

With Ruby and Bundler installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. Restart the server after changing `_config.yml`.

## Credits

Built from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, a fork of [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) by Michael Rose. See `LICENSE`.
