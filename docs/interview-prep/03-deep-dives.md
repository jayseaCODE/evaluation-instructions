# Deep dives

Sections A to G map to your stated focus areas: XXE and security, HttpClient and timeouts, minimal APIs, OpenAPI governance, Docker and Azure, plus resilience and the AI-workflow question.

---

## A. XXE and XML security

### Explain the attack in 30 seconds

XML lets a document declare **entities** in a DTD (`<!DOCTYPE ... [ <!ENTITY x SYSTEM "file:///etc/passwd"> ]>`). A parser that resolves them will read the file or fetch the URL and splice the content into the document (XXE, XML external entity). Two relatives:

* **Entity expansion (billion laughs):** nested internal entities that expand exponentially and exhaust memory.
* **External DTD fetch:** the parser makes outbound requests to attacker-chosen hosts (SSRF, data exfiltration through the URL).

### Why this applies here

The upstream is a trusted-looking static file today, but it is an external dependency. If it is compromised, redirected, or replaced by a malicious host through misconfiguration, the XML is attacker-controlled. Parsing untrusted XML with permissive settings is the vulnerability, regardless of today's source.

### What the code does

```csharp
var settings = new XmlReaderSettings
{
    DtdProcessing = DtdProcessing.Prohibit,
    XmlResolver = null,
    MaxCharactersInDocument = maxCharacters,
};
using var reader = XmlReader.Create(stream, settings);
company = Serializer.Deserialize(reader) as XmlCompany;
```

| Setting | Effect |
|---------|--------|
| `DtdProcessing.Prohibit` | Any `<!DOCTYPE` throws `XmlException`. No DTD means no entities and no external subset. This is the main control. |
| `XmlResolver = null` | Nothing can resolve an external URI even if something else enabled DTDs. Belt and braces. |
| `MaxCharactersInDocument` | Hard cap on document size at the parser |

Points to make:

* **Why prohibit, not ignore?** `DtdProcessing.Ignore` skips the DTD but then an entity reference such as `&x;` fails as undeclared. Prohibit fails fast and clearly at the DOCTYPE, which is easier to reason about and test.
* **Defaults vs explicit.** Current .NET defaults to Prohibit and a null resolver, but older .NET Framework defaults were unsafe (`DtdProcessing.Parse`, a resolver enabled). Being explicit protects against copy-paste into legacy code and signals intent in review.
* **Deserialise from the reader.** `XmlSerializer.Deserialize(Stream)` creates its own reader with its own defaults. Always pass a configured `XmlReader`.
* **Fixed type.** `XmlSerializer` for a fixed type has no type-name-driven polymorphism, so there is no deserialisation gadget risk of the kind seen with `BinaryFormatter` (removed in .NET 9).
* **Two-layer size defence.** `ReadBoundedAsync` stops buffering at `maxCharacters * 4` bytes (UTF-8 maximum) so a huge or endless body cannot exhaust memory before the parser sees it. The reader then enforces the exact character count.
* **Response header trust.** I do not trust `Content-Length` or `Content-Type`. The bounded read counts actual bytes. Using `Content-Length` as an early rejection is a possible optimisation, not a control.

### Tests that prove it

* `GivenExternalEntityPointingAtFile_...ThrowsInvalidResponse`: payload targeting `file:///etc/passwd`.
* `...DoesNotLeakFileContents`: writes a real temp file containing `TOP-SECRET-MARKER` and asserts the exception text does not contain it.
* `GivenNestedEntityExpansion_...`: a three-level expansion payload rejected.
* `GivenDocumentOverCharacterLimit_...` and `GivenBodyOverSizeLimit_...` (parser and service layers).
* Endpoint level: the XXE payload yields 502 `upstream_invalid_response` with a fixed message.

### Be honest about the limits

* The expansion test passes because DTDs are prohibited, not because an expansion cap was exercised. That is fine, it is the stronger control, but do not describe it as testing an expansion limit.
* Other XML-adjacent risks (XPath injection, XSLT) do not apply because the code uses neither.

### Wider security picture

