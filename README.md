# Personal portfolio

React portfolio site, bundled with Vite.

Create React App (`react-scripts` 5.0.1) is unmaintained. Its dependency tree had known high and critical vulnerabilities that could not be fixed without leaving that toolchain. This repo now builds with Vite instead.

The page styles are unchanged. A few imports were corrected so the project compiles: section components use default exports, and Header, Nav, Portfolio, and Footer imported a stylesheet that was not in their folder. Those four files are still the January 2023 placeholders, so each one renders the text "Experience". `App` also referenced a `Services` section that was never added to the repo; that element was removed so the production build can succeed. Contact and Footer exist as components and are still not mounted.

## Scripts

```bash
npm install
npm start          # dev server at http://localhost:3000
npm run build      # production build in dist/
npm run preview    # serve the production build locally
```

Node.js `^20.19.0` or `>=22.12.0` is required.

There is no test script. The repo has no tests, and the Create React App testing packages were removed with `react-scripts`. `web-vitals` was removed because nothing imported it.

## Deployment

Publish the `dist` directory. Anything that previously deployed Create React App's `build` folder must use `dist` instead. `npm run build` is still the production build command.

## Dependency updates

`.github/dependabot.yml` opens grouped weekly pull requests for npm version updates, and groups security updates when Dependabot security updates are enabled.

Turn these on in the repository settings (Settings → Code security and analysis). They cannot be enabled from a file in the repo:

- Dependabot alerts
- Dependabot security updates
- Secret scanning (and push protection, if the plan includes it)

There are no GitHub Actions workflows, so Dependabot is not configured for the `github-actions` ecosystem. Add that ecosystem to `dependabot.yml` if a workflow is introduced later.
