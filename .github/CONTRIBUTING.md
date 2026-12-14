# Contributing

Thanks for helping improve the site. This repository is the GitHub Pages mirror
of the profile repository `RamezHany/RamezHany`.

## What to change where

- `README.md`, `google45b6d27c6a3e46fa.html` and everything under `assets/` are
  synced in both directions. Edit them in `RamezHany/RamezHany` so the change is
  not overwritten by the next sync.
- Site-only files (`_config.yml`, `_includes/`, `_data/`, `faq.html`,
  `404.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `og-image.png`,
  `favicon.ico`, `LICENSE`, and the files under `.github/`) belong in this
  repository. The sync workflows never delete them.
- Keep the Sponsor and Star buttons in `README.md` and keep
  `.github/FUNDING.yml` (`github: RamezHany`) intact.

## License

This repository is licensed under the MIT License (see `LICENSE`). The profile
repository does not yet contain a license file; its hygiene plan proposes MIT
for code, so this mirror uses MIT. If the profile repository adopts different
terms, update both repositories together.

## Before opening a pull request

1. Fork or branch from `main`, then make a focused change.
2. Do not add `rsync --delete` to either sync workflow; site-only assets must
   survive a sync in both directions.
3. Use full `https://ramezhany.github.io/...` URLs for canonical links, Open
   Graph tags, sitemap entries and JSON-LD.
4. Validate any JSON-LD you add (`JSON.parse`) and check that visible FAQ text
   matches `FAQPage` markup.
5. Confirm the Pages build succeeds and the changed URL returns HTTP 200.

## Reporting issues

Use the repository's issue template and include Problem, Evidence, Impact,
Proposed fix and Acceptance criteria. Third-party tool links are not needed.
