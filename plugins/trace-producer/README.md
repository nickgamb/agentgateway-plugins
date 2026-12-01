# TRACE Producer Plugin

Makes the gateway a [TRACE](https://github.com/GovOpsWG/GovOps) evidence
producer.

| Field | Value |
| --- | --- |
| Language | Rust |
| Description | Signs a `CAPABILITY_INVOKED` record for each MCP tool call the gateway mediates and submits it to a TRACE collector. |
| Status | Demo |

## Purpose

For each MCP tool call the gateway mediates, the plugin signs a
`CAPABILITY_INVOKED` record with the gateway's own Ed25519 key, links it into
the producer's hash chain, and submits it to a TRACE collector such as
[Janssen Lock](https://docs.jans.io/head/janssen-server/lock/trace/).

A record says which workload invoked which capability, through which
enforcement point, under which execution.

## Executions

The gateway starts an execution for each tool call. It is the execution's
authority, and it mints the execution id; an id the caller sends is never used.
It sends both on with the request, replacing any the caller sent:

| Header | Value |
| --- | --- |
| `Audit-Execution-Authority` | `executionAuthority` |
| `Audit-Trace-ID` | The execution id |

A policy server or tool that records under the same pair joins the gateway's
record in the collector. For a policy server called by an MCP guardrail, add
the two headers to the request headers the guardrail forwards.

## What is recorded

One record per `tools/call` request for which the tool returned a result.

| Record member | Value |
| --- | --- |
| `producer`, `producer_chain.producer_id` | `producerId` |
| `kid` | `kid`, or the key's RFC 7638 thumbprint (`sha256:<hex>`) |
| `trace.eat_profile` | `profile` (default `tag:jans.io,2026:trace-v1`) |
| `trace.trace_execution_id` | An id the gateway mints for the call, or `executionId` |
| `trace.execution_authority` | `executionAuthority` (default `enforcementPointId`) |
| `trace.subject.workload_id` | `workloadId` |
| `trace.event.invocation` | `action`, `resourceType`, and the outcome |
| `trace.event.enforcement_point_id` | `enforcementPointId` |
| `trace.event.tokens[]` | Issuer, type and `jti` of the verified JWT. Never the token. |
| `trace.event.mcp` | The MCP target and tool name |
| `parent_record_ids[]` | The record named by `authorizedBy`, when it has a value |

A call the gateway's own policy refused never reached the tool, and no record
is signed for it. With `recordFailures: true`, calls that returned an error or
no result are recorded with outcome `FAILURE`; a refused call cannot be told
from a failed one in the response, so it is recorded too.

## Configuration

Values marked CEL are expressions over the request, as in any gateway policy.

| Field | Required | Description |
| --- | --- | --- |
| `producerId` | yes | The producer's id, as registered with the collector. |
| `enforcementPointId` | yes | The enforcement point the records are signed for. |
| `signingKey` | yes | Ed25519 private key, PKCS#8 PEM: `{file: ...}`, `{env: ...}` or `{value: ...}`. |
| `workloadId` | yes | CEL. The workload that invoked the capability. Without a value no record is signed. |
| `collector.url` | yes | The collector's single-record ingestion endpoint. |
| `collector.tokenUrl` | yes | OAuth token endpoint (client-credentials grant). |
| `collector.clientId`, `collector.clientSecret` | yes | The producer's OAuth client. The secret is given like `signingKey`. |
| `collector.clientAuth` | no | `basic` (default) or `post`. |
| `collector.scope` | no | Default `https://jans.io/oauth/lock/trace.write`. |
| `collector.maxAttempts` | no | Submissions of one record before giving up. Default 8. |
| `collector.queue` | no | Records that may wait for the collector. Default 1024. |
| `kid` | no | Key selector. Default: the key's thumbprint. |
| `producerInstanceId` | no | This gateway instance. Default `$HOSTNAME`. |
| `producerVersion` | no | Signed, not interpreted. |
| `profile` | no | Default `tag:jans.io,2026:trace-v1`. |
| `executionAuthority` | no | The authority that scopes execution ids. Default: `enforcementPointId`. |
| `executionId` | no | CEL. Default: an id the gateway mints for each call. |
| `propagate` | no | Send the execution's authority and id on as headers. Default true. |
| `action` | no | CEL. Default `tools/call`. |
| `resourceType` | no | CEL. Default `mcp.tool`. |
| `tokenType` | no | Default `access_token`. |
| `authorizedBy.producerId`, `authorizedBy.recordId` | no | CEL. The decision record that authorized the call. |
| `authorizedBy.relationshipType` | no | Default `authorized`. |
| `includeMcp` | no | Default true. |
| `recordFailures` | no | Default false. |

Run the plugin after authentication (`order: Late`) so that `jwt` is set.

```yaml
apiVersion: enterpriseagentgateway.solo.io/v1alpha1
kind: EnterpriseAgentgatewayPolicy
metadata:
  name: trace-producer
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: mcp
  traffic:
    entPlugin:
      name: trace-producer
      order: Late
      config:
        producerId: research-gateway
        enforcementPointId: research/mcp-gateway
        signingKey: {file: /etc/trace-producer/producer.pem}
        workloadId: jwt.client_id
        collector:
          url: https://lock.example.com/jans-lock/api/v1/audit/trace
          tokenUrl: https://as.example.com/jans-auth/restv1/token
          clientId: research-gateway
          clientSecret: {env: TRACE_PRODUCER_CLIENT_SECRET}
```

## At the collector

The plugin logs what to register when it starts: the producer id, `kid`,
thumbprint and public key (a JWK).

- Register the public key for `producerId` with the event kind
  `CAPABILITY_INVOKED`.
- Give the OAuth client the collector's write scope and allow it to submit
  for `producerId`.
- Each gateway start begins a new chain. The collector must accept a chain
  from its first record, or each chain must be registered before use; the
  chain id is in the start-up log line.

## Delivery

Records are signed and submitted by one worker, in chain order, off the
request path. A response is never changed or delayed.

- A record is signed once. A retry sends the same bytes.
- No answer, `408`, `429` and `5xx` are retried with a doubling wait from 1 s
  to 5 min, honoring `Retry-After`. A `401` gets a new token once.
- A record the collector refuses, or that is given up, is logged and does not
  take a position in the chain.
- Records wait in memory. Records not yet submitted when the gateway stops are
  lost, and a full queue drops new records. Both are logged.

## Build And Run

From the repository root:

```sh
cargo build --release --manifest-path plugins/trace-producer/Cargo.toml
openssl genpkey -algorithm ED25519 -out producer.pem
agentgateway -f plugins/trace-producer/config.yaml
```

[`config.yaml`](./config.yaml) expects an MCP server on port 8000 and a TRACE
collector with its token endpoint on port 9000.
