# MaxVideoAI — Multi‐Engine AI Video Generator

MaxVideoAI is a multi-engine AI video platform that brings model discovery, examples, pricing context, and generation workflows into one product surface.

Instead of treating each model family as a separate tool, MaxVideoAI organizes public examples, model pages, comparison pages, and pricing around a shared product. That makes it easier to understand which engine fits a workflow before generating anything.

## What MaxVideoAI is

At a high level, MaxVideoAI combines:

- a public marketing and discovery layer for examples, models, comparisons, pricing, blog, and docs
- an authenticated application layer for generation, credits, jobs, and account flows
- a content-driven catalog of supported engines and model families

The repository reflects that split: there is a large public-facing surface for product discovery, and a deeper application/backend surface that powers the actual generation workflow.

## What problem it solves

AI video products are fragmented. Different engines support different durations, formats, resolutions, input modes, and editing workflows. MaxVideoAI gives users a more consistent way to:

- browse example outputs and prompts
- inspect model-specific capabilities and limits
- compare engines for a given workflow
- understand pricing before running generation
- move from discovery into generation inside the same product

## Core product surfaces

### Examples

The [examples gallery](https://maxvideoai.com/examples) is the fastest way to browse prompts, settings, and outputs across engine families. Individual example pages then go deeper on a model family such as LTX, Veo, Kling, Wan, Seedance, or Sora.

### Models

The [models directory](https://maxvideoai.com/models) is where MaxVideoAI publishes model pages with specs, pricing context, input modes, use cases, and workflow positioning. These pages are content-driven and localized from the repository.

### Comparisons

The [AI video engine comparison hub](https://maxvideoai.com/ai-video-engines) provides engine-vs-engine pages for decision support. This is where product positioning becomes more explicit: users can compare different engines instead of evaluating each one in isolation.

### Pricing

The [pricing page](https://maxvideoai.com/pricing) explains the wallet/credits layer and gives cost orientation for product usage. Pricing is also surfaced contextually inside model and generation flows.

## Multi-engine coverage

The public repository and live product clearly represent a multi-engine catalog rather than a single-model tool. Verified model families in the codebase include:

- Sora
- Veo
- Kling
- Seedance
- Wan
- LTX
- Pika

The engine catalog and model content in the repository also show how MaxVideoAI keeps product coverage synchronized across examples, models, and navigation.

## High-level architecture

This page stays intentionally high-level, but several public implementation choices are visible in the repository:

- `frontend/` contains the main Next.js application that serves marketing pages, localized content, workspace routes, and API endpoints.
- Vercel is the deployment target documented in the repo's public deployment notes.
- Fal.ai is used as the inference routing layer for supported video models.
- Supabase is used for authentication-related infrastructure.
- Neon/Postgres is used for application persistence.
- `content/` stores public-facing localized content for models, docs, blog, and related marketing surfaces.

For a cleaner orientation, see [[Repository Structure]].

## Public repository boundaries

This public repository is useful for understanding product structure and content, but it is still treated carefully from an exposure standpoint. The repo includes a public [exposure checklist](https://github.com/camgraphe/MaxVideoAi/blob/main/docs/public-vs-private.md) and contributor guidance to avoid shipping secrets, partner-specific information, or environment-sensitive data.

Start with these public entry points if you are discovering the project:

- [Live app](https://maxvideoai.com)
- [Examples](https://maxvideoai.com/examples)
- [Models](https://maxvideoai.com/models)
- [Comparisons](https://maxvideoai.com/ai-video-engines)
- [Pricing](https://maxvideoai.com/pricing)

For a live-surface walkthrough, see [[Live Product Map]].
