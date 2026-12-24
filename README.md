# Murphy Lab website

The public website of the Murphy Lab: https://seanmurphylab.github.io

**Status:** live. Ongoing work is in `status.md`, which is kept on the lab Mac and never uploaded.

## Goals
- Show the lab's people, projects, publications, media coverage and open positions.
- Keep it easy to update: most changes are one text file and one or two pictures.

## How to update it
| To change | Edit |
|---|---|
| Home page | `_pages/about.md` |
| People | `_data/people.yml` |
| A project page | one file per project in `_projects/` |
| Publications | `_bibliography/papers.bib` |
| Media, positions | `_pages/media.md`, `_pages/positions.md` |
| Pictures | `assets/img/` (project card pictures are 1.62 times as wide as they are high) |
| Site name, menu and settings | `_config.yml`, and `nav` at the top of each page |

Changes stay on this computer until they are uploaded ("pushed") to GitHub. An upload to the `main`
branch rebuilds the live site by itself, usually within a few minutes. If a picture looks old
afterwards, refresh with Cmd+Shift+R.

## What is in the folder
- `AGENTS.md`: rules for any AI working here.
- `README-al-folio.md`, `docs/`: the original instructions for al-folio, the free website theme this
  site is built on.
- Everything else is the site itself. Some of the theme's demo pages and posts are still in it.
