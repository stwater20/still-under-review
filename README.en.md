# Still Under Review… ⏳

[繁體中文](README.md) · **English**

> For everyone who logs into the submission system every day, only to see the same three words.

A little site about waiting for peer review. Press a button and refresh that status line that never changes. It collects the very real agony of waiting after submission, explains why there's still no news, and turns the endless wait into a joke you can share.

It's the "waiting" chapter of the series: wait here, then head to [the acceptance edition](https://we-are-pleased-to-inform-you.sectools.tw) or [the rejection edition](https://we-regret-to-inform-you.sectools.tw). Still writing? There's [the writer's-block edition](https://cant-write-my-paper.sectools.tw) too.

🔗 **Live site:** <https://stwater20.github.io/still-under-review/>

<br>

## What's inside

- **Waiting generator** — one click serves a submission-limbo monologue with a bit of commentary, plus a progress bar forever stuck at 68%.
- **Why there's still no news** — the real reasons peer review takes so long, plus reassurance: silence usually isn't a verdict.
- **One-tap sharing** — X, Facebook, LINE, Threads, copy link, plus native sharing on mobile.
- **Save as image** — turn the current line into an image as proof you waited another day.
- **Light / dark theme** — toggle in the top-right; your choice is remembered.
- **No build step** — a single HTML file plus two data files. Just open it.

<br>

## Run it locally

Open `index.html` in your browser. No server required.

<br>

## Contributing waiting lines

Add your own submission-limbo monologue. All the content lives in standalone data files, so **you never have to touch `index.html`**:

| File | Contents |
| --- | --- |
| `quotes.js` | Waiting lines |
| `reasons.js` | Why there's still no news (with reassurance) |

The flow is simple: **fork → edit `quotes.js` → open a pull request**. See [CONTRIBUTING.en.md](CONTRIBUTING.en.md).

> Every contribution goes through a pull request — nobody pushes to `main` directly, so each line gets a second pair of eyes before it's merged.

<br>

## Project structure

| File | Description |
| --- | --- |
| `index.html` | The page, with all styles and interactions |
| `quotes.js` | Waiting-line data |
| `reasons.js` | "Why there's still no news" data |
| `CONTRIBUTING.md` | Contribution guide |
| `PULL_REQUEST_TEMPLATE.md` | Pull request template |

<br>

## Deploy to GitHub Pages

Go to **Settings → Pages**, set Source to "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, then save.

<br>

## Disclaimer

The lines are original riffs on everyday grad-student life, meant purely for catharsis and encouragement. Slow peer review is normal, and silence usually just means "still in the pipeline." If it's past the journal's stated timeline, a polite status enquiry is fair — until then, close the portal and start the next paper. The outcome isn't in your hands, but the next manuscript is.

<br>

## More tools

Looking for more handy tools? → <https://sectools.tw/tools>

---

<sub>Made for everyone still refreshing the submission portal. ⏳</sub>
