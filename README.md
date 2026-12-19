# Dash0 Semantic Conventions

This repository contains the semantic conventions for [Dash0](https://www.dash0.com).
The conventions are defined using the [OpenTelemetry Weaver](https://github.com/open-telemetry/weaver) registry format.
They build on top of the [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/).

The full registry documentation is published at [dash0hq.github.io/dash0-semantic-conventions](https://dash0hq.github.io/dash0-semantic-conventions/).
This is a temporary location; the content will be merged into the [Dash0 Docs](https://docs.dash0.com) in a future release.

## Conventions

### Attributes

- **Resource** — Resource identity and classification: `dash0.resource.id`, `dash0.resource.hash`, `dash0.resource.name`, `dash0.resource.type`.
- **Integration** — Telemetry collected by a Dash0 cloud integration: `dash0.integration.id`, `dash0.cloud.tags.<key>`.
- **System Package** — The Dash0 system package that instrumented the process: `dash0.package.name`, `dash0.package.version`.
- **Operation** — Operation naming and typing: `dash0.operation.name`, `dash0.operation.type`.
- **Span** — Span identity: `dash0.span.name`, `dash0.span.type`.
- **Trace Origin** — Trace origin classification and context: `dash0.trace.origin.type`, `dash0.trace.origin.web.session.id`, `dash0.trace.origin.web.event.id`, `dash0.trace.origin.synthetic_check.check_id`, `dash0.trace.origin.synthetic_check.attempt_id`, `dash0.trace.origin.synthetic_check.follow_redirect`.
- **Log** — Log enrichment: `dash0.log.message`, `dash0.log.pattern`, `dash0.log.ai.attributes_inferred`, `dash0.log.ai.message_inferred`, `dash0.log.ai.severity_inferred`.
- **Span Event** — Span event conversion: `dash0.span_event.converted`.
- **Spam Filter** — Spam filter attribution: `dash0.spam_filter.id`.
- **OTLP Field Mappings** — Dash0-specific mappings of OTLP protocol fields to queryable attributes: `otel.trace.id`, `otel.span.id`, `otel.parent.id`, `otel.span.name`, `otel.span.kind`, `otel.span.status.code`, `otel.span.status.message`, `otel.span.event.name`, `otel.log.body`, `otel.log.severity.number`, `otel.log.severity.range`, `otel.log.severity.text`, `otel.metric.name`, `otel.metric.type`, `otel.metric.unit`, `otel.metric.overflow`.

### Events

- **Deployment Event** (`dash0.deployment`) — Marks the deployment of a service version to an environment. Emitted once per deployment from CI/CD pipelines (e.g., a GitHub Action).

### Metrics

- **Tracing** (`dash0.spans`, `dash0.spans.duration`, `dash0.span.events`) — Span counts, duration distributions, and span event counts.
- **Logging** (`dash0.logs`) — Log record counts.
- **Metrics** (`dash0.metrics.datapoints`, `dash0.metrics.timeseries`) — Metric data point counts and distinct time series counts.
- **Resources** (`dash0.resources`) — Resource counts and resource-related attributes like `dash0.resource.id`.
- **RED Metrics** (`dash0.spans.red`) — Pre-aggregated Rate/Error/Duration exponential histogram over spans.
- **Website Monitoring** (`dash0.web.*`) — Web events, bounces, errors, page views, requests, sessions, users, and Core Web Vitals (CLS, INP, LCP).
- **GenAI** (`dash0.genai.*`) — GenAI conversation, chats, tool calls, tokens.
- **GenAI evaluations** (`dash0.gen_ai.evaluation.score`, `dash0.gen_ai.evaluation.label`) count successful customer evaluation verdicts by score or label.
- **Synthetic Checks** (`dash0.synthetic_check.*`) — Synthetic check runs and HTTP timing breakdowns (DNS, connection, SSL, request, response, total duration).
- **Alerting** (`dash0.check.*`, `dash0.issue.*`) — Check status, last status change, evaluation outcomes/values, and issue status.
- **Dash0 Operator** (`dash0.operator.manager.*`) — Kubernetes operator worker pools, reconcile counts, errors, and timing.
- **Spam Filters** (`dash0.spam_filters.*`) count the log records, spans, metric data points, web events, and profile samples dropped by spam filters, attributed per filter.
- **SLOs** (`dash0.slo.*`) record the target, success ratios, burn rates, and remaining error budget of each SLO, with its event counts, or with its checked value and minute counts for an SLO with `Timeslices` budgeting.
- **Automations** (`dash0.automations.*`) — Agent0 automation run counts and credit consumption, published into the triggering organization's own dataset.
