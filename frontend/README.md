# Nuxt 3 Minimal Starter

Look at the [Nuxt 3 documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Run these commands from `frontend/` using the Node.js version pinned in the
`volta` section of `package.json`.

```bash
# npm
npm ci

# pnpm
pnpm install

# yarn
yarn install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm run dev

# yarn
yarn dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm run build

# yarn
yarn build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm run preview

# yarn
yarn preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

GitHub Pages serves this project at `/website/` from `main/docs`. To generate
a local copy with the same URL prefix, run:

```bash
NUXT_APP_BASE_URL=/website/ npm run generate
```

The generated files are in `.output/public/`.
