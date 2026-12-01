# Code tour

Use this file to practise walking the interviewer through the code. Every path is relative to the repository root.

## The request lifecycle

```text
HTTP GET /v1/companies/{id}
   |
   v
ExceptionHandler middleware (ApiExceptionHandler)      <- catches anything thrown below
   |
   v
Routing -> CompanyEndpoints.GetCompanyAsync(string id, ICompanyService, CancellationToken)
   |   int.TryParse(NumberStyles.None)  --fail--> 400 invalid_id (no upstream call)
   v
CompanyService.GetCompanyAsync(int id, ct)
   |   linked CancellationTokenSource + CancelAfter(timeout)
   |   GET {BaseUrl}{id}.xml  (ResponseHeadersRead)
   |      404            -> return null            -> endpoint returns 404 company_not_found
   |      other non-200  -> throw UpstreamException(Unavailable)
   |      200            -> bounded read into MemoryStream (<= chars * 4 bytes)
   v
XmlCompanyParser.Parse(stream, maxChars)
   |   XmlReader (DTD prohibited, no resolver, char cap) -> XmlSerializer -> XmlCompany
   |   validate id and name -> CompanyResponse(id, name, description)
   v
200 {"id":1,"name":"MWNZ","description":"..is awesome"}

Failures thrown as UpstreamException / any other exception
   -> ApiExceptionHandler -> 504 | 502 | 500 with a fixed JSON Error body, logged
```

Practise this out loud as one continuous explanation. It should take about 90 seconds.

## Solution layout

```text
CompanyApi.sln
Directory.Build.props            shared build rules (net10.0, nullable, warnings as errors, XML docs)
Dockerfile, .dockerignore
.github/workflows/ci.yml         two jobs: build-and-test, container-image
.github/dependabot.yml           actions, nuget, docker, weekly
openapi-companies.yaml           supplied contract (untouched)
openapi-companies-extended.yaml  my additive copy with error responses
xml-api/                         supplied upstream spec and 1.xml, 2.xml
src/CompanyApi/                  the web API
src/CompanyApi.Tests/            xunit tests
docs/                            presentation, deployment guide, this folder
```

## Source files in the order I would present them

### 1. [Program.cs](../../src/CompanyApi/Program.cs): composition root

* **Options.** `AddOptions<UpstreamOptions>().Bind(...).ValidateDataAnnotations().ValidateOnStart()`. Invalid configuration fails the process at startup.
* **Typed HTTP client.** `AddHttpClient<ICompanyService, CompanyService>` registers `CompanyService` as the implementation of `ICompanyService` with its own `HttpClient`. The configure callback reads `BaseUrl` from options and forces a trailing slash, because a relative URI such as `1.xml` only resolves against the last path segment if the base ends in `/`. Without the slash `.../xml-api` would resolve to `.../1.xml`, dropping `xml-api`.
* **Primary handler.** `new HttpClientHandler { AllowAutoRedirect = false }` stops redirects.
* **Exception handling.** `AddExceptionHandler<ApiExceptionHandler>()` and `UseExceptionHandler()`. `AddProblemDetails()` is registered only because `UseExceptionHandler()` without a path refuses to start without it; the comment says so.
* **Health and OpenAPI.** `AddHealthChecks()` with `/healthz`; `MapOpenApi()` only in Development.
* **`public partial class Program;`** exposes the entry point so `WebApplicationFactory<Program>` can host it in tests.

Talking point: nothing here is clever. It is wiring, and each line has a reason.

### 2. [CompanyEndpoints.cs](../../src/CompanyApi/Endpoints/CompanyEndpoints.cs): HTTP surface

* `MapGroup("/v1/companies").WithTags("Companies")` then `MapGet("/{id}", ...)`. The version is in the route group, which matches the spec's server URL `/v1`.
* The handler returns `Results<Ok<CompanyResponse>, NotFound<ErrorResponse>, BadRequest<ErrorResponse>>`. This union type documents 200, 404, 400 in the generated OpenAPI automatically and makes it impossible to return something the signature does not declare.
* `.Produces<ErrorResponse>(500/502/504)` adds the statuses that are thrown by the handler, because the framework cannot infer them.
* `int.TryParse(id, NumberStyles.None, CultureInfo.InvariantCulture, out var companyId)` is the first security control (digits only).
* Calls the service, returns `NotFound` when `null`.

### 3. [ICompanyService.cs](../../src/CompanyApi/Services/ICompanyService.cs) and [CompanyService.cs](../../src/CompanyApi/Services/CompanyService.cs): upstream integration

Read this one slowly, it is the heart of the exercise.

