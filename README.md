# otto docs

Source for the otto documentation site at **[docs.otto.haus](https://docs.otto.haus)**,
built with [Mintlify](https://mintlify.com).

The product lives at **[otto-haus/otto](https://github.com/otto-haus/otto)** — this repo is
just the docs site.

## Edit

Pages are MDX; site config is [`docs.json`](docs.json). Edit a page, open a PR. Pushing to
`main` auto-deploys to docs.otto.haus via the Mintlify GitHub app.

## Preview locally

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) and run it where `docs.json` lives:

```sh
npm i -g mint
mint dev
```

Preview at `http://localhost:3000`.

## Troubleshooting

- Dev server won't start: `mint update` to get the latest CLI.
- A page 404s: make sure you're in a folder with a valid `docs.json`.