| Area | Status |
|------|--------|
| Input validation | Integer-only id, before any I/O |
| Output | Fixed error strings, no stack traces, no upstream text |
| Transport | Outbound HTTPS by default. The `[Url]` attribute also accepts non-https URLs. Hardening: require https outside Development |
| Redirects | Disabled |
| Secrets | None needed. Deployment guide says to use the platform secret store if added |
| Container | Non-root, diagnostics off, read-only filesystem and dropped capabilities recommended |
| Supply chain | Actions pinned by SHA, Dependabot for actions, NuGet, Docker. No vulnerability scan in CI yet |
| Authentication, rate limiting | Out of scope; gateway responsibility |
| Dependency | Only `Microsoft.AspNetCore.OpenApi` in the API; test project has the usual xunit stack |

---

## B. HttpClient, timeouts, and cancellation

### Typed client with `IHttpClientFactory`

```csharp
builder.Services
    .AddHttpClient<ICompanyService, CompanyService>((sp, client) => { ... client.BaseAddress = ... })
    .ConfigurePrimaryHttpMessageHandler(() => new HttpClientHandler { AllowAutoRedirect = false });
```

Why the factory and not `new HttpClient()` per call or a static one:

* Creating a client per request exhausts sockets (TIME_WAIT). A single static client never refreshes DNS.
* The factory pools handlers and rotates them (default lifetime two minutes), giving connection reuse **and** DNS refresh. That is important behind a CDN like GitHub's.
* It is the standard hook for resilience handlers, logging, and test substitution.

Detail: replacing the primary handler with `HttpClientHandler` is fine (in modern .NET it wraps `SocketsHttpHandler`). Using `SocketsHttpHandler { AllowAutoRedirect = false }` directly gives access to pooling options such as `PooledConnectionLifetime`.

### Base address and the trailing slash

`new Uri(baseUri, "1.xml")` resolves relative to the **last segment**. `https://h/xml-api` + `1.xml` gives `https://h/1.xml`; `https://h/xml-api/` + `1.xml` gives `https://h/xml-api/1.xml`. Program.cs normalises to a trailing slash and the comment explains why. There is an exact-URL test.

### The timeout design

```csharp
using var timeout = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
timeout.CancelAfter(TimeSpan.FromSeconds(settings.TimeoutSeconds));
...
catch (OperationCanceledException ex) when (!cancellationToken.IsCancellationRequested)
    => throw new UpstreamException(UpstreamFailureKind.Timeout, ...);
```

Key ideas:

1. **One deadline for the whole exchange.** The same token governs sending, waiting for headers, and reading the body. A server that sends headers then stalls is still bounded. The test `GivenUpstreamStallsAfterHeaders_...` proves it.
2. **Linked token.** Cancels when either the timeout elapses or the caller disconnects.
3. **Distinguishing the two.** If the caller's token is cancelled, we let the exception propagate (the client has gone, nobody needs a 504). If it is not, the cancellation must have come from our timer, so it is a timeout.
4. **`ResponseHeadersRead`.** By default `GetAsync` buffers the entire body before returning. With `ResponseHeadersRead` we inspect the status first and stream the body ourselves, which is what makes the bounded read possible.
5. **`HttpClient.Timeout` default (100 s).** Still active. See the defect in file 00: the configured range allows up to 120 s. Fix by setting `client.Timeout = Timeout.InfiniteTimeSpan`, so there is exactly one timeout, or cap the range at 100.

### Why not `client.Timeout` alone?

It applies to the call up to headers when `ResponseHeadersRead` is used, not to the body read. It also surfaces as `TaskCanceledException`, so it cannot be told apart from caller cancellation without extra logic. A linked token you own is explicit and testable.

### How the failures map

| Cause | Exception from framework | Our kind | HTTP |
|-------|--------------------------|----------|------|
| DNS failure, connection refused, TLS error | `HttpRequestException` | Unavailable | 502 |
| Upstream 5xx, 429, 3xx | none (status check) | Unavailable | 502 |
| Slow upstream or stalled body | `OperationCanceledException` (timer) | Timeout | 504 |
| Caller disconnects | `OperationCanceledException` (caller token) | propagates | none useful |
| Bad XML, over-size, missing fields | `XmlException` / our check | InvalidResponse | 502 |
| Bug in our code | anything else | none | 500 |

### Test technique worth showing

A hand-written `HttpMessageHandler` subclass, not mocks. It can `Throw`, `NeverRespond` (awaits `Task.Delay(Infinite, token)`), and `StallBody` (a custom `Stream` whose `ReadAsync` never completes). Timeout tests set `TimeoutSeconds = 1` and finish in about one second.

