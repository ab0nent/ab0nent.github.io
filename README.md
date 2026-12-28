# developer.org.ua

The source of the personal site at **<https://developer.org.ua>**: Oleksandr Demchenko, Senior Full-Stack Engineer. It is published with GitHub Pages from this repository.

## What is here

| File         | Purpose                                                      |
| ------------ | ------------------------------------------------------------ |
| `index.html` | The home page: one self-contained page with its own styles and scripts. |
| `grove.svg`  | Image for the [Grove](https://github.com/ab0nent/grove) section. |
| `grove-walkthrough.mp4` | Narrated Grove tour with built-in captions, opened from the Grove image. |
| `quiz-tutor/` | Privacy policy and support pages of the Quiz Tutor iPhone app. Copied from `docs/` in its own repository: edit them there. |
| `candlemark/` | Page, download and update feed of the Candlemark Mac app. `make release` in its own repository writes `Candlemark.dmg`, `appcast.xml` and `updates/`: don't edit those here. |
| `CNAME`      | Tells GitHub Pages to serve the site on `developer.org.ua`.  |

There is no build step and no dependencies.

## Edit and preview

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

Push to the default branch. GitHub Pages publishes it within a minute or two.

## Custom domain

Don't delete or edit `CNAME`: it is what keeps the site on `developer.org.ua`. The domain's DNS must point at GitHub Pages, and the repository's Pages settings must show the same custom domain.
