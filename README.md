# CitizenPrep — published site

Practice for the US citizenship civics test: all 128 questions
of the 2025 bank, playable on a phone.

**Live:** https://samcaetano263.github.io/citizenprep-site/

## How this is served

GitHub Pages serves the **`gh-pages`** branch, which holds
`index.html` at its root. That branch is the deployed site;
this one is just the readme.

`index.html` is one self-contained page — no framework, no
build step, no tracking, no accounts, no server. Everything a
user enters stays in their own browser's local storage.

## Updating it

The app is generated output. Edit it in the private
`CitizenPrep` repo, run `python3 web/build.py`, then copy
`web/standalone/index.html` onto the root of `gh-pages` here
and push. Pages redeploys on its own within a minute.

An Actions workflow was tried first and removed: enabling Pages
from a workflow needs admin rights the build token does not
have, so it failed every run. Pushing `gh-pages` enabled Pages
by itself.
