# Story and decisions, stage by stage

Each stage has four parts: **What I did**, **Why**, **Alternatives and trade-offs**, and **If they push back**. Corrections from file 00 are already applied here.

## Commit timeline (use it to tell the story in order)

| Date | Commit | Stage |
|------|--------|-------|
| 29 Oct | `c8a3cd7` Scaffold solution and projects | 6, 7 (phase 0) |
| 29 Oct | `9c4acbd` Data and error models, extended OpenAPI | 5, 7 (phase 1) |
| 29 Oct | `b27212b` Company service and upstream integration | 2, 3, 4, 7 (phase 2) |
| 29 Oct | `0b05a33` Endpoint and exception handler | 5, 7 (phase 3) |
| 29 Oct | `ebaddf7` README update | 7 (phase 5) |
| 30 Oct | `8333d52` Thought process document | all |
| 30 Oct | `bf23fce` Tests for parser, service, endpoints | 4, 7 (phase 4) |
| 30 Oct | `9d235ec` Dockerise | 7 (phase 5) |
| 30 Oct | `39ca144` CI workflow | 7 (phase 6) |

The order is itself a talking point: contract first (models and spec), then the integration, then the HTTP surface, then tests and packaging. Be honest that tests followed the code.

---

## Stage 1: Framing the problem

**What I did.** Read the brief ([README.md](../../README.md)) and the three supplied specs before writing code, and extracted constraints.

**The brief, in my words.**

* Receive a request, call the static XML service, transform, return JSON matching `openapi-companies.yaml`.
* "Ensure the application code handles errors from the xml service appropriately" and "is tested appropriately".
* They also want me to explain how I built it, how I would deploy it, and how it is documented. So the evaluation is as much about reasoning and communication as about code. That is why the presentation document exists.

**Constraints I extracted.**

| Constraint | Source | Consequence |
|------------|--------|-------------|
| `id` is an integer, three fields, no `Data` wrapper | `openapi-companies.yaml` | Needs a real mapping, not a pass-through |
| One XML shape: root `Data` with `id`, `name`, `description` | `1.xml`, `2.xml`, `openapi-xml.yaml` | A small typed model is enough |
| Only a 404 is defined for failure | `openapi-companies.yaml` | Every other failure needs a decision I must justify |
| Path `id` is `number` in both specs | both specs | Allows `1.5`, which cannot exist upstream; see stage 5 |

**If they push back: "Why did you not just ask us about the unclear parts?"** The brief is a take-home with a deadline, so I recorded each ambiguity as an explicit decision with a reason (that is what stages 3 and 5 are). In a real project I would raise the 404 and path type questions with the API owner.

---

## Stage 2: Choosing the transformation approach

### What I did

Parse the XML with a hardened `XmlReader`, deserialise into a small typed class ([XmlCompany.cs](../../src/CompanyApi/Services/XmlCompany.cs)), validate required fields, then map to a separate output record ([CompanyResponse.cs](../../src/CompanyApi/Models/CompanyResponse.cs)). The parser is a pure static function ([XmlCompanyParser.cs](../../src/CompanyApi/Services/XmlCompanyParser.cs)).

### The options

| Option | Strengths | Why I rejected it |
|--------|-----------|-------------------|
| **Generic XML-to-JSON converter** (for example Json.NET `JsonConvert.SerializeXmlNode`) | Few lines, works for any shape | Emits `"1"` as a string, keeps the `Data` root, so output does not match the contract. No validation: a missing `<id>` silently yields wrong JSON. Hands untrusted input to a general parser with more behaviours to reason about. |
| **Typed model** (chosen) | Integer coercion, required-field checks, failure is explicit, trivially unit-testable, small change if upstream evolves | More code than a converter, and it is coupled to one shape (acceptable: there is one shape) |
| **XSLT or XPath to JSON** | Declarative | .NET supports only XSLT 1.0 and cannot output JSON; extra moving parts; harder to unit test and debug |
| **Gateway transformation** (for example API Management policy) | No application code | The exercise asks for application code, tests, and error handling in code. Business logic in gateway policy is also harder to test and version |
| **Manual `XDocument` / LINQ to XML** | No reflection, explicit control, AOT friendly | Plausible alternative. More hand-written null handling than attributes. I would pick it if trimming or native AOT mattered |

### Decisions the code makes that the document never stated

