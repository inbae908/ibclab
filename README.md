# IBC Lab website

Informatics in the Built Environment and Construction, University of Florida

Visit **[inbae908.github.io/ibclab](https://inbae908.github.io/ibclab)**

Built with [Lab Website Template](https://greene-lab.gitbook.io/lab-website-template-docs) by the Greene Lab (BSD 3-Clause).

## Publish for the first time

1. Put these files in a new public GitHub repository, on the `main` branch. Include the hidden `.github` folder.
2. Open the **Actions** tab and run **first-time-setup** (Run workflow).
3. Open **Settings > Pages**. Under "Deploy from a branch", choose `gh-pages` and `/ (root)`, then save.
4. Wait a few minutes. The site address appears at the top of this file.

After that, every change to `main` updates the site.

## Common edits

| To change | Edit |
| --- | --- |
| Lab name, tagline, email, profile links | `_config.yaml` |
| Papers | `_data/sources.yaml` (add the DOI; GitHub fills in the rest) |
| People | one file per person in `_members/` |
| News | one file per post in `_posts/`, named `YYYY-MM-DD-title.md` |
| Research themes | `research/index.md`, and the short list in `index.md` |
| Colors and fonts | `_styles/-theme.scss` |
| Other styling | `_styles/zz-lab.scss` |

`_data/citations.yaml` is generated. Do not edit it by hand.

Roles for people: `principal-investigator`, `postdoc`, `phd`, `undergrad`, `programmer`. Add `group: alum` for former members.

## Changes from the original template

- Papers live on a separate Publications page, and Research describes the themes. `_layouts/member.html` points to Publications to match.
- `big-header: false` in `_config.yaml` turns off the tall homepage header (`_includes/header.html`).
- Lab styling is in `_styles/zz-lab.scss`.
