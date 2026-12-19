# upgrade: github n8n-io/n8n
FROM n8nio/n8n:3.6.8

# Railway runs containers as microVMs without /.dockerenv, so n8n 3 thinks it
# runs outside a container: it logs "Running n8n outside a container is
# deprecated. Future versions will require Docker" and gives itself a random
# host ID on every start. The marker tells it the truth.
USER root
RUN ["node", "-e", "require('fs').writeFileSync('/.dockerenv', '')"]
USER node

# Main instance: editor UI + API + queue producer. In n8n 3 every execution,
# manual runs from the editor included, goes to the worker service; webhook
# traffic lands on the webhook service. Binary data defaults to Postgres
# ("database") in queue mode, so main, worker and webhook all see the same files.
# QUEUE_BULL_REDIS_DUALSTACK is required on Railway: BullMQ's ioredis
# defaults to IPv4 and Railway private DNS is IPv6-only.
ENV EXECUTIONS_MODE=queue \
    DB_TYPE=postgresdb \
    DB_POSTGRESDB_PORT=5432 \
    DB_POSTGRESDB_DATABASE=n8n \
    DB_POSTGRESDB_USER=postgres \
    QUEUE_BULL_REDIS_PORT=6379 \
    QUEUE_BULL_REDIS_DUALSTACK=true \
    N8N_PROTOCOL=https \
    N8N_PORT=5678 \
    N8N_PROXY_HOPS=1
