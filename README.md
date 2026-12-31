# VITAJU ContractGuard — API compatibility preview

**Documentation-only preview, based on private candidate V1.3.1. Not a live or downloadable API service.** No endpoint, executable, credentials, subscription, pricing or service availability is offered here.

## Why ContractGuard?

An API change can interrupt integrations when a parameter becomes mandatory, a response type changes, or an operation disappears. ContractGuard is designed to review two JSON OpenAPI descriptions before release and report scoped potential breaking changes, review items and uncertainty.

- Identify removed operations, newly required parameters, optional-to-required changes, and selected request/response schema changes.
- Distinguish an inherited path parameter becoming required at operation level from a truly new parameter, within the supported subset.
- Return machine-readable diagnostic categories and explicit uncertainty instead of a blanket compatibility verdict.

## Try the static walkthrough

[Example input](example-input.json) uses fictional OpenAPI documents to illustrate an optional query parameter becoming required. [Illustrative output excerpt](example-expected-output.json) shows the expected diagnosis. These are authored static examples, not a live API call, executable demo or third-party source excerpt. Follow the [10-minute reading walkthrough](WALKTHROUGH.md).

## What has been tested locally?

V1.3.1 passed 584/584 previously frozen, independently labeled synthetic comparison cases, 14/14 supplemental checks, and 11/11 earlier public-example/derived cases. A separate verified public release-pair check compared FINOS Open Resource Broker v1.11.0 and v1.12.0, unmodified OpenAPI document content. The single frozen case passed (HTTP 200 on private loopback): three added-operation review findings, zero scoped breaking findings, and an explicit aggregate UNKNOWN. This is not a compatibility certificate or proof about production behavior.

Three named open-source comparators were locally executed on the same earlier official oasdiff example pair: oasdiff 1.46.0, Atlassian OpenAPI Diff 0.24.1 and OpenAPITools openapi-diff 2.1.8. On this one case, ContractGuard identified five scoped breaking changes, oasdiff identified five, Atlassian reported one breaking removal, and OpenAPITools reported an incompatible contract with its own diagnostic detail. The results are case-specific, use the tools as configured in that test, and do not establish equivalent coverage, universal accuracy or broad competitor superiority. [Sources and testing limits](SOURCES.md).

## Supported boundary and limitations

The candidate compares a bounded structural subset of JSON OpenAPI 3.0/3.1, including selected simple local schema, request-body and parameter references. It does not fully validate OpenAPI or arbitrary schema semantics, ingest YAML directly, fetch external references, probe running servers, verify generated clients, or determine security-policy equivalence. References or unsupported semantics can remain UNKNOWN even if certain breaking findings are known. A clean scoped report does not certify compatibility; client testing and manual review remain necessary.

No production tenancy, external gateway, real customer outcome, proven market demand, uptime/SLA, pricing or commercial readiness has been established. This preview is documentation and feedback only.

## Feedback

Which change categories, migration guidance or review workflows would be useful? Please use only fictional, non-identifying examples; never submit confidential contracts, credentials or customer data. [Feedback / future trial interest](FEEDBACK.md) and [Notice](NOTICE.md).


## VITAJU product catalogue and current feedback

- [Explore all twelve VITAJU Guard previews](https://github.com/VITAJU-Nick/VITAJU-Nick#vitaju--guard-series).
- [Read the existing synthetic example](example-input.json). This is a documentation illustration, not a live API or customer result.
- [Share workflow feedback or documentation issues](https://github.com/VITAJU-Nick/contractguard-preview/issues). This is the current GitHub feedback route, superseding any earlier proposed or conditional route above.

Feedback is voluntary: tell us what workflow you would want to review and what outcome would help. Use invented examples only; never share customer records, private configurations, credentials or personal information.
