# Auto Parts Store

A practice online store for car parts. Shoppers can search and filter parts, fill a cart and check out with a fake payment.

Built with React, TypeScript, Redux Toolkit, React Router, Less, Tailwind CSS and React Testing Library.

The product images are 3D renders made for this project. They show the type and size of each part, not the real packaging of a brand.

## Run it

You need Node.js 22.22.2 or newer in version 22, or 24.15 or newer.

```sh
npm install
npm run dev
```

At checkout, use the test card `4242 4242 4242 4242`, any future date and any 3 digits. The form refuses other card numbers, and card details are never sent or saved.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Starts the app for development |
| `npm test` | Runs the tests and watches for changes |
| `npm run test:run` | Runs the tests once |
| `npm run lint` | Checks for common mistakes |
| `npm run typecheck` | Checks the TypeScript types |
| `npm run build` | Checks the types and builds the app into `dist` |
| `npm run preview` | Opens the built app |

## Main decisions

| Decision | Why |
|---|---|
| Filters are stored only in the URL | Refresh, the Back button and shared links all work, and there is no second copy to keep in step |
| The cart stores only part ids and quantities | Names and prices always come from the parts list, so an old cart never shows an old price |
| A listener middleware saves the cart | Reducers stay pure, and saved data is checked before it is used |
| RTK Query loads the parts through Axios | Loading, errors and caching are handled in one place, and all pages share one request |
| Context holds the theme, Redux holds the cart | The theme is one simple value that rarely changes. The cart has rules and many updates |
| Form errors are calculated, not stored | An error disappears as soon as the field is correct |
| Tailwind is used only in `features/checkout` | The rest of the store uses Less. Tailwind's global reset is left out, so it cannot change other pages |
| Checkout and order pages load on demand | Most visitors never open them |

## Design system

All pages share the same rules, so they look like one store:

| What | Where |
|---|---|
| Colors, shadows and fonts, as CSS variables | `src/styles/theme.less` |
| Sizes, breakpoints, panels, buttons and inputs, as Less variables and mixins | `src/styles/mixins.less` |
| Heading and text sizes | `src/styles/global.less` |
| Tailwind names for the same colors | `src/features/checkout/checkout.css` |

- **Fonts:** Archivo for headings and Figtree for text. Both are installed with npm, so no request goes to another website.
- **Icons:** Lucide. **Emojis:** only as decoration, and hidden from screen readers.
- **Images:** two sizes for each part. The browser picks the right one with `srcset`, and a simple drawing appears if an image cannot load.

## Folders

| Folder | What is inside |
|---|---|
| `src/app` | The Redux store, typed hooks and the Axios connection |
| `src/components` | Shared pieces, such as buttons, the data grid and the error boundary |
| `src/features` | Parts, cart, checkout, order and theme |
| `src/pages` | One folder for each page |
| `src/styles` | Less variables, mixins, themes and global styles |
| `src/test` | Test setup, the fake API and helpers |
| `public/data` | The parts list |

## Put it online

Run `npm run build` and upload the `dist` folder to a static host. The host must send every unknown address to `index.html`, because React Router handles the pages. `public/_redirects` does this on Netlify.

If the store is not at the root of the site, set the folder while building, for example `npm run build -- --base=/auto-parts-store/`.

## Known limits

- The data is a sample, and the prices are not real.
- An order disappears after a refresh, because there is no backend.
