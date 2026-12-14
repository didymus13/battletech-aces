# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

## Publish the compiled SPA to Cloudflare's CDN

Use **Workers Builds** to connect this GitHub repository to a Cloudflare Worker. The Worker serves the complete static site on Cloudflare's network: the generated JavaScript and CSS bundles, `index.html`, and other assets. This is website hosting, not publishing the JavaScript as a standalone package.

### Configure the Worker project

In the Cloudflare dashboard, start **Workers & Pages** > **Create application** > **Connect to Git**, authorize GitHub if prompted, and select `didymus13/battletech-aces`. On the **Set up your application** form, use:

| Form field | Value |
| --- | --- |
| Build command | `npm run build` |
| Production branch | `main` (select this in the Git/branch step if prompted; it is the production branch for this project) |
| Enable Preview builds | Optional. Enable for preview deployments from non-production branches; it does not control production deploys. |
| Protect with Cloudflare Access | Leave disabled for a publicly accessible site. |
| Advanced settings: root directory | `/` (repository root), if shown |
| Advanced settings: deploy command | Keep the default `npx wrangler deploy`. |
| Create new token | Leave selected; Cloudflare creates the build/deploy token automatically. |
| Build variables / Variable value | None are needed for this app; do not add a variable. |

There is no Pages-style **Build output directory** field in this Worker setup. The deploy command publishes the static assets according to the Wrangler configuration. This repository does not yet include a Wrangler configuration file; if Cloudflare's first deploy starts automatic configuration and opens a pull request, review and merge that PR so the Worker knows to publish the `dist/` output and use SPA fallback for React Router routes. Then confirm the first deployment succeeds.

After setup, commits pushed to `main`—including merged pull requests—trigger production builds and deployments. Preview builds, if enabled, are for non-production branches. GitHub is the source repository; Cloudflare Workers is the host and CDN. GitHub Pages is not involved.

### Add the custom hostname

In the Worker's **Settings** > **Domains & Routes**, add `battletech-app.stephanedoiron.com` as a custom domain. Follow Cloudflare's DNS prompts, then wait for the domain to become active and HTTPS to be provisioned. Open `https://battletech-app.stephanedoiron.com` to verify the site.

### API and sign-in routing

This deployment serves the static SPA only. The app sends API requests to same-origin `/api/...` paths and redirects unauthenticated users to `/oauth2/authorization/spring`. The static Worker setup above does not forward these paths to the authclient/backend, so API calls and sign-in need separate routing configuration before those features work on this hostname.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```
