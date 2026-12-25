# Deploy and Host n8n 3 (Queue Mode) on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue?utm_medium=integration&utm_source=button&utm_campaign=n8n-queue)

[n8n](https://github.com/n8n-io/n8n) is the workflow automation platform: connect 400+ services, build AI agents, and automate anything from webhooks to scheduled jobs. This template runs **n8n 3.7.6** in **queue mode**, n8n's production architecture. It has a separate editor, worker, webhook processor and task runner, so a heavy workflow or a redeploy never takes the rest down.

- **n8n 3**, the current major: the editor, worker, webhook processor and runner always run the same version.
- **Python and JavaScript Code nodes** run in their own task-runner service, n8n's recommended setup. The stock n8n image has no Python.
- **Webhooks keep answering while you redeploy the editor**: production webhooks go to a dedicated webhook processor.
- **pgvector is already enabled** in Postgres, so the AI Agent and vector store nodes need no extra database.
- **Nothing to wire by hand**: every key, password and URL is generated and connected over Railway's private network.

## About Hosting n8n 3 (Queue Mode)

Six Railway services: the main instance (editor UI, API, queue producer), a worker that runs every execution, a runner that executes Code nodes for that worker, a webhook processor, PostgreSQL 16 with pgvector, and Redis as the queue. In n8n 3 every execution, manual runs from the editor included, goes through the queue to the worker, so the editor stays responsive. Binary data (files, images, PDFs) is stored in Postgres, the queue-mode default, so every service sees the same files without a shared disk. The queue connection sets `QUEUE_BULL_REDIS_DUALSTACK=true`. BullMQ's ioredis defaults to IPv4 while Railway's private DNS is IPv6-only, and that mismatch is the most common way self-built n8n queue setups break here. Redis runs append-only on a volume, so queued executions survive restarts.

## Common Use Cases

- A production automation backbone: many executions per minute without slowing the editor
- AI agent workflows with n8n's LangChain nodes, using pgvector for retrieval (RAG) without an extra database
- Data work in Python Code nodes (parsing, cleanup, calculations) next to JavaScript ones
- Webhook-heavy integrations (payment events, CRM syncs) that must not drop requests during deploys

## Dependencies for n8n 3 (Queue Mode) Hosting

- All bundled: PostgreSQL 16 (pgvector), Redis 7, the worker, the task runner and the webhook processor are provisioned by the template

### Deployment Dependencies

- [n8n queue mode documentation](https://docs.n8n.io/hosting/scaling/queue-mode/)
- [n8n 3.0 breaking changes](https://docs.n8n.io/changelog/v30-breaking-changes/)
- [Template source on GitHub](https://github.com/two-workspaces/n8n-queue)

### Implementation Details

**Your n8n editor is the `main` service's domain**: the first visit creates the owner account. Production webhook URLs use the `webhook` service's domain automatically.

Service map:

| Service | Image | Role |
|---|---|---|
| main | `n8nio/n8n:3.7.6` | Editor UI + API + queue producer, public domain, volume at `/home/node/.n8n` |
| worker | `n8nio/n8n:3.7.6` (CMD `worker`) | Runs every execution; hosts the task broker for the runner |
| runner | `n8nio/runners:3.7.6` | JavaScript and Python Code nodes for the worker |
| webhook | `n8nio/n8n:3.7.6` (CMD `webhook`) | Receives production webhooks, public domain |
| postgres | `pgvector/pgvector:pg16` | Workflows, credentials, executions, binary data + vector store, on a volume |
| redis | `redis:7-alpine` | Bull queue (append-only, on a volume) |

Variable wiring (lives in the template composer; documented here for maintenance):

- **Shared by main / worker / webhook**: `N8N_ENCRYPTION_KEY` (generated; it must be identical on all three or credentials fail to decrypt), `DB_POSTGRESDB_HOST=${{postgres.RAILWAY_PRIVATE_DOMAIN}}`, `DB_POSTGRESDB_USER=postgres`, `DB_POSTGRESDB_PASSWORD=${{postgres.POSTGRES_PASSWORD}}`, `QUEUE_BULL_REDIS_HOST=${{redis.RAILWAY_PRIVATE_DOMAIN}}`, `QUEUE_BULL_REDIS_PASSWORD=${{redis.REDIS_PASSWORD}}`
- **main**: `N8N_HOST=${{RAILWAY_PUBLIC_DOMAIN}}`, `N8N_EDITOR_BASE_URL=https://${{RAILWAY_PUBLIC_DOMAIN}}`, `WEBHOOK_URL=https://${{webhook.RAILWAY_PUBLIC_DOMAIN}}/`, `PORT=5678` (an explicit service variable, because Railway injects `PORT=8080` over image ENV), `RAILWAY_RUN_UID=0` (the image runs as user `node` and Railway volumes mount root-owned; without it n8n crash-loops on `EACCES`)
- **worker**: `N8N_RUNNERS_MODE=external`, `N8N_RUNNERS_AUTH_TOKEN` (generated); the broker listens on `[::]:5679`
- **runner**: `N8N_RUNNERS_AUTH_TOKEN=${{worker.N8N_RUNNERS_AUTH_TOKEN}}`, `N8N_RUNNERS_TASK_BROKER_URI=http://${{worker.RAILWAY_PRIVATE_DOMAIN}}:5679`
- **webhook**: `WEBHOOK_URL=https://${{RAILWAY_PUBLIC_DOMAIN}}/`, `PORT=5678`
- **postgres**: `POSTGRES_PASSWORD` (generated); volume at `/var/lib/postgresql/data`
- **redis**: `REDIS_PASSWORD` (generated); volume at `/data`

Notes and limits:

- **Scaling:** a worker runs 10 executions at once. Raise that with `N8N_CONCURRENCY_PRODUCTION_LIMIT` on the worker before adding replicas. Each worker needs its own runner, so for a second worker duplicate both the `worker` and the `runner` service and point the new runner's two variables at the new worker. Raising the replica count of `worker` alone leaves the extra replicas without a runner, and their Code nodes time out after 60 seconds.
- Code nodes start with n8n's own allow-lists: JavaScript may use the `crypto` built-in and `moment`, and Python gets no imports. Unlike the stock runner image, these are plain variables on the `runner` service. For example, `N8N_RUNNERS_STDLIB_ALLOW=json,re,datetime` (or `*`) allows those Python modules, and `NODE_FUNCTION_ALLOW_BUILTIN=*` allows all Node built-ins.
- Worker health endpoints (`/healthz`, `/healthz/readiness`) are enabled for Railway healthchecks.
- All n8n services and the runner must run the same version; upgrade them together.
- **Deployed this template before 16 December 2026?** It ran n8n 2. The update moves your database to n8n 3, and there is no way back. Before you accept it, open **Settings > Migration Report** in your editor and clear every blocker. n8n 3 removes the Function, Item Lists, Cron, Interval, LangChain Code and AI Transform nodes. Then back up Postgres and note your `N8N_ENCRYPTION_KEY`. After the update, JavaScript Code nodes keep running inside the worker as before. To get Python Code nodes, add the `runner` service from a fresh deploy of this template, then set `N8N_RUNNERS_MODE=external` and `N8N_RUNNERS_AUTH_TOKEN` on the worker. If you'd rather stay on n8n 2, ignore the update: n8n keeps patching 2.x for security.

## Why Deploy n8n 3 (Queue Mode) on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying n8n 3 in queue mode on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
