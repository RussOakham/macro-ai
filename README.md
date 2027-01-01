# Macro AI

A full-stack AI chat app: a React front end, an Express API, streamed replies from OpenAI, and its own AWS
infrastructure as code.

> **Status: unfinished, and no longer developed.** I built this between September 2024 and October 2025. It was meant to
> be a macronutrient-focused meal planner, which is where the name comes from. The meal planning never got built, and it
> became a general AI chat app. I keep it public as a record of the work, and there is no live version.

## What works

- **Chat** with replies streamed from OpenAI through the Vercel AI SDK, and saved chat history.
- **Accounts** using AWS Cognito, with refresh tokens and protected routes.
- **A generated API client.** Zod schemas produce the OpenAPI spec, and the spec produces the TypeScript client that the
  front end uses, so the two can't drift apart unnoticed.
- **Rate limiting** on the API, with Upstash Redis as the store.
- **Deployment to AWS** with Pulumi and GitHub Actions: a preview environment for each pull request, then staging and
  production, with a nightly job that destroyed idle stacks to keep the bill down.

## What doesn't

- **Meal planning.** None of it exists in the code.
- **Semantic search.** Messages are embedded and stored in pgvector, and the search itself is written, but no API route
  or screen uses it.
- **Model choice.** The chat is fixed to `gpt-3.5-turbo`, which was never updated.

## How it fits together

```mermaid
graph LR
    UI[React app] --> CLIENT[Generated API client]
    CLIENT --> API[Express API]
    API --> COGNITO[AWS Cognito]
    API --> OPENAI[OpenAI]
    API --> PG[(PostgreSQL + pgvector)]
    API --> REDIS[(Upstash Redis)]
```

| Part           | Built with                                                           |
| -------------- | -------------------------------------------------------------------- |
| Front end      | React, Vite, TanStack Router and Query, Tailwind CSS, shadcn/ui      |
| API            | Express, Zod, OpenAPI, Drizzle ORM, Vercel AI SDK                    |
| Data           | PostgreSQL with pgvector, Upstash Redis                              |
| Infrastructure | Pulumi: ECS Fargate behind a load balancer. AWS Amplify hosts the UI |
| Monorepo       | pnpm workspaces, Turborepo, Vitest                                   |

```text
apps/client-ui/                  React front end
apps/express-api/                Express API
packages/macro-ai-api-client/    Generated TypeScript client
packages/config-*/               Shared ESLint, TypeScript and test config
infrastructure/pulumi/           AWS infrastructure
docs/                            Architecture, decisions and guides
```

## Worth a look

- [Go-style error handling](docs/adr/001-error-handling-strategy.md): API services return errors as values instead of
  throwing them.
- [Generating the API client](docs/adr/004-api-client-generation.md).
- [Pulumi components](infrastructure/pulumi/src/components) for the network, load balancer and ECS services.

Some of the older docs describe plans that were never built, or AWS CDK, which Pulumi replaced. Where they disagree with
the code, trust the code.

## Running it

You need Node.js 20.19.4 or later, pnpm 10.14 or later, and the [Doppler CLI](https://docs.doppler.com/docs/install-cli),
which supplies the environment variables. You also need your own PostgreSQL database, Cognito user pool and OpenAI key.

```bash
git clone https://github.com/RussOakham/macro-ai.git
cd macro-ai
pnpm install
doppler login
pnpm dev
```

The [setup guide](docs/getting-started/development-setup.md) and the
[environment variables](docs/getting-started/environment-configuration.md) have the details.

If you fork this, read `.github/workflows/` before you turn on Actions. The workflows deploy real AWS resources.

## Licence

[MIT](LICENSE)
