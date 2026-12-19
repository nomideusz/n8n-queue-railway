# upgrade: github n8n-io/n8n
FROM n8nio/n8n:3.6.8

# Railway runs containers as microVMs without /.dockerenv, so n8n 3 thinks it
# runs outside a container: it logs "Running n8n outside a container is
# deprecated. Future versions will require Docker" and gives itself a random
# host ID on every start. The marker tells it the truth.
USER root
RUN ["node", "-e", "require('fs').writeFileSync('/.dockerenv', '')"]
USER node

# Queue consumer. Stateless: shares state via Postgres + the N8N_ENCRYPTION_KEY
# env (must match main). Health endpoints /healthz + /healthz/readiness on :5678.
# Code nodes (JavaScript and Python) run in the runner service, not in this
# container: the worker hosts the task broker on :5679 over the private network
# (:: because Railway's private network is IPv6), and the runner connects to it
# with N8N_RUNNERS_AUTH_TOKEN. N8N_RUNNERS_MODE=external and the token are
# template variables, not ENV here: a stack deployed before the runner existed
# has no runner and no token, and keeps internal runners (JavaScript only).
ENV EXECUTIONS_MODE=queue \
    DB_TYPE=postgresdb \
    DB_POSTGRESDB_PORT=5432 \
    DB_POSTGRESDB_DATABASE=n8n \
    DB_POSTGRESDB_USER=postgres \
    QUEUE_BULL_REDIS_PORT=6379 \
    QUEUE_BULL_REDIS_DUALSTACK=true \
    QUEUE_HEALTH_CHECK_ACTIVE=true \
    N8N_RUNNERS_BROKER_LISTEN_ADDRESS=:: \
    N8N_RUNNERS_BROKER_PORT=5679

CMD ["worker"]
