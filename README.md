# Sara Sanjabi: portfolio

Source of [sarasanjabi.site](https://sarasanjabi.site).

- `site/index.html`: the whole page, styles and scripts included
- `site/silvarite-10s.mp4`, `site/silvarite-poster.jpg`: the SILVARITE gameplay video and its cover
- `site/road-rage-poster.jpg`: the ROAD RAGE video cover; the video itself plays from Streamable
- `site/the-maze-poster.jpg`: THE MAZE video cover; the video itself plays from Streamable
- `site/parastoo-poster.jpg`, `site/tehran-2077-poster.jpg`: the Parastoo and Tehran 2077 video covers; the videos themselves play from Streamable
- `site/tattoo-shop/`: the Tattoo Shop trailer cover and gallery pictures (`-800` files are the small versions); the trailer itself plays from Streamable
- `site/lantern-poster.jpg`: The Lantern Between Worlds trailer cover; the trailer itself plays from Streamable
- `scripts/build.py`: builds the version to deploy

## Preview

```sh
python3 -m http.server --directory site
```

## Deploy

The portrait is not in this repository, and `site/index.html` shows a monogram in its place. To build the page with the portrait, save it as `portrait.png` in the repository root (git ignores it) and run:

```sh
python3 scripts/build.py
```

Upload the contents of `dist/`. Uploading `site/` directly would replace the portrait on the live site with the monogram.