---

## C. Minimal APIs, error handling, and OpenAPI

### Why minimal APIs here

* One endpoint, no need for controllers, filters, or model binding conventions.
* Less ceremony, fast startup, easy to read in one screen.
* `TypedResults` and `Results<...>` unions give compile-time-checked return types **and** accurate OpenAPI metadata for free.

When I would choose controllers or a structured vertical-slice layout: dozens of endpoints, heavy use of filters and model validation, teams used to MVC conventions. Minimal APIs scale fine with `MapGroup`, endpoint classes (as done here with `CompanyEndpoints.MapCompanies`), and endpoint filters.

### The id binding choice

If the handler took `int id`, a bad value would produce the framework's default 400 body (problem details or empty), not the contract's `{error, error_description}`. Binding as `string` and parsing manually is the smallest way to own the error shape. Alternatives: a custom `IParsable` type, an endpoint filter, or a route constraint (`{id:int}` which would yield 404 for non-integers, wrong semantic).

### Global exception handling

* `IExceptionHandler` runs inside `UseExceptionHandler()`. Handlers are tried in registration order; returning `true` means handled.
* One place to log and one place to map. Endpoints stay free of try/catch, which keeps them readable and makes it impossible to forget a mapping.
* Pattern-matching on `UpstreamException { Kind: ... }` in a `switch` expression makes the mapping table easy to review and extend.
* Warnings for upstream faults, errors for our faults: alerts should page for the latter.

### Health checks

`/healthz` is registered with `AddHealthChecks()` with no checks, so it is purely liveness. Reasoning: an upstream outage should not restart our pods. If you wanted readiness, add a separate `/readyz` with a cheap, cached upstream probe, and think hard about whether unready instances help (they do not if the upstream is the shared failure).

### The generated OpenAPI document

`AddOpenApi()` plus `MapOpenApi()` in Development gives `/openapi/v1.json`. It is useful for development and as a verification input, but I verified it does **not** match the real contract (path `id` as string, `description` required but nullable). Section D explains why the YAML stays authoritative.

### Things the interviewer might ask about minimal APIs

