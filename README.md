# FRC Notes

Obsidian vault of FRC notes, published with [Quartz 5](https://github.com/jackyzha0/quartz) to
<https://rylero.github.io/frc-notes>.

Notes live in `content/`. Everything else at the repo root is Quartz.

## Local preview

Requires **Node >= 22** (`.node-version` pins v22.16.0).

```bash
npm ci
npx quartz plugin restore
npx quartz build --serve
```

## Publishing

Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds the site and deploys it
to GitHub Pages.
