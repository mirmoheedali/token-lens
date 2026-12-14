# Token Lens

Paste any text and see how a language model reads it: split into tokens, with live counts for tokens, words, characters and characters per token.

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Run locally

Open `index.html` in your browser.

## Publish on GitHub

```bash
git init
git add .
git commit -m "Add Token Lens"
git branch -M main
git remote add origin https://github.com/<your-username>/token-lens.git
git push -u origin main
```

Then on GitHub go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Your site will be live at `https://<your-username>.github.io/token-lens/`.

## Note

The tokenizer is a simple approximation for learning. Real models use byte-pair encoding, so exact counts differ.

## Ideas to extend

- Add a real tokenizer library for exact counts
- Add a cost estimator per model
- Add a context-window progress bar
