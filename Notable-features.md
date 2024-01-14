*Hint*: Press ▶ to reveal hidden sections (usually contain screenshots).

# 🎭 E2E testing via Playwright for main happy paths

- Run in UI mode and uncollapse individual tests to understand primary app use cases
- With page objects
- Scripts for running in different modes (headless and UI modes being the most useful)

<details><summary>Test signed-in and signed-out states</summary>

<br />
<em>Screenshot: Playwright UI mode</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/6adf214f-7772-49ed-98bf-c69c7a531a60">
<br />

</details>

<details><summary>With seed data</summary>

<br />
<em>Screenshot: Home page with seeded data</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/ffc64cb3-1420-47c6-bf83-96d8a6eb7f8b">
<br />

</details>

<details><summary>Generates reports, useful for troubleshooting test errors in CI</summary>

<br />
<em>Screenshot: Location of Playwright report files in GitHub Actions</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/e50dd487-528d-418f-bcfe-043c668b66d5">
<br />

</details>

See `./scripts/local/*/playwright/e2e/*.js` scripts. Do `npm ci` (also make sure Docker Compose is installed) and run `./scripts/local/infra-app/playwright/e2e/ui.js` to see awesome Playwright UI mode screen!

# 🌐 API testing via Playwright API testing for main happy paths

Done primarily for learning, not really needed for this project.

See `./scripts/local/*/playwright/api/*.js` scripts.

See [API testing | Playwright](https://playwright.dev/docs/api-testing).

# 🧪 Unit tests via Vitest and Svelte testing library

- Inspect `*.node-test.ts` and `*.dom-test.ts` files to understand use-cases of each code part
- Useful as a reference of how to unit test specific parts of a SvelteKit app
- Ability to generate test coverage reports for client and server code
    - Used extensively by the author to ensure good coverage of client and server code using Vitest
- Contains reusable utilities useful for testing parts of a SvelteKit app

<details><summary>Includes configs for Wallaby.js, which substantially increases the speed of writing client and server unit tests (not sponsored, author is just a big fan of their products 😋)</summary>

<br />
<em>Screenshot: Passing component unit tests in VSCode with enabled Wallaby.js</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/b7746a55-ad98-40dd-8ace-623e1d8711ba">
<br />

</details>

See `test:unit:*` commands in `package.json`.

# 🔄 CI/CD using GitHub Actions and Northflank Pipelines

**GitHub Actions CI tasks required for merging PRs**

- Run all linting tasks
- Run FE unit tests
- Run BE unit tests
- Run API tests
- Run E2E tests
- Lint unwanted commit message patterns
- Lint unwanted TODO-style comments

<details><summary>GitHub Actions screenshot</summary>

<br />
<em>Screenshot: Passing jobs inside `ci` GitHub Actions workflow</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/e9ca52eb-aac8-4c48-973b-3e36f9982758">
<br />

</details>

See `./.github/workflows/ci.yml` file.

**Northflank Pipelines CI/CD tasks**

See [Set up a pipeline | Getting Started | Northflank Application docs](https://northflank.com/docs/v1/application/getting-started/set-up-a-pipeline).

- Docker image building
- Enable Maintenance mode
- Database backup
- Database migration
- Docker image deployment

<details><summary>Northflank Pipeline run screenshot</summary>

<br />
<em>Screenshot: Successful Production `release` flow Pipeline run</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/ddfc1eae-33d9-444a-a47d-d19e7d39d8e1">
<br />

</details>

# 🧹 Comprehensive linting setup

- TypeScript type checking
- Svelte Code Checker linting
- Prettier opinionated formatting
- ESLint TS/JS linting
- Stylelint style linting

See `lint*` commands in `package.json`.

# 🚀 Deployment via Northflank

A powerful option for hosting Dockerized apps. Pipelines (CI/CD) and Templates (quick infrastructure stack replication via IaC) are their killer features. See [Features — Northflank](https://northflank.com/features) for more details (not sponsored, the author is just a big fan of their platform 😋).

<details><summary>Northflank project dashboard screenshot</summary>

<br />
<em>Screenshot: Northflank project dashboard</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/f75f3e0b-9d95-44fd-945d-1e4db71d7322">
<br />

</details>

Visit https://code-snippet-sharing.nodeexx.com to access the deployed version.

# 🐳 Ability to easily run the whole stack locally with different Dockerization levels

- Dockerization levels ranging from everything running outside of Docker Compose to everything running inside of it
- Production-ready SvelteKit app `Dockerfile` with security in mind

It's possible to run the whole local stack with only Node.js, Docker and Docker Compose installed. For example, just run `./scripts/stack/local/all/infra-app/infra-app-seed.js` to start the whole stack and seed the database with some data. Then visit `localhost:3000` 🚀. No need for `npm ci` or other setup to try out the app locally!

# 📝 Centralized server app config

- Central location for storing app-wide configuration values
- The only location for accessing values of environment variables

See `./src/lib/server/core/config/index.ts` file.

# 🎨 Centralized design token management

- Using Tailwind CSS config as a source of truth regarding allowed design token values
- Added comments regarding design tokens provided by Skeleton

See `tailwind.config.ts` file.

# ⚙️ Client works even without enabled JavaScript (with some exceptions)

The only exceptions that require enabled JavaScript to work:

- Google Auth page itself
- Copy button on the View code snippet details page

Enabled JavaScript improves the UX though 😅

# 🛠️ Maintenance mode enabled during deployments

Displays a user-friendly message to the user during deployment while a user is unable to interact with the app. Useful during automated database backup and migration procedures.

<details><summary>Screenshot of enabled Maintenance mode</summary>

<br />
<em>Screenshot: Enabled Maintenance mode</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/aeb33419-03bb-41ba-ad73-8568de9000e7">
<br />

</details>

# 🔀 Smart redirects for signed-in/sign-out states

For example, when a signed-out user requests a page that requires authentication, the app first redirects the user to the sign-in page. After the user successfully signs in, the app redirects them back to the originally requested page.

# 📢 Standardized user notifications

- Toasts when JavaScript is enabled
- When JavaScript is disabled
    - Alerts for notifications on the same page
    - Page message at the top of the page for notifications that happened after page redirection

# 🚫 Configured global error handling

- 404 and 500 HTTP status error pages
- Toast notification on no Internet connection when requesting data from server with JS

# 🛑 Configured graceful server shutdown

The server part reacts to `SIGINT` and `SIGTERM` signals.

See `./src/hooks.server.ts` file.

# 🩺 Includes `healthcheck` API endpoint

`GET /api/healthcheck`. Useful for knowing if the server part is up and running.

See `./src/routes/api/healthcheck/+server.ts` file.

# 📐 Responsive app UI

<details><summary>UI should work with screens as narrow as 320px.</summary>

<br />
<em>Screenshot: Home page displayed on 320x480 screen</em>
<br /><br />
<img src="https://github.com/nodeexx/code-snippet-sharing/assets/156369338/40146309-7e4c-4860-b384-6de90e30042a">
<br />

</details>

# 👨‍💻 Useful VSCode settings and extensions

See template files in `./.vscode` folder.

# 💬 A lot of helpful comments in the codebase

Take them as subjective opinions and observations though, not universal truths 🙂
