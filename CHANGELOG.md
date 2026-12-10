# Changelog

Release notes for every version are on the [Releases page](https://github.com/fastari/plainleaf/releases),
generated from the merged pull requests. This file keeps the highlights. Versions follow
[semantic versioning](https://semver.org).

## [1.1.0] - 2026-12-10

- Tables have a default style, so every Table block looks the same with no styling in the
  post: a brand-colour border around the table and between cells, a surface-colour header
  row, body rows alternating the background colour and a lighter surface tint, the display
  font, roomier cells and a light shadow. Wide tables scroll sideways on phones. Applies in
  the block editor too; the Stripes style and per-table colours still work.

## [1.0.0] - 2026-11-08

First public release.

- Neutral default style, five color palettes (Nautical, Sand, Plum, Harbor, Stone) and a
  dark palette (Night), all WCAG AA.
- Five font pairings (Plain, Editorial, Warm, Modern, Clean), bundled, no external requests.
- Logo, compact phone logo, author photo, newsletter, social links, footer credit and RSS
  switch in Appearance > Theme settings; all visible text in Appearance > Site text.
- Home hero image or video (right half or whole band, with a pause button and reduced-motion
  support) in Theme settings, plus an empty decorative layer you can style with Additional CSS.
- About page starter pattern; pages open inside their template in the editor.
- Newsletter signup for any tool, listen and share buttons, topic pages and filter,
  related posts, Start here, `/llms.txt`.
- Automatic updates from public GitHub releases, no token. Releases are cut automatically
  when theme changes are merged.
- Claude Code skills: rebrand, add-feature, publish-from-notion, release,
  theme-security-review.
- PHPCS (WordPress security sniffs) and Semgrep on every pull request and weekly;
  Dependabot for the tooling; CI actions pinned to exact commits.

### Security

- `/llms.txt` is sent with `X-Content-Type-Options: nosniff`.
