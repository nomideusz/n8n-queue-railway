# upgrade: github n8n-io/n8n
FROM n8nio/runners:3.6.8

# Task runners for the worker: n8n's launcher starts a JavaScript and a Python
# runner on demand, so Code nodes run here instead of inside the worker, and
# Python Code nodes work at all (the n8n image has no Python). The image version
# must match the n8n services. N8N_RUNNERS_TASK_BROKER_URI points at the
# worker's broker; N8N_RUNNERS_AUTH_TOKEN is the worker's token.
#
# Upstream hard-codes the Code node allow-lists as "env-overrides" in
# /etc/n8n-task-runners.json, so a service variable can't change them. Move
# them to "allowed-env" and set upstream's values as ENV defaults below:
# same behaviour out of the box, changeable from Railway's Variables tab.
USER root
RUN python3 -c "import json; p='/etc/n8n-task-runners.json'; c=json.load(open(p)); keys=('NODE_FUNCTION_ALLOW_BUILTIN','NODE_FUNCTION_ALLOW_EXTERNAL','N8N_RUNNERS_STDLIB_ALLOW','N8N_RUNNERS_EXTERNAL_ALLOW'); [(r.setdefault('allowed-env', []).append(k), r['env-overrides'].pop(k)) for r in c['task-runners'] for k in keys if k in r.get('env-overrides', {})]; json.dump(c, open(p, 'w'), indent=2)"
USER runner

ENV NODE_FUNCTION_ALLOW_BUILTIN=crypto \
    NODE_FUNCTION_ALLOW_EXTERNAL=moment \
    N8N_RUNNERS_STDLIB_ALLOW= \
    N8N_RUNNERS_EXTERNAL_ALLOW=