* `id` is required and must be an `int`. Missing, blank, non-numeric, or overflowing gives an invalid-response error.
* `name` is required and must not be blank (`IsNullOrWhiteSpace`). Missing gives an invalid-response error.
* `description` is optional. If the element is absent it is `null` and omitted from the JSON. If present but empty it is returned as `""`. Both are covered by tests.
* Extra elements are ignored (tolerant reader). A wrong root element fails.
* Whitespace around values is tolerated (`<id> 7 </id>` parses), because XML integer parsing trims.

**The principle:** be strict about the fields the contract needs, tolerant about everything else.

### Why a separate output model

`XmlCompany` mirrors the upstream (nullable members so absence is detectable). `CompanyResponse` mirrors our contract (non-nullable `Id` and `Name`). Keeping them separate means upstream changes (renamed element, new field) are absorbed in one mapping place and cannot leak into our public contract.

### If they push back

* **"Is XmlSerializer a good idea?"** It is fine for a fixed, trusted-shape type: it has no polymorphic type loading, so none of the gadget risks of binary or type-name-driven serialisers. Costs: reflection and runtime code generation (small startup cost, not trimming or AOT friendly). The `XmlSerializer` instance is created once and stored in a static field, which matters because constructing serialisers repeatedly is expensive.
* **"Why not System.Text.Json on converted XML?"** There is no built-in XML-to-JSON step, so I would still need a parser.
* **"What if the upstream adds a namespace?"** The root would no longer match, deserialisation throws `InvalidOperationException`, the parser maps it to an invalid-response 502. That is deliberate: we fail loudly instead of returning partial data.

---

## Stage 3: Interpreting the observed upstream behaviour

I ran `curl` against the live upstream rather than assuming.

| Observation | Consequence |
|-------------|-------------|
| Unknown ids (0, 3) return HTTP 404 | Map to the spec's own 404 `Error` body |
| 404 body is plain text `404: Not Found` | Branch on status code only, never parse the body |
| Trailing `%` in zsh | zsh marker for a missing final newline, not part of the body |
| Content type is `text/plain; charset=utf-8`, even for 200 | Do not require an XML content type |
| `servers` URL in the XML spec includes `/blob/main` | That is a github.com web path, not a raw path. Default to the working curl form from the README and keep it configurable (`Upstream:BaseUrl`) |

**Why this matters to say out loud.** It shows you tested assumptions against reality, and that the spec and the real behaviour disagreed on at least two points (content type and server URL).

**Subtle point to volunteer.** Because upstream 404 means "no such company" and I do not parse the body, a misconfigured base URL also produces 404s that look legitimate. That is the cost of mapping upstream 404 to a business answer. Mitigations: validate configuration at startup (done: `[Required, Url]`, `ValidateOnStart`), alert on 404 spikes, add a canary check.

---

## Stage 4: Security reasoning

The service accepts input from the caller and from the upstream, and both are untrusted.

| Threat | Control | Where | Test |
|--------|---------|-------|------|
| Path traversal / URL manipulation via `id` | Parse to `int` first, build `"{id}.xml"` from the integer | [CompanyEndpoints.cs](../../src/CompanyApi/Endpoints/CompanyEndpoints.cs), [CompanyService.cs](../../src/CompanyApi/Services/CompanyService.cs) | `..%2F..%2Fsecret`, `1.xml`, `1.5`, `-1`, `abc` never reach the upstream; request URI is exactly `.../xml-api/1.xml`; query string not forwarded |
| SSRF (caller steering the request) | Host is configuration only; caller controls one integer | `UpstreamOptions.BaseUrl` | Exact-URL test |
| Upstream open redirect to internal host | `AllowAutoRedirect = false`; any 3xx is non-200, so it becomes 502 | [Program.cs](../../src/CompanyApi/Program.cs) | 302 maps to 502 (but see the gap in file 00) |
| XXE (external entities read local files or call out) | `DtdProcessing.Prohibit`, `XmlResolver = null` | [XmlCompanyParser.cs](../../src/CompanyApi/Services/XmlCompanyParser.cs) | `file:///etc/passwd` payload rejected; separate test proves a real temp file's contents never appear in the exception |
| Billion laughs (entity expansion) | Same: DTD prohibited, so entities cannot be declared | Same | Nested-entity payload rejected |
| Memory exhaustion (huge document) | 4-byte-per-character bounded read, then exact `MaxCharactersInDocument` | `ReadBoundedAsync`, parser settings | Over-limit tests at both layers |
| Slow upstream ties up threads | 10 s linked-token timeout covering headers and body | `CompanyService` | Never-responds and stalls-after-headers tests |
| Information leak | Fixed generic messages; full exception only in logs | [ApiExceptionHandler.cs](../../src/CompanyApi/Middleware/ApiExceptionHandler.cs) | 500 response does not contain the secret text |
| Reading attacker-influenced bodies | Never read the body of non-200 responses | `CompanyService` | No dedicated test |
| Container compromise | Non-root user, diagnostics off, hardened run options in the deployment guide | [Dockerfile](../../Dockerfile), deployment guide | CI container smoke test |

