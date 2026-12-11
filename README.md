# ember-EMBER_DROP_CLASSIC_FEATURES-demo-app-blueprint

An [`@ember/app-blueprint`](https://github.com/ember-cli/ember-app-blueprint) Vite app with the `UNSTABLE_EMBER_DROP_CLASSIC_FEATURES` build flag on.

```bash
pnpm install
pnpm start
```

The page shows "classic features dropped". To see "classic features present", remove the `define` entry and restart.

## How the flag is set

`vite.config.mjs`:

```js
define: {
  'import.meta.env.UNSTABLE_EMBER_DROP_CLASSIC_FEATURES': 'true',
},
```

The `envPrefix` setup from the ember.nvp demo also works here.

## Changes from the generated app

- `app/services/store.js` uses `useRecommendedStore` from `@warp-drive/core`. The generated `useLegacyStore` from `@warp-drive/legacy` calls `computed` when it loads, so the app does not start with the flag.
- `app/flag-probe.js` checks whether `computed` from `@ember/object` is `undefined`. The application template shows the result in `#flag-state`.
- The renamed flag is not in a published `ember-source` yet. `ember-source.tgz` is packed from ember.js `main` at 14dd9dd6b0, and a `pnpm.overrides` entry in `package.json` installs it.

Generated with `npx ember-cli@7.4.0 new vite-app -b @ember/app-blueprint@7.4.1 --pnpm`.

---

# vite-app

This README outlines the details of collaborating on this Ember application.
A short introduction of this app could easily go here.

## Prerequisites

You will need the following things properly installed on your computer.

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/)
- [pnpm](https://pnpm.io/)
- [Google Chrome](https://google.com/chrome/)

## Installation

- `git clone <repository-url>` this repository
- `cd vite-app`
- `pnpm install`

## Running / Development

- `pnpm start`
- Visit your app at [http://localhost:4200](http://localhost:4200).
- Visit your tests at [http://localhost:4200/tests](http://localhost:4200/tests).

### Code Generators

Make use of the many generators for code, try `pnpm ember help generate` for more details

### Running Tests

- `pnpm test`

### Linting

- `pnpm lint`
- `pnpm lint:fix`

### Building

- `pnpm vite build --mode development` (development)
- `pnpm build` (production)

### Deploying

Specify what it takes to deploy your app.

## Further Reading / Useful Links

- [ember.js](https://emberjs.com/)
- [Vite](https://vite.dev)
- Development Browser Extensions
  - [ember inspector for chrome](https://chrome.google.com/webstore/detail/ember-inspector/bmdblncegkenkacieihfhpjfppoconhi)
  - [ember inspector for firefox](https://addons.mozilla.org/en-US/firefox/addon/ember-inspector/)
