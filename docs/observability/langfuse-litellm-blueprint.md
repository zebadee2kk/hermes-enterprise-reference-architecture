# Langfuse and LiteLLM observability blueprint

> **Status: not run.** The configuration on this page was checked against the public Langfuse and LiteLLM documentation in December 2026. It has not been deployed or tested as a whole. Test it in an isolated environment and compare it with the current upstream documentation before you rely on it.

## Purpose

This blueprint describes how to instrument a governed Hermes-style platform so that model calls, tool calls, workflow steps, memory interactions, and cost can be followed in one place. It uses **LiteLLM** as the model gateway, **Langfuse** as the LLM tracing platform, and **OpenTelemetry** conventions to connect the components.

The goal is to make it possible to:

- debug a single agent run and see its model calls, tool decisions, and memory writes;
- review cost, token usage, and error rates each month;
- alert on unusual cost, latency, or trace volume;
- build evaluation test sets from traces.

## Architecture overview

```text
Agent / LangGraph ----> LiteLLM gateway ----> Model provider / local inference
       |                      |
       | spans                | generations, tokens, cost
       v                      v
       +------> Langfuse <----+
                   ^
                   | spans (OpenTelemetry)
       Tool Proxy / n8n / memory layer
```

A self-hosted Langfuse v4 needs all of these parts:

| Part | Role |
|---|---|
| Web container (`langfuse/langfuse`) | UI and API |
| Worker container (`langfuse/langfuse-worker`) | Background processing |
| PostgreSQL | Users, projects, prompts, and settings |
| ClickHouse | Traces, observations, and scores |
| Redis | Queue and cache |
| S3-compatible object storage | Raw events and media |

## Prerequisites

| Component | Version | Notes |
|---|---|---|
| Langfuse | 4.x | Keep web and worker on the same release |
| ClickHouse | 25.12 or later | Minimum for Langfuse v4 |
| PostgreSQL | 15 or later | 16 or later recommended |
| Redis | 7.0 or later | 7.2 or later recommended |
| LiteLLM | A current release | The `langfuse` callback now needs the Langfuse Python SDK `>=4.7,<5` |
| Docker Compose | v2 or later | For the example below |