* **Validation?** Done in the handler for one parameter. For richer input, endpoint filters or a library (FluentValidation, or .NET 10's built-in minimal API validation).
* **Versioning?** Route group prefix `/v1` today. `Asp.Versioning` for header or media-type versioning later.
* **DI lifetime of the service?** Typed client services are transient, injected per request.
* **Async all the way?** Yes, with `CancellationToken` flowing from `HttpContext.RequestAborted` through the service to the HTTP call.

---

## D. OpenAPI governance and contract strategy

### Starting point: the YAML is the contract

* [openapi-companies.yaml](../../openapi-companies.yaml): supplied, never edited.
* [openapi-companies-extended.yaml](../../openapi-companies-extended.yaml): the additive copy that documents errors and tightens the path id. It is the single source of truth for consumers.
* Generated `/openapi/v1.json`: a build and verification artefact, not for consumers.

### Why not publish the generated document

Verified drift:

| Aspect | YAML contract | Generated |
|--------|---------------|-----------|
| Path `id` | `integer`, `int32`, `minimum: 0` | `string` |
| `Company.id` | `integer` | `["integer","string"]` with a regex pattern |
| `description` | optional | `required`, type `["null","string"]` (but the service omits it when absent) |
| Examples | MWNZ and Other, plus error examples | none |

A contract that disagrees with behaviour is worse than no contract. Its useful role is **verification**: diff it against the YAML in CI.

### What governance would look like (proposal for discussion)

| Concern | Practice | Tooling |
|---------|----------|---------|
| Ownership | A named owner reviews every contract change (CODEOWNERS on the YAML) | GitHub CODEOWNERS |
| Style consistency | Lint every PR against a ruleset (naming, error shape, required descriptions, examples) | Spectral |
| Breaking changes | Block them in PRs by diffing against `main` | oasdiff (or openapi-diff) |
| Implementation matches contract | Run the container and validate responses against the YAML | Schemathesis, Dredd, or a custom test with an OpenAPI validator; also diff generated vs authored |
| Consumers | Generate typed clients from the YAML | Kiota (Microsoft) or NSwag, published as an internal NuGet package |
| Discovery | Central registry or portal | API Center (Azure), Backstage, or APIM developer portal |
| Evolution | Written versioning and deprecation policy | `Sunset` header (RFC 8594) and a `Deprecation` header (standardised as RFC 9745; confirm before citing) |

### What counts as breaking (answer for "when do we need /v2?")

**Breaking:** removing or renaming a field, changing a type (including integer to string), making an optional request input required, tightening validation so previously valid requests fail, changing a status code or an error `error` code that clients branch on, changing the meaning of a value.

**Additive (stay in v1):** new optional response fields, new endpoints, new error codes only if the contract told clients to tolerate unknown codes (so say so in the spec), loosening validation.

Consequence: clients must be **tolerant readers** (ignore unknown fields). That rule has to be written down for consumers.

A useful improvement to the extended YAML: declare `error` as an `enum` of the known codes, or document explicitly that new codes may appear. Either choice is a policy decision, which is the point of governance.

### Internal vs third-party consumers

| | Internal | Third party |
|---|----------|-------------|
| Spec | Same YAML | Same YAML |
| Distribution | Registry plus generated NuGet client | Public stable URL, developer portal (for example APIM) |
| Auth | Managed identity or internal tokens | `securitySchemes` in the spec, keys or OAuth, rate limits |
| Support | Contract tests on both sides, breaking-change check on PRs | Versioning and deprecation policy, sandbox or mock server, SDKs |
| Risk | Drift between teams | Accidental exposure, abuse, long-lived versions |

Public and internal specs are split only if internal-only operations exist. Otherwise the audiences differ in exposure and distribution, not in truth.

### Questions you wrote for them (keep them)

* Who owns the contract and reviews changes?
* What counts as a breaking change that forces `/v2`?
* When do public and internal documents split?
* Should the gateway or the service enforce authentication and rate limits?

Add one: **"Is the contract written first or generated from code here?"** It reveals their culture quickly.

---

## E. Docker, CI, and Azure

### Dockerfile choices

| Choice | Reason | Trade-off |
|--------|--------|-----------|
| Multi-stage (sdk to aspnet) | Small runtime image, no compilers shipped | |
| Restore layer first | Layer cache survives source edits | Needs the csproj and `Directory.Build.props` copied early |
| `--no-restore`, `UseAppHost=false` | Deterministic, smaller output | Runs with `dotnet CompanyApi.dll` |
| `USER $APP_UID` | Non-root. The base image defines the `app` user and `APP_UID` (since .NET 8) | |
| `ASPNETCORE_HTTP_PORTS=8080` | Non-root cannot bind 80 | Document the port |
| `DOTNET_EnableDiagnostics=0` | Disables diagnostic IPC | Override when you need `dotnet-trace` |
| No `HEALTHCHECK` | The runtime image has no curl or wget; orchestrators use HTTP probes | Plain `docker run` shows no health state |
| Tag not pinned by digest | Simpler | Pin by digest for reproducible builds. Dependabot's docker ecosystem can update it |

Options if asked to go further: chiseled (distroless) Ubuntu images for a smaller attack surface; image signing (cosign); SBOM; vulnerability scan (Trivy, Docker Scout) in CI before push.

### Configuration and 12-factor

All settings are environment variables (`Upstream__BaseUrl`, `Upstream__TimeoutSeconds`, ...). One image, many environments. Invalid values stop the container at startup. No secrets are needed today.

### CI/CD

What exists: build, test, container smoke test, test-result artifact, least privilege, pinned actions, Dependabot.

What I would add for delivery:

1. **Build once, promote.** Tag the image with the commit SHA, push to Azure Container Registry on `main`, deploy the **same** digest to each environment.
2. **Identity.** GitHub OIDC federated credentials to Azure, so no long-lived secrets in the repository. Container Apps pull from ACR with managed identity.
3. **Gates.** Vulnerability scan, contract checks (Spectral, oasdiff), optionally coverage and `dotnet format --verify-no-changes`.
4. **Environments.** GitHub Environments with approvals for production.

### Azure Container Apps (as written in the deployment guide)

* `az containerapp up --source .` builds from the Dockerfile and creates the environment and app; fine for a demo, replace it with a pipeline for real use.
* External HTTPS ingress, target port 8080, min 2 and max 5 replicas, `Upstream__TimeoutSeconds` env var.
* Probes against `/healthz` configured through YAML.
* Why Container Apps: stateless HTTP workload, scale to demand, revisions for traffic splitting and instant rollback, no cluster to operate. When AKS: you already run Kubernetes, need custom networking or sidecars. When App Service: simplest PaaS with slots, but the container story is less flexible.

Other Azure pieces to be able to name:

| Need | Service |
|------|---------|
| Public API front door, auth, rate limiting, developer portal | API Management (with Front Door or Application Gateway for WAF) |
| Secrets (none today) | Key Vault, referenced from Container Apps secrets |
| Telemetry | Application Insights via the Azure Monitor OpenTelemetry distro |
| Logs | Log Analytics workspace (Container Apps writes there) |
| Image storage | Azure Container Registry |
| Network isolation | VNet-integrated environment, egress via NAT or firewall if you need a fixed outbound IP |

### Deployment guide highlights to know

* Immutable version tags, never `latest`.
* Hardened run: `--read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges --memory 256m --cpus 0.5`.
* Kubernetes manifest: startup, liveness, and readiness probes on `/healthz`; `runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities.
* Keep `Upstream__TimeoutSeconds` below the gateway timeout so callers see our 504, not a generic gateway error.
* Alerts by status: a rise in 502 or 504 means the upstream, a rise in 500 means a defect.
* Claims in the guide that I could not verify (for example "about 30 MB of memory" and the exact Azure CLI flags) should be rehearsed as "measured locally" and "confirm against current docs", exactly as the guide itself says.

---

## F. Resilience and observability (the "what next" conversation)

### Order of investment (a defensible answer to "what is the first thing you would add?")

1. **Telemetry** (traces, metrics, structured logs). You cannot tune anything you cannot see.
2. **Timeouts and retries with jitter** on the GET (idempotent), through `AddStandardResilienceHandler()` from `Microsoft.Extensions.Http.Resilience`: rate limiter, total timeout, retry, circuit breaker, attempt timeout. Note it brings its own timeouts, so reconcile with `TimeoutSeconds`.
3. **Short-TTL cache** with stale-on-error. This protects us from upstream rate limiting and blips. Cache 404 for a shorter time. Use `HybridCache` (stampede protection) or `IMemoryCache`.
4. **Gateway-level auth and rate limiting**, plus `AddRateLimiter` in app.
5. **Contract checks in CI**.

### Retry cautions

Retries amplify load during an outage; use exponential backoff with jitter, cap attempts, and pair with a circuit breaker. Do not retry non-idempotent calls (not applicable here: it is a GET). Respect `Retry-After` for 429.

### Metrics worth having

* Request rate, latency histogram, and status class per route.
* Upstream call duration and failure count by `UpstreamFailureKind`.
* Cache hit ratio (if added).
* 404 ratio, to catch the misconfigured-base-URL case.

### SLO sketch

Our availability is bounded by GitHub's, unless cached. State that plainly: "we are a thin proxy, so our SLO is the upstream's unless we cache".

---

## G. The AI-workflow talking point

I cannot know how you actually worked, so this is a structure to fill in with the truth. Do not overclaim or understate.

**Why raise it yourself.** The repository is polished and thorough for a two-hour exercise, and interviewers increasingly assume AI assistance. Volunteering it, with specifics, shows honesty and judgement.

**A structure that works:**

1. **What I used it for.** Name the tool and the tasks (for example scaffolding, drafting documentation, generating test cases, reviewing for security gaps).
2. **What I decided myself.** The architecture (typed model, error contract, integer-first id), the scope cuts, the status code mapping. These are in the presentation and in the code.
3. **How I verified.** Ran the full test suite, ran the container, called the real upstream with curl, read every line I committed, checked claims against reality.
4. **An example where I overrode or corrected the tool.** Pick a real one. If you cannot recall one, that is a signal to review the code more closely before the interview.
5. **What I would do on a team.** Same practice: I own the code I commit, tests and CI are the safety net, and I would follow the team's policy on tools.

**Be ready for:** "Walk me through why `ReadBoundedAsync` multiplies by four" or "why did you disable redirects?". If you cannot explain a line, it is a liability. Use file 02 to be able to explain every file.

**Do not say:** "AI wrote it". **Do say:** "I used it as a pair, and I am accountable for every line."
