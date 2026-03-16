# Repository Structure

This page gives a high-level map of the public repository so contributors and technical reviewers can orient themselves before reading implementation details.

## Top-level areas

### `content/`

Localized public-facing content for the product. This includes model pages, docs content, blog content, and supporting structured copy used by the live site.

### `frontend/`

The main Next.js application. This folder contains the app routes, components, configuration, localization, API routes, and the marketing/workspace surfaces that power the live product.

### `docs/`

Supporting documentation for deployment, licensing, SEO, operations, public/private exposure, and implementation notes that are useful to maintainers and technical reviewers.

### `fixtures/`

Reference data and mock fixtures used for local development, testing, and deterministic examples.

### `scripts/`

Operational and maintenance scripts, including exposure checks and content/support utilities used around the application.

### `packages/`

Shared package-level logic used by the application. In this repository, pricing-related shared logic is represented here.

### `neon/` and `supabase/`

Database and auth-adjacent infrastructure files, such as migrations and templates for the services the application integrates with.

## How public product content maps to the repo

Several public sections of the live site are content-driven:

- model pages are represented in `content/models/`
- engine and navigation catalogs are configured in `frontend/config/`
- blog/docs/product-copy surfaces are backed by content and config files in the repo

This is one reason the repository is useful even for non-contributors: it exposes the structure behind public product pages without requiring a deep dive into application code first.

## Public vs implementation detail

The repository mixes product-facing content with application implementation. A practical way to read it is:

- start with `content/`, `docs/`, and `frontend/config/` if you want product understanding
- move into `frontend/app/`, `frontend/components/`, and API code if you want implementation detail
- read the [public exposure checklist](https://github.com/camgraphe/MaxVideoAi/blob/main/docs/public-vs-private.md) before treating the repo as a generic open-source starter

## Good next reads

- [[MaxVideoAI — Multi‐Engine AI Video Generator]]
- [[Live Product Map]]
- [CONTRIBUTING](https://github.com/camgraphe/MaxVideoAi/blob/main/CONTRIBUTING.md)
- [LICENSE](https://github.com/camgraphe/MaxVideoAi/blob/main/LICENSE)
