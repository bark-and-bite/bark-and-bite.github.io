# Bark & Bite

https://bark-and-bite.github.io

Marketing site for hand-tooled leather, built with [Zola](https://www.getzola.org) 0.23 and Bootstrap 6.

    zola serve     # preview at http://127.0.0.1:1111
    zola build     # write the site to public/

| What | Where |
| --- | --- |
| Email address, site address, home page groups | `zola.toml` |
| A piece: name, price, features, text | `content/wares/<piece>.md` |
| Photos | `static/photos/<piece>.webp` |
| Home page text | `templates/index.html` |
| Commission section (on every page) | `templates/base.html` |
| Colors, type, layout | `sass/site.sass` |

To add a piece, copy a file in `content/wares/` and add a photo with the same name:
`content/wares/coin-purse.md` uses `static/photos/coin-purse.webp` (3:4 or 4:3 works best).
`coin-purse-detail.webp` is an optional close-up. Use lower case names with `-` for spaces.
`weight` in the `.md` file sets the order. Uncropped photos are in `static/photos/originals/`.

`static/vendor/bootstrap.min.css` is Bootstrap 6.0.0-alpha.2, a pre-release.
Fonts are Grenze and Grenze Gotisch, under the SIL Open Font License.

Stone and leather are graded from Poly Haven scans `stone_brick_wall_001` and `leather_red_02` (CC0, polyhaven.com).