**Say this clearly:** XXE protection comes from *prohibiting DTDs*, not from limits on expansion. A DOCTYPE of any kind throws. That is the strongest, simplest control, and there is no legitimate DTD in this payload.

**Defence in depth.** In current .NET `XmlReaderSettings` already defaults to `DtdProcessing.Prohibit` and no resolver. I set both explicitly so a copy-paste, a library upgrade, or a future "temporary" tweak cannot silently weaken it, and so a reviewer sees the intent.

---

## Stage 5: Designing the error contract

### Decisions

* **Reuse the spec's `Error` schema** (`error`, `error_description`) rather than introducing problem details (RFC 9457, which replaced RFC 7807). The supplied spec already defines one error shape for 404, so a second shape would make clients handle two.
* **Stable machine-readable codes** in [ErrorCodes.cs](../../src/CompanyApi/Models/ErrorCodes.cs): `invalid_id`, `company_not_found`, `upstream_unavailable`, `upstream_invalid_response`, `upstream_timeout`, `internal_error`. Clients branch on codes, humans read descriptions.
* **Additive copy of the spec** at [openapi-companies-extended.yaml](../../openapi-companies-extended.yaml). The original and `xml-api/openapi-xml.yaml` are untouched (the history confirms only the original author committed to them).
* **Snake_case via `[JsonPropertyName]`.** ASP.NET's default JSON naming would give `errorDescription`; the spec says `error_description`.

### Why the path `id` is an integer in the copy

The original types path `id` as `number` but `Company.id` as `integer`. Under `number`, `/companies/1.5` is a valid request by the spec, yet no such company can exist and the service answers 400. The copy uses `integer`, `int32`, `minimum: 0`, so the contract describes the real rule.

### Why "extended" and not "v2"

Route, version, and success response are unchanged. Only error responses are added and one parameter is tightened. Calling it v2 would suggest a breaking change.

### Status code reasoning

| Status | When | Reasoning |
|--------|------|-----------|
| 200 | Valid document | |
| 400 | Id is not a plain non-negative integer | Client error. Rejected before any upstream call |
| 404 | Upstream says 404 | The company does not exist |
| 502 | Upstream returned another status (500, 503, 429, 3xx), could not be reached, or sent an invalid or oversized document | We are a gateway; the upstream misbehaved |
| 504 | Timeout | Classic gateway timeout |
| 500 | Anything else | A defect in this service. Logged as an error. Generic message |

**Details worth knowing.**

* Id `0` is forwarded to the upstream so the upstream stays the source of truth. The upstream 404s, we return 404.
* Caller cancellation is not mapped to 504. The `catch` has a filter `when (!cancellationToken.IsCancellationRequested)`, so only our own timeout becomes `UpstreamFailureKind.Timeout`.
* One `UpstreamException` with a `Kind` enum carries the category from the service to a single global handler. The handler switch pattern-matches on `Kind`.
* Upstream failures are logged as warnings and unexpected exceptions as errors. That split makes alerting meaningful: errors page someone, warnings are trend data.

### If they push back

* **"Why 502 for a 429 or 503?"** Simple, honest default. Improvement: 503 with `Retry-After`, plus retries with backoff.
* **"Why not 503 for unavailable?"** 502 means "I am healthy, my dependency gave a bad answer", which is exactly the situation. 503 means "I cannot serve right now".
* **"Is leaving out `description` correct?"** The spec lists three properties and marks none required. Omitting an absent optional value is the least surprising JSON. An alternative is `null`, but then clients must handle null where the spec says `string`.

---

## Stage 6: Choosing the language and conventions

I chose .NET because it is my strongest platform for this kind of service and the brief says any language. Be ready to say whose conventions (see file 00, correction 10).

* **Build:** `net10.0`, nullable and implicit usings, `TreatWarningsAsErrors`, XML documentation generated, all set once in [Directory.Build.props](../../Directory.Build.props). Warnings-as-errors acts as a cheap quality gate in CI and in the Docker build.
* **Code style:** file-scoped namespaces, primary constructors (`CompanyService(HttpClient, IOptions<UpstreamOptions>)`), `src/` layout.
* **Tests:** xunit with NSubstitute, `GivenContext_WhenAction_ExpectedResult`, Arrange/Act/Assert.
* **Web API:** minimal APIs with `TypedResults`, a global `IExceptionHandler`, `CancellationToken` everywhere, built-in OpenAPI (`Microsoft.AspNetCore.OpenApi`).
* **Not delivered:** a `.http` file (the plan and README say there is one).