1. `ArgumentOutOfRangeException.ThrowIfNegative(id)` guards the service as a public contract even though the endpoint already validates.
2. A `CancellationTokenSource.CreateLinkedTokenSource(cancellationToken)` with `CancelAfter(TimeSpan.FromSeconds(...))`. The token is linked to the caller's token so client disconnects also cancel.
3. The request URI is built from the integer with invariant culture: `new Uri($"{id}.xml", UriKind.Relative)`.
4. `GetAsync(..., HttpCompletionOption.ResponseHeadersRead, timeout.Token)`: return when headers arrive so we can check the status without buffering the body.
5. Status handling: 404 returns `null`; anything not 200 throws `UpstreamException(Unavailable)`. The message contains the status code for logs only.
6. For a 200, the body is read through `ReadBoundedAsync`, which copies into a `MemoryStream` and throws `InvalidResponse` once the byte count exceeds `maxCharacters * 4`. UTF-8 uses at most 4 bytes per character, so this is a safe upper bound on memory, and the XML reader enforces the exact character count afterwards.
7. `XmlCompanyParser.Parse` converts the stream to a `CompanyResponse`.
8. Exception mapping: `HttpRequestException` becomes `Unavailable`; `OperationCanceledException` becomes `Timeout` **only when the caller's token was not cancelled**.

Things the interviewer may probe:

* The timeout token covers connection, headers, **and** body reads, because the body read uses the same token.
* `await using var body` and `using var response` ensure disposal.
* The service is registered through the typed client, so it is transient and a new instance per request is cheap.

### 4. [XmlCompanyParser.cs](../../src/CompanyApi/Services/XmlCompanyParser.cs) and [XmlCompany.cs](../../src/CompanyApi/Services/XmlCompany.cs)

* A static `XmlSerializer` created once for `XmlCompany`, which has `[XmlRoot("Data")]` and nullable members with `[XmlElement(...)]`.
* `XmlReaderSettings { DtdProcessing = Prohibit, XmlResolver = null, MaxCharactersInDocument = ... }`.
* Deserialises **from the reader**, never from the raw stream, so the hardened settings apply.
* `XmlSerializer` wraps parse errors in `InvalidOperationException`, so the catch handles both `InvalidOperationException` and `XmlException`.
* Validation: `company?.Id is not { } id` (missing or unparsable), then blank name. Throws `UpstreamException(InvalidResponse)`.

### 5. [UpstreamException.cs](../../src/CompanyApi/Services/UpstreamException.cs) and [UpstreamOptions.cs](../../src/CompanyApi/Services/UpstreamOptions.cs)

* `UpstreamFailureKind`: `Unavailable`, `Timeout`, `InvalidResponse`. The exception message is for logs; it is never returned to callers.
* Options: `BaseUrl` (`[Required, Url]`), `TimeoutSeconds` (`[Range(1, 120)]`, default 10), `MaxDocumentCharacters` (`[Range(1_000, 1_000_000)]`, default 10,000). Environment variables use `Upstream__BaseUrl` style names.

### 6. [ApiExceptionHandler.cs](../../src/CompanyApi/Middleware/ApiExceptionHandler.cs)

* `IExceptionHandler` (introduced in .NET 8). `TryHandleAsync` logs first (warning for `UpstreamException`, error otherwise), then a `switch` expression picks the status and body, writes JSON, returns `true`.
* Returning `true` stops the default diagnostics output, which is why logging happens inside.
* Messages are constants. The inner exception goes only to the logger.

### 7. Models: [CompanyResponse.cs](../../src/CompanyApi/Models/CompanyResponse.cs), [ErrorResponse.cs](../../src/CompanyApi/Models/ErrorResponse.cs), [ErrorCodes.cs](../../src/CompanyApi/Models/ErrorCodes.cs)

* Records, immutable, value equality (the tests compare whole objects).
* `Description` has `JsonIgnore(WhenWritingNull)`. The attribute is applied with `[property: ...]` because it is a positional record parameter.
* `ErrorResponse` uses `JsonPropertyName` for snake_case.

## The tests ([src/CompanyApi.Tests](../../src/CompanyApi.Tests))

### Pyramid

| Layer | File | Approach | What it proves |
|-------|------|----------|----------------|
| Unit | [XmlCompanyParserTests.cs](../../src/CompanyApi.Tests/XmlCompanyParserTests.cs) | Pure input to output using the real `1.xml` and `2.xml` as fixtures | Parsing rules, validation, XXE, entity expansion, size cap |
| Component | [CompanyServiceTests.cs](../../src/CompanyApi.Tests/CompanyServiceTests.cs) | Real service, stub `HttpMessageHandler`, NSubstitute for options | Status mapping, exact upstream URL, timeouts, cancellation, size limit |
| Integration | [CompanyEndpointsTests.cs](../../src/CompanyApi.Tests/CompanyEndpointsTests.cs) | `WebApplicationFactory<Program>` in memory, stub upstream | Full HTTP behaviour: exact JSON, status codes, error bodies, health, OpenAPI, 404 and 405 |
| Live (opt-in) | [LiveUpstreamTests.cs](../../src/CompanyApi.Tests/LiveUpstreamTests.cs) | Real network, `[Trait("Category","Live")]` | The assumptions about the real upstream still hold |

