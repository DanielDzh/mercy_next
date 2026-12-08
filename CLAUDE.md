# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page landing site for the Mercy Chain charity foundation. Next.js 12.1 (pages router), React 17, plain JavaScript (no TypeScript), SCSS modules.

## Commands

```bash
npm run dev     # dev server on http://localhost:3000
npm run build   # production build
npm run start   # serve the production build
npm run lint    # next lint (eslint-config-next, core-web-vitals)
```

There is no test runner: `package.json` has no `test` script and the repo has no test files, even though `@testing-library/*` is listed in dependencies.

Both `package-lock.json` and `yarn.lock` are committed.

## Environment

`.env` is git-ignored. The only variable read by the code is `NEXT_PUBLIC_API_URL` (`services/api.js`), the base URL of an external backend. `getServerSideProps` in `containers/Home.jsx` calls it on every request, so the page fails to render without it.

## Architecture

### One page, composed of sections

`pages/index.js` only re-exports `default` and `getServerSideProps` from `containers/Home.jsx`. `Home` renders the whole site as a vertical stack of section components (`components/<Name>/index.jsx` + `<Name>.module.scss`). There are no other routes and no `pages/api`.

`getServerSideProps` fetches `GET /total` and passes `total` / `expected` to the hero (`components/Slider`) for the donation progress bar, with hard-coded fallbacks when the values are not numbers.

### Backend calls

All requests go through the static `Api` class in `services/api.js` (`Api.get`, `Api.post`), which prefixes `NEXT_PUBLIC_API_URL`. Endpoints in use:

- `GET /total` - collected and target amounts (server side)
- `POST /generate-link` - returns a redirect URL for Stripe or the crypto gateway (`components/PaymentForm/components/Form`)
- `POST /stipe/unsubscribe` - cancel a recurring donation (the `stipe` spelling is what the code calls)
- `POST /support` - contact form

### Translations

Locales are `ua` (default) and `en`, configured in `next.config.js` with `localeDetection: false`; `en` is served under `/en`. `pages/_app.js` wraps the app in react-intl's `IntlProvider` with messages from `intl/<locale>.json` (flat key-value files).

- Read strings only through `useTrans()` from `hooks/useTrans.js`: `trans("key", params)`.
- Every key must be added to both `intl/ua.json` and `intl/en.json`.
- Many values contain HTML (`<span>`, `<br>`) and are rendered with `dangerouslySetInnerHTML`.
- `intl/ru.json` is a leftover stub; `ru` is not an enabled locale.

### Fundraising projects (the most frequent change)

`utils/projects.js` exports the `projects` array. It drives the slider and both popups in `components/CurrentProjects`, and the hero's "previous projects" link jumps to the last element, so the newest project must be appended at the end.

Adding fundraising #N touches three places:

1. `public/images/projectN/` - photos
2. `utils/projects.js` - a new object; `gallery` is the two card images, `allGallery` feeds the gallery popup, and the details popup shows only its first four images
3. `intl/ua.json` and `intl/en.json` - `proj_desc_N_1..3`, `popup_details_subtitle_N`, `popup_details_text_above_photo_N`

The object fields hold translation keys, not text. An empty string in `popup_details_text_under_photo_normal` / `popup_details_text_bottom` hides that block.

### Popups driven by the URL query

The payment and unsubscribe popups are opened by the query string, not by local state: `?p=one-time`, `?p=ongoing`, `?p=unsubscribe`, with `&r=success` appended by the payment redirect. Constants live in `components/PaymentForm/index.jsx`; `hooks/useQuery.js` does shallow `router.push`, and `hooks/usePaymentPopup.js` / `hooks/useQueryHanlders.js` wrap it. Closing a popup clears the whole query.

Popups that do not need a shareable URL (project details, gallery) use `hooks/useOpenHandlers.js` with `components/common/PopupWithTitle`.

### Styling

- Global styles: `styles/main.scss` (imports `styles/global.scss`), plus Bootstrap 4 CSS and `public/css/slick.min.css`, all loaded in `pages/_app.js`.
- Component styles are SCSS modules, mostly sized in `vw` units; colors are in `styles/_colors.scss`.
- Carousels use `react-slick` with custom arrows from `components/SlickSlider`.
- Images are referenced by relative paths such as `"images/icons/x.svg"` in plain `<img>` tags, resolved from `public/`.

### Leftover template code

Several files come from the original template and are not part of the running site: `layout/index.jsx`, `containers/BlogDetails.jsx`, `SingleFeatures/`, `data/blog_posts.json`, `components/SubscriptionForm`, `styles/Home.module.css`, `public/index.html`. Some import modules that do not exist (`../Components/...`, `react-router-dom` routes). Do not use them as a reference for conventions.

## Analytics

Google Tag Manager and GA IDs are hard-coded in `pages/_document.js` and `pages/_app.js`.