---

## Stage 7: Structuring the plan

| Phase | Theme | Why there | What actually happened |
|-------|-------|-----------|------------------------|
| 0 | Scaffold | Everything depends on it | `c8a3cd7` |
| 1 | Contract and models | Fix output and error shapes before logic | `9c4acbd` |
| 2 | Upstream integration | Core logic and the riskiest part | `b27212b` |
| 3 | HTTP surface | Needs the service | `0b05a33` |
| 4 | Tests | Planned alongside each unit | **One commit after phase 3** (`bf23fce`) |
| 5 | Packaging and docs | Independent of 4 | README, Dockerfile, deployment guide |
| 6 | Verification | End-to-end contract and container check | CI workflow with container smoke test |

### Design choices inside the phases (with the reason you can give)

* **Parser is a static pure function.** No dependencies, so tests are plain input and output, with no mocks.
* **Service returns `null` for not found, not an exception.** Not found is an expected outcome, not an exceptional one. Exceptions are reserved for failures.
* **One `UpstreamException` with a kind.** Keeps the handler small and the mapping in one place; avoids exception type explosion.
* **`id` binds as `string`.** If the route used `int id`, a bad value would produce the framework's default error body, not our JSON `invalid_id`. Binding as string lets the endpoint produce the contract's error.
* **No try/catch in endpoints.** The global `IExceptionHandler` maps and logs once.
* **`/healthz` is liveness only.** If it called GitHub, a GitHub outage would mark every instance unhealthy and trigger restarts that cannot help.
* **Options with `ValidateDataAnnotations().ValidateOnStart()`.** A bad value stops the container at startup with a clear log line, rather than failing on the first request.
* **`IHttpClientFactory` typed client.** Pooled handlers with rotation, DNS refresh, and testability through a replaceable primary handler.

### Defending "tests came after"

> I planned tests alongside each unit and I should have committed them that way. In practice I built the core with the plan's design in mind, then wrote tests in one pass. The structure that makes testing cheap (pure parser, injectable handler, interface for the service) was designed up front, which is why the test suite came together fast and found no design changes. If this were a team repository I would split that commit by unit and, for the parser, write the failing XXE and malformed-input cases first.

Do not claim TDD. Claim testable design.

---

## Stage 8: Scope boundaries

Deliberately **not** built, with reasons you can state in one sentence each:

| Item | Why not now | How I would do it |
|------|-------------|-------------------|
| Retries and circuit breaker | Brief asks for appropriate error handling, not resilience; retries add behaviour that needs tuning | `Microsoft.Extensions.Http.Resilience` (Polly v8): retry on 5xx and timeouts with jitter, circuit breaker, per-attempt timeout |
| Short-TTL cache | Upstream is static; would help availability and rate limits but adds staleness decisions | `HybridCache` or `IMemoryCache`, 30-60 s TTL, shorter negative-cache for 404, serve stale on upstream error |
| OpenTelemetry | Needs a backend to be meaningful | See below |
| Rate limiting and authentication | Belongs at the gateway; out of scope for the exercise | API Management or Front Door in front; `AddRateLimiter` in app as defence in depth |
| Contract publishing | No consumers yet | See "contract strategy" in file 03-D |

### OpenTelemetry

* **Gives:** server span per request named by route template, client span per upstream call (status, duration), runtime and HTTP metrics, log correlation by trace id, optional counter of upstream failures by kind.
* **Code change:** `Program.cs` plus package references. The `/healthz` path is filtered from tracing.
* **Prerequisites:** an OTLP backend (optionally behind a Collector), `OTEL_EXPORTER_OTLP_ENDPOINT` and matching protocol, credentials from a secret store, `OTEL_SERVICE_NAME` and resource attributes, a deliberate sampling decision.
* **Docker:** all configuration is environment variables, so the `Dockerfile` does not change.
* **Verify locally:** run an OTLP receiver, call ids 1, 0, and `abc`, confirm traces, stop the receiver and confirm requests still succeed (telemetry must never break the request path).
* **On Azure:** the Azure Monitor OpenTelemetry distro exports to Application Insights without a Collector.

The contract-strategy section of the presentation is expanded in [03-deep-dives.md](03-deep-dives.md#d-openapi-governance-and-contract-strategy).
