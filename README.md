# Four Friends: December 4 Bridge Review

This is a complete, independent Zensical website. It does not need another website or repository.

## Open and preview

1. Extract the ZIP into a new folder, for example `December_04_Bridge_Review`.
2. Open that folder in VS Code. `zensical.toml`, `pyproject.toml` and `docs` should be directly inside it.
3. In that folder's terminal, run:

```console
uv run zensical serve
```

4. Open the local address printed in the terminal, normally `http://127.0.0.1:8000/`.

To generate the static website:

```console
uv run zensical build --clean
```

The output is `site/`. Internet access is needed for the first dependency installation and for BBO HandViewer. If Zensical is already installed, `zensical serve` and `zensical build --clean` work directly. Python/pip users can install `requirements.txt` in a virtual environment instead.

## Pages

- `docs/index.md`: welcome page, general session account and links to the two partnerships.
- `docs/bob-and-georgena.md`: five practice priorities and positive examples.
- `docs/pat-and-al.md`: four practice lessons.
- `docs/imps-review.md`: both sides' points and IMPs on every board, highlighted contrasts, and short decision notes.
- `docs/imps-explained.md`: the explanation moved to a dedicated page.
- `docs/all-boards.md`: complete board index, annotated HandViewer links and LIN downloads.
- `docs/boards/`: sixteen detailed board pages.
- `docs/downloads/`: sixteen annotated original LIN records.

All HandViewer anchors explicitly use `target="_blank"` with `rel="noopener noreferrer"`. Recorded auctions and play are kept distinct from suggested alternatives. The score table shows both directions; Board 1 identifies GiB instead of Al.

## Publish on GitHub Pages

Create a new GitHub repository and commit this folder's contents, including `.github/workflows/docs.yml`. In GitHub, select **Settings → Pages → Source → GitHub Actions**. A push to `main` or `master` triggers the included build-and-publish workflow. These files have not been pushed or published for you.

Once the final public URL is known, you may add `site_url` under `[project]` in `zensical.toml`. It is omitted rather than filled with a fictional URL. Instant navigation is not enabled, so that setting is not needed to read or preview the site.

## Validation and limits

The configuration parses as TOML. Every navigation target and relative content link was checked, including score-page fragments. All 16 deal records, auctions, plays and LIN downloads were retained; the four-friends totals were checked separately from the full session. Every generated HandViewer link was checked for its new-tab attribute.

A local Zensical build could not run in the preparation environment: Zensical was not installed, and PyPI DNS/network access was unavailable. Run the preview command above to perform the first actual Zensical build on your computer. Browser rendering in the live BBO viewer was not independently tested. No double-dummy solver was used.

References: [Zensical configuration](https://zensical.org/docs/setup/basics/), [navigation](https://zensical.org/docs/setup/navigation/), and [GitHub Pages publishing](https://zensical.org/docs/publish-your-site/).
