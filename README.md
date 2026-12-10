# LookHere CI demo

A tiny shop with 3 Playwright tests. When a test fails in CI, [LookHere](https://lookhere.dev/use-cases/ci-test-failures) keeps one file for it: the video, the test steps, the console, the network and the failed assertion.

**See it:** [the open pull request](../../pulls). It raises the price of the desk lamp in the catalog but not on the page. The cart test fails, and LookHere posts a comment with the cause: the cart API answers `409 Price changed`.

## The setup (3 changes)

```sh
npm i -D @lookhere/playwright
```

```ts
// playwright.config.ts
reporter: [["list"], ["@lookhere/playwright/reporter"]],
```

```ts
// tests: change one import
import { test, expect } from "@lookhere/playwright";
```

The workflow is [.github/workflows/e2e.yml](.github/workflows/e2e.yml). The [LookHere action](https://github.com/drabekj/lookhere-ci-action) keeps `lookhere-report/` as an artifact. `GITHUB_TOKEN` is only for the PR comment.

## Run it locally

```sh
npm ci
npx playwright install chromium
npx playwright test
open lookhere-report/*.lookhere.html
```

`tests/recommendations.spec.ts` is flaky on purpose: the first request is slow. It passes on retry and LookHere marks it as flaky.

Your coding agent can read a recording as text:

```sh
npx -y @lookhere/cli read summary lookhere-report/cart-adds-the-desk-lamp-to-the-cart.lookhere.html
```

Docs: [lookhere.dev/use-cases/ci-test-failures](https://lookhere.dev/use-cases/ci-test-failures)
