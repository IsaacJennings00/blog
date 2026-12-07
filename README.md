# Isaac's Blog

Markdown sources and a local preview for [isaacjennings.org/blog](https://isaacjennings.org/blog), published through Sky.
The generator, layout, and editor are adapted from [Veit Heller's blog](https://github.com/hellerve/blog).

**Licensing:** this repo is the writing/preview toolchain (Unlicense). The live site software is a modified [sora-to-ki](https://github.com/Koimsurai/sora-to-ki) under AGPL-3.0; corresponding source is **[IsaacJennings00/isaacjennings.org](https://github.com/IsaacJennings00/isaacjennings.org)**. Posts and other content remain all rights reserved.

Posts are Markdown files. `publish.py` turns them into local preview HTML, an index, and an RSS feed. [blargl](blargl/) is the split-pane Markdown editor used to write and save those files.

## First-time setup

You need Python 3 and [pandoc](https://pandoc.org):

```sh
brew install pandoc
make setup
```

## Preview locally

```sh
make serve
```

- Blog: http://127.0.0.1:8000/
- Editor: http://127.0.0.1:8000/blargl/

That builds the site into `out/` and serves it. Saving from the editor writes a file to `posts/` and rebuilds.

To build the local preview without serving: `make static-build` (or `python3 publish.py` inside the virtualenv).

The generated `out/` folder is only a local preview. Do not deploy it to production.

## Writing a post

See [PUBLISHING.md](PUBLISHING.md) for the editor workflow. In short:

1. Open `/blargl/`
2. Give the post a title and write Markdown in the left pane
3. Save (the button, or ⌘S / Ctrl+S)
4. Run `make dry-run`, then `make publish`
5. Verify the post at `https://isaacjennings.org/blog/your-title`

Local preview images go in `assets/` and are referenced as `/assets/your-file.png`. For production, upload images through Sky and use the returned URL.

## Publishing to isaacjennings.org/blog

Publish new and edited posts to the live Sky database on `root@home`:

```sh
make dry-run
make publish
```

Publishing also copies Markdown to `../sky/content/posts/` and clears Nitro's ISR cache. Future-dated posts are skipped; existing posts are not deleted. See [PUBLISHING.md](PUBLISHING.md) for details.

`make build` builds Sky's frontend into `../sky/.output/`; it neither publishes posts nor deploys the frontend. The retired `blog.isaacjennings.org` subdomain redirects to the main site, so rsyncing `out/` to its old web root does not update the public blog.

## Layout of this repo

```
posts/           Markdown source, one file per post
assets/          images and files linked from posts
blargl/          the Markdown editor
publish.py       static site generator
serve.py         local preview + save-from-editor
layout.html      template for a single post
index_layout.html  template for the homepage
feed_tpl.rss     RSS template
style.css        post styles (Charter, same system as the original)
out/             generated local preview (not committed)
```

Post filenames become URLs: `posts/Going_Static.md` previews locally at `/Going_Static.html` and publishes at `https://isaacjennings.org/blog/going-static`.