An existing Langfuse v3 deployment needs the [v3 to v4 upgrade guide](https://langfuse.com/self-hosting/upgrade/upgrade-guides/upgrade-v3-to-v4). Do not only change the image tag.

## 1. Langfuse deployment (Docker Compose)

### Single-host example

This is a shortened version of the [upstream Compose file](https://github.com/langfuse/langfuse/blob/main/docker-compose.yml). It suits a pilot on one host. It has no high availability.

Every secret uses the `${NAME:?message}` form, so Compose stops with an error if a value is missing. There are no default passwords or keys.

```yaml
# docker-compose.langfuse.yml
services:
  langfuse-worker:
    image: docker.langfuse.com/langfuse/langfuse-worker:${LANGFUSE_IMAGE_TAG:?set an exact 4.x release}
    restart: always
    depends_on: &langfuse-depends-on
      postgres:
        condition: service_healthy
      clickhouse:
        condition: service_healthy
      redis:
        condition: service_healthy
      minio:
        condition: service_healthy
    environment: &langfuse-env
      NEXTAUTH_URL: ${NEXTAUTH_URL:?set the public URL of Langfuse}
      DATABASE_URL: postgresql://langfuse:${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}@postgres:5432/langfuse
      SALT: ${SALT:?set SALT}
      ENCRYPTION_KEY: ${ENCRYPTION_KEY:?generate with openssl rand -hex 32}
      TELEMETRY_ENABLED: ${TELEMETRY_ENABLED:-false}
      CLICKHOUSE_MIGRATION_URL: clickhouse://clickhouse:9000
      CLICKHOUSE_URL: http://clickhouse:8123
      CLICKHOUSE_USER: clickhouse
      CLICKHOUSE_PASSWORD: ${CLICKHOUSE_PASSWORD:?set CLICKHOUSE_PASSWORD}
      CLICKHOUSE_CLUSTER_ENABLED: "false"
      REDIS_HOST: redis
      REDIS_PORT: "6379"
      REDIS_AUTH: ${REDIS_AUTH:?set REDIS_AUTH}
      LANGFUSE_S3_EVENT_UPLOAD_BUCKET: langfuse
      LANGFUSE_S3_EVENT_UPLOAD_REGION: auto
      LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT: http://minio:9000
      LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID: langfuse
      LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY: ${MINIO_ROOT_PASSWORD:?set MINIO_ROOT_PASSWORD}
      LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE: "true"
      LANGFUSE_S3_EVENT_UPLOAD_PREFIX: events/
      LANGFUSE_S3_MEDIA_UPLOAD_BUCKET: langfuse
      LANGFUSE_S3_MEDIA_UPLOAD_REGION: auto
      LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT: http://minio:9000
      LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID: langfuse
      LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY: ${MINIO_ROOT_PASSWORD:?set MINIO_ROOT_PASSWORD}
      LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE: "true"
      LANGFUSE_S3_MEDIA_UPLOAD_PREFIX: media/

  langfuse-web:
    image: docker.langfuse.com/langfuse/langfuse:${LANGFUSE_IMAGE_TAG:?set an exact 4.x release}
    restart: always
    depends_on: *langfuse-depends-on
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      <<: *langfuse-env
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET:?set NEXTAUTH_SECRET}
      # Browsers and SDKs upload media to this address, so they must be able to reach it.
      LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT: ${MEDIA_PUBLIC_URL:?set the public URL of object storage}
      LANGFUSE_S3_MEDIA_UPLOAD_INTERNAL_ENDPOINT: http://minio:9000

  postgres:
    image: docker.io/postgres:17
    restart: always
    environment:
      POSTGRES_USER: langfuse
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}
      POSTGRES_DB: langfuse
      TZ: UTC
      PGTZ: UTC
    volumes:
      - langfuse_postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U langfuse"]
      interval: 5s
      timeout: 5s
      retries: 10

  clickhouse:
    # Pin a version that still receives security patches.
    image: docker.io/clickhouse/clickhouse-server:${CLICKHOUSE_IMAGE_TAG:?set a supported release, 25.12 or later}
    restart: always
    user: "101:101"
    environment:
      CLICKHOUSE_DB: default
      CLICKHOUSE_USER: clickhouse
      CLICKHOUSE_PASSWORD: ${CLICKHOUSE_PASSWORD:?set CLICKHOUSE_PASSWORD}
    volumes:
      - langfuse_clickhouse_data:/var/lib/clickhouse
      - langfuse_clickhouse_logs:/var/log/clickhouse-server
    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:8123/ping || exit 1
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: docker.io/redis:7
    restart: always
    command: >
      --requirepass ${REDIS_AUTH:?set REDIS_AUTH}
      --maxmemory-policy noeviction
    volumes:
      - langfuse_redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10

  minio:
    # Any S3-compatible store works. Pin the image by digest in production.
    image: cgr.dev/chainguard/minio
    restart: always
    entrypoint: sh
    command: -c 'mkdir -p /data/langfuse && minio server --address ":9000" --console-address ":9001" /data'
    environment:
      MINIO_ROOT_USER: langfuse
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD:?set MINIO_ROOT_PASSWORD}
    ports:
      - "127.0.0.1:9090:9000"
    volumes:
      - langfuse_minio_data:/data
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  langfuse_postgres_data:
  langfuse_clickhouse_data:
  langfuse_clickhouse_logs:
  langfuse_redis_data:
  langfuse_minio_data:
```

### Required secrets

An `.env` file does not run commands, so `NAME=$(openssl ...)` inside it does not work. Generate the values in a shell once, before the first start:

```bash
set -o noclobber   # do not overwrite an existing .env
umask 077
{
  echo "NEXTAUTH_SECRET=$(openssl rand -hex 32)"
  echo "SALT=$(openssl rand -hex 32)"
  echo "ENCRYPTION_KEY=$(openssl rand -hex 32)"   # 32 bytes = 64 hex characters
  echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)"
  echo "CLICKHOUSE_PASSWORD=$(openssl rand -hex 32)"
  echo "REDIS_AUTH=$(openssl rand -hex 32)"
  echo "MINIO_ROOT_PASSWORD=$(openssl rand -hex 32)"
} > .env
```

Then add the values that are not secret:

```text
LANGFUSE_IMAGE_TAG=<exact 4.x release>
CLICKHOUSE_IMAGE_TAG=<supported release, 25.12 or later>
NEXTAUTH_URL=https://langfuse.example.com
MEDIA_PUBLIC_URL=https://langfuse-media.example.com
```

Do not commit `.env`. Keep a copy of `ENCRYPTION_KEY` and `SALT` in the approved secret store. Stored credentials cannot be decrypted without the key, and existing API keys depend on the salt.

### Production hardening

- Put the web container and the media endpoint behind a reverse proxy with TLS. The example binds both to localhost.
- Keep PostgreSQL, ClickHouse, and Redis off the client network. The example publishes no ports for them.
- Use a separate object storage user with access to one bucket instead of the MinIO root user.
- Back up **PostgreSQL, ClickHouse, and object storage**. A PostgreSQL backup alone does not contain the traces. See the [Langfuse backup guide](https://langfuse.com/self-hosting/configuration/backups).
- Plan storage growth. Self-hosted Langfuse keeps data indefinitely by default, and the built-in [data retention](https://langfuse.com/docs/administration/data-retention) setting needs an enterprise licence when self-hosted.

## 2. LiteLLM callback configuration

### config.yaml

```yaml
# litellm.config.yaml
model_list:
  - model_name: primary-model
    litellm_params:
      model: openai/<model-name>
      api_key: os.environ/OPENAI_API_KEY
  - model_name: fallback-model
    litellm_params:
      model: anthropic/<model-name>
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: local-model
    litellm_params:
      model: ollama/<model-name>
      api_base: http://ollama:11434

litellm_settings:
  drop_params: true
  request_timeout: 120
  success_callback: ["langfuse"]
  failure_callback: ["langfuse"]

router_settings:
  num_retries: 2
  fallbacks:
    - primary-model: ["fallback-model"]
```

The callback reads its credentials from the environment of the LiteLLM process:

```text
LANGFUSE_PUBLIC_KEY=<project public key>
LANGFUSE_SECRET_KEY=<project secret key>
LANGFUSE_HOST=https://langfuse.example.com
```

`success_callback` records completed calls. `failure_callback` records failed calls; without it, error rates in Langfuse are too low.

LiteLLM also offers an OpenTelemetry route to Langfuse and recommends it for Langfuse v3 and v4. New deployments should compare both. See the [LiteLLM Langfuse page](https://docs.litellm.ai/docs/observability/langfuse_integration). Do not enable both routes for the same calls, because each call could then be recorded twice.

### What the callback records

For each model call, the callback sends a generation with the model name, token usage, latency, cost where a price is known, and the prompt and response unless message logging is off. Confirm in your own deployment how retries and fallbacks appear.

### Passing the trace ID

Start the trace at the agent entry point and pass its ID to LiteLLM. Langfuse trace IDs are 32 lowercase hexadecimal characters.

```python
from langfuse import get_client, propagate_attributes
from openai import OpenAI

langfuse = get_client()          # reads the LANGFUSE_* variables
gateway = OpenAI(base_url="https://litellm.example.com/v1", api_key=litellm_key)

with langfuse.start_as_current_observation(as_type="span", name="agent-run"):
    with propagate_attributes(
        session_id=session_id,
        user_id="operator-001",
        metadata={"deployment": "example-appliance"},
    ):
        response = gateway.chat.completions.create(
            model="primary-model",
            messages=[{"role": "user", "content": user_input}],
            extra_body={
                "metadata": {
                    "existing_trace_id": langfuse.get_current_trace_id(),
                    "parent_observation_id": langfuse.get_current_observation_id(),
                    "session_id": session_id,
                }
            },
        )

langfuse.flush()                 # needed in short-lived processes
```

## 3. Trace context conventions

Use W3C Trace Context (`traceparent` and `tracestate`) headers between components that support OpenTelemetry. Components can send spans to the Langfuse OpenTelemetry endpoint at `/api/public/otel`.

### Recommended span hierarchy

```text
agent-run
  langgraph-supervisor
    agent-step-1
      llm-generation        (from LiteLLM)
      tool-call             (from Tool Proxy)
      memory-read
      memory-write
    agent-step-2
      llm-generation        (from LiteLLM)
      n8n-workflow-trigger
```

### Standard trace fields

The values below are made-up examples.

| Field | Description | Example |
|---|---|---|
| `trace_id` | Run identifier, 32 hexadecimal characters | `0123456789abcdef0123456789abcdef` |
| `session_id` | Conversation or session identifier | `session-example-001` |
| `user_id` | Pseudonymous operator identifier, not a name or email address | `operator-001` |
| `deployment` | Deployment label | `example-appliance` |
| `model` | Model used | `primary-model` |
| Input tokens | Tokens sent | `1500` |
| Output tokens | Tokens received | `500` |
| Cost | Estimated cost | Calculated from configured prices |
| Latency | Duration of the call | `2300 ms` |
| `tags` | Free-form labels | `["pilot"]` |

## 4. Trace IDs across components

The examples in this section are patterns. `tool_proxy` and `memory` stand for your own client code.

### LangGraph

```python
config = {
    "configurable": {"thread_id": session_id},
    "metadata": {"trace_id": trace_id, "deployment": "example-appliance"},
    "tags": ["agent"],
}
result = graph.invoke(inputs, config=config)
```

### Tool Proxy

```python
tool_result = tool_proxy.call(
    tool_name="read_ticket",
    params={"ticket_id": "EXAMPLE-1"},
    context={"trace_id": trace_id, "session_id": session_id},
)
```

The Tool Proxy should record the tool name, the policy decision, the approver where there is one, the result status, and the duration.

### n8n

```python
requests.post(
    "https://n8n.example.com/webhook/<workflow-path>",
    json={"action": "compact", "session_id": session_id},
    headers={"X-Trace-ID": trace_id, "Authorization": f"Bearer {webhook_token}"},
    timeout=30,
)
```

n8n does not add this header to later calls by itself. Each workflow must read it and pass it on.

### Memory layer

Record each memory read and write as a span with the trace ID, the namespace, and the memory class. Do not put the memory content in the span if it may hold personal or client data.

## 5. Cost and token reporting

### LiteLLM cost tracking

LiteLLM knows the prices of many hosted models. Set prices yourself for local models or special contracts:

```yaml
model_list:
  - model_name: local-model
    litellm_params:
      model: ollama/<model-name>
      api_base: http://ollama:11434
      input_cost_per_token: 0.0    # replace with your own rate
      output_cost_per_token: 0.0   # replace with your own rate
```

### Budgets

```yaml
litellm_settings:
  max_budget: <amount in USD>
  budget_duration: 30d
```

The proxy needs a database to track spend against a budget. LiteLLM can also set budgets for single keys and teams. Test what callers see when a budget is used up before relying on it.

### Useful charts

- Token usage by model.
- Cost by day and by deployment.
- Error rate by model.
- Latency percentiles.

## 6. Redaction expectations

Do not trace raw secrets, credentials, or client-identifiable data.

| Data type | Action |
|---|---|
| API keys, credentials, tokens | Never place in prompts; remove before traces are sent |
| Personal data | Remove or pseudonymise before traces are sent |
| Full prompt and response content | Turn off for sensitive deployments |
| Tool output | Remove sensitive fields in the Tool Proxy |

### LiteLLM

```yaml
litellm_settings:
  turn_off_message_logging: true
```

This stops LiteLLM from sending prompt and response content to its callbacks. Request metadata such as spend is still sent, so metadata must not hold sensitive values either.

### Other senders

The LiteLLM setting does not cover spans sent by the agent, the Tool Proxy, or n8n. Apply [masking in the Langfuse SDK](https://langfuse.com/docs/observability/features/masking) or remove the data before it is sent. Check the result by sending a test run with fake secrets and searching for them in Langfuse.

### Prompt management

- Store prompt templates in Langfuse, not filled prompts.
- Use variables such as `{{ticket_id}}` rather than real values.

## 7. Trace-driven evaluation

### Offline evaluation with Promptfoo

1. Select traces in Langfuse by tag, date, or score.
2. Remove personal and client data, then save the input and expected result as test cases.
3. Run the regression tests:

```yaml
# promptfooconfig.yaml
prompts:
  - file://prompts/agent-prompt.md
providers:
  - openai:chat:<model-name>
tests: file://evals/reviewed-cases.yaml
```

See the [Promptfoo baseline](../evaluation/promptfoo-baseline.md) for the minimum suite.

### Online scores

```python
langfuse.create_score(
    trace_id=trace_id,
    name="policy_check",
    value=score,              # result of your own check
    data_type="NUMERIC",
    comment="Result of the automated policy check",
)
```

### Metrics to track

| Metric | Description |
|---|---|
| `accuracy` | Share of reviewed outputs judged correct |
| `policy_check` | Share of runs with no policy violation |
| `latency_p95` | 95th percentile response time |
| `cost_per_run` | Average cost per agent run |
| `tool_success_rate` | Share of tool calls that succeed |
| `fallback_rate` | Share of calls that used the fallback model |

Set targets for each deployment after recording a baseline. This blueprint gives no targets, because none have been measured.

## 8. Alerting

Langfuse v4 has built-in [alerts](https://langfuse.com/docs/observability/features/alerts) on metrics such as cost, latency, count, and scores. They can notify Slack, PagerDuty, GitHub Actions, or a webhook. Treat webhook addresses as secrets.

The conditions below are starting points to adjust, not tested thresholds.

| Alert | Example condition | Severity |
|---|---|---|
| Cost spike | Daily cost is twice the recent average | Warning |
| Error rate | Share of failed generations is above the agreed limit | Critical |
| Latency | P95 latency is above the agreed limit | Warning |
| Trace volume drop | Far fewer traces than normal for the time of day | Critical |
| Budget | Spend passes an agreed share of the budget | Warning |
| Fallback use | Fallback model use is above the agreed limit | Warning |

If n8n or another scheduler checks metrics instead, use the [Metrics API v2](https://langfuse.com/docs/metrics/features/metrics-api). The older `/api/public/observations` and `/api/public/metrics` read endpoints return `404` on a new v4 deployment.

An alert inside Langfuse cannot report that Langfuse itself is down. Monitor its containers and health from outside.

## 9. Minimal dashboards

### Single run

For one agent run, an operator should be able to see:

1. the spans in order, with latency;
2. model calls, with token usage and cost;
3. tool calls, with the policy decision and result;
4. memory reads and writes;
5. evaluation scores;
6. deployment, session, and tags.

### Monthly review

1. Cost by deployment.
2. Token usage over time.
3. Use by model.
4. Error rate over time.
5. Sessions with the highest cost.
6. Evaluation scores over time.

## 10. Validation checklist

- [ ] All six Langfuse parts healthy, and the UI reachable over HTTPS.
- [ ] Compose refuses to start when a secret is missing.
- [ ] A successful and a failed model call both appear in Langfuse.
- [ ] One trace links the agent, LiteLLM, the Tool Proxy, and n8n.
- [ ] Cost matches a provider invoice or a manual calculation for a sample of calls.
- [ ] A test run with fake secrets leaves none of them in the traces.
- [ ] Storage growth and deletion planned.
- [ ] Budget behaviour tested.
- [ ] Each alert fired once in a test.
- [ ] PostgreSQL, ClickHouse, and object storage restored from backup in a test.

## 11. Risks and trade-offs

| Risk | Mitigation |
|---|---|
| Langfuse is unavailable | Confirm that model calls continue without it; monitor it from outside |
| Trace volume grows without limit | Plan storage; sample high-volume workloads; delete old data |
| Traces are lost without a visible error | Alert on trace volume and check the LiteLLM logs for callback errors |
| Sensitive data in traces | Turn off message logging, mask at the source, and test with fake secrets |
| Operating six services is too much for a small site | Consider managed databases or Langfuse Cloud, after checking data location rules |
| Upstream changes break the configuration | Pin exact versions and read the release notes before an upgrade |

## References

- [Langfuse self-hosting](https://langfuse.com/self-hosting)
- [Langfuse version compatibility](https://langfuse.com/self-hosting/upgrade/versioning)
- [LiteLLM Langfuse integration](https://docs.litellm.ai/docs/observability/langfuse_integration)
- [LiteLLM proxy logging](https://docs.litellm.ai/docs/proxy/logging)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Promptfoo documentation](https://www.promptfoo.dev/docs/intro/)
- [Memory, observability and evaluation](../memory-observability-evals.md)
