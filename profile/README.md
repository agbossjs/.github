<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./agboss-wordmark-dark.svg">
    <img src="./agboss-wordmark-light.svg" alt="AGBoss" width="340">
  </picture>
</p>

<p align="center">
  <b>A typed language for agent harnesses.</b><br>
  <b>Verified before they run. Correct when things go wrong. Built to evolve for years.</b>
</p>

<p align="center">
  <code>HarnessDSL</code> · <code>Apache-2.0</code> · <code>TypeScript</code> · <code>compiled to LangGraph</code> · <code>v0.1.1</code>
</p>

<p align="center">
  <a href="https://agboss.dev">Documentation</a> ·
  <a href="https://agboss.dev/vision/">Why a language</a> ·
  <a href="https://agboss.dev/guarantees/">Guarantees</a> ·
  <a href="https://agboss.dev/getting-started/quick-start/">Quick Start</a> ·
  <a href="https://github.com/agbossjs/agboss-examples">17 executable proofs</a> ·
  <a href="https://agboss.dev/llms.txt"><code>llms.txt</code></a> ·
  <a href="https://x.com/agbossjs">X</a> ·
  <a href="https://www.linkedin.com/company/agbossjs">LinkedIn</a> ·
  <a href="https://www.youtube.com/@agbossjs">YouTube</a>
</p>

---

## What is AGBoss?

**AGBoss is HarnessDSL, a typed language for agent harnesses, embedded in TypeScript and compiled to [LangGraph](https://www.langchain.com/langgraph).** A harness is everything around the model: the agents, routers, actions and tools, the paths between them, the budgets, the human approvals and the rollback when a step fails. You write it as typed decorator classes. The compiler, `agboss check`, rejects a harness that would break in production before any model is called, and the runtime keeps its guarantees when processes fail, proven by tests that break it on purpose.

## What does the language check?

| It checks | So that |
| :--- | :--- |
| **Data along every path** | nothing is read that no step produced, nothing stale is read after a loop |
| **Effects** | no side effect without its way back: every action that changes the world declares its undo |
| **Money and limits** | no run without a ceiling: budgets per execution, tenant and application, a step limit on every loop |
| **Authority** | no secret, tenant or person leaks into a model: secrets stay out of instructions, knowledge bases are scoped, personal data is tokenized |

Details and the exact rules: [agboss.dev](https://agboss.dev).

## Which packages are there?

All Apache-2.0, all `0.1.1`, on npm in the [`@agboss`](https://www.npmjs.com/org/agboss) organization.

| Package | What it is |
| :--- | :--- |
| [`@agboss/core`](https://www.npmjs.com/package/@agboss/core) | The production runtime: decorators, flow engine, dependency injection, testing, evaluation |
| [`@agboss/cli`](https://www.npmjs.com/package/@agboss/cli) | The compiler (`agboss check`), `create`, `generate`, `describe`, `chat`, `eval`, `studio` |
| [`@agboss/langfuse`](https://www.npmjs.com/package/@agboss/langfuse) | Langfuse tracing adapter for `createApp({ tracerProvider })` |
| [`@agboss/postgres`](https://www.npmjs.com/package/@agboss/postgres) | PostgreSQL stores for several application instances on one database |
| [`@agboss/mongodb`](https://www.npmjs.com/package/@agboss/mongodb) | MongoDB stores for several instances on one replica set |
| [`@agboss/redis`](https://www.npmjs.com/package/@agboss/redis) | Redis coordination: leases, the child queue and rate limits |

## Where is the code?

| Repository | What is in it |
| :--- | :--- |
| [**`agbossjs/agboss`**](https://github.com/agbossjs/agboss) | The framework: `@agboss/core`, `@agboss/cli`, `@agboss/langfuse`, and the wiki |
| [**`agbossjs/agboss.dev`**](https://github.com/agbossjs/agboss.dev) | The documentation site [agboss.dev](https://agboss.dev), `llms.txt` and `llms-full.txt` |
| [**`agbossjs/agboss-examples`**](https://github.com/agbossjs/agboss-examples) | 17 runnable harnesses with executable proofs: failure injection, sagas, PII, evals, A2A, multi-instance work-stealing |
| [**`agbossjs/postgres`**](https://github.com/agbossjs/postgres), [**`mongodb`**](https://github.com/agbossjs/mongodb), [**`redis`**](https://github.com/agbossjs/redis) | The store packages for several instances |
| [**`agbossjs/distributed-agent-recovery`**](https://github.com/agbossjs/distributed-agent-recovery) | A showcase: a distributed workflow that survives killed workers |

## How do I start?

```bash
npm exec --yes --package=@agboss/cli@0.1.1 -- agboss create my-app
cd my-app
npm install
npx agboss check
```

Or add it to a project: `npm install @agboss/core` and `npm install -D @agboss/cli`.

---

Zero vendor lock-in, open source under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). Maintained by [Pavel Ravvich](https://github.com/pavelravvich). Documentation: [agboss.dev](https://agboss.dev) · Contact: [hello@agboss.dev](mailto:hello@agboss.dev)