### Support code

* [StubHttpMessageHandler.cs](../../src/CompanyApi.Tests/Support/StubHttpMessageHandler.cs): hand-written fake, not a mock library. It can respond, throw, never respond, or stall mid-body (via a custom `Stream`). It records requested URIs so tests can assert on the exact upstream call.
* [CompanyApiFactory.cs](../../src/CompanyApi.Tests/Support/CompanyApiFactory.cs): swaps the primary handler for the stub using `ConfigureTestServices`. If no stub is given, it hits the real upstream (used by the live tests).
* [Fixtures.cs](../../src/CompanyApi.Tests/Support/Fixtures.cs) and the csproj `Content Include` links: tests read the **same** `xml-api/1.xml` and `2.xml` the upstream serves, so there is no copy to drift.

### Highlights to mention

* Parser theories cover missing, non-numeric, empty, and overflowing `id`; missing and blank `name`; empty, malformed, and wrong-root documents.
* XXE has two tests: rejection, and a stronger one that writes a secret to a real temp file and asserts the marker never appears in the exception text.
* Service tests include a **stall after headers** case (a stream that never finishes), which proves the timeout covers the body, not just connection.
* Endpoint tests assert the **exact JSON string** `{"id":1,"name":"MWNZ","description":"..is awesome"}`, which catches casing, ordering, or wrapper regressions that object comparisons miss.
* Invalid-id tests assert both the 400 body and, separately, that the stub saw **zero** upstream requests.
* Test names follow `GivenContext_WhenAction_ExpectedResult` and read as documentation.

### Gaps to admit

* `AllowAutoRedirect = false` is not exercised (the stub replaces the handler).
* No test for the log output.
* No contract test comparing responses with `openapi-companies-extended.yaml`.
* No concurrency or load test.

### Running them

```bash
dotnet test CompanyApi.sln --filter "Category!=Live"   # 68 tests, about 2 s, no network
dotnet test CompanyApi.sln --filter "Category=Live"    # 4 cases, needs internet
```

## Configuration

| Setting | Default | Notes |
|---------|---------|-------|
| `Upstream:BaseUrl` | `https://raw.githubusercontent.com/MiddlewareNewZealand/evaluation-instructions/main/xml-api/` | Env var `Upstream__BaseUrl` |
| `Upstream:TimeoutSeconds` | 10 | Range 1-120 (see the 100-second `HttpClient` default caveat in file 00) |
| `Upstream:MaxDocumentCharacters` | 10,000 | Range 1,000-1,000,000 |
| `ASPNETCORE_HTTP_PORTS` | 8080 in the image | Non-root cannot bind port 80 |
| Local profile | `http://localhost:5143` | `launchSettings.json`, Development environment |

## Build, container, and CI at a glance

* **[Dockerfile](../../Dockerfile):** multi-stage. The restore layer copies only `Directory.Build.props` and the csproj, so it is cached until dependencies change. `dotnet publish` with `--no-restore` and `UseAppHost=false`. The final stage uses the ASP.NET runtime image, sets `ASPNETCORE_HTTP_PORTS=8080` and `DOTNET_EnableDiagnostics=0`, and runs as the non-root `app` user via `USER $APP_UID`. `.dockerignore` excludes tests, docs, and specs so they do not change the build context.
* **[ci.yml](../../.github/workflows/ci.yml):**
  * Triggers on push to `main` and pull requests to `main`.
  * `permissions: contents: read` (least privilege). Actions are pinned by commit SHA with version comments. Dependabot keeps them current.
  * `concurrency` cancels superseded PR runs but never a run on `main`.
  * Job 1: restore, build in Release (warnings are errors), test with `--filter "Category!=Live"`, then a guard step that fails if the TRX file has no `UnitTestResult` (a filter that matches nothing exits successfully, which would hide a broken run). Uploads the TRX as an artifact.
  * Job 2: build the image, start it, wait on `/healthz` with `curl --retry`, then call `/v1/companies/abc` and require 400. Chosen because it needs no outbound network, so it is not flaky.
* **[dependabot.yml](../../.github/dependabot.yml):** weekly updates for GitHub Actions, NuGet (`/src/*`), and Docker.
* **[deployment-guide.md](../deployment-guide.md):** eleven steps from green CI to rollback, with a Kubernetes manifest, a hardened `docker run`, and an Azure Container Apps example. It states the limits honestly (for example "confirm the options against current Azure CLI documentation").

Not in CI (be ready to say so): image push, vulnerability scanning, SBOM and signing, code coverage, formatting check, deployment.
