# Interview prep: index, agenda, and corrections

This folder expands [plan-thought-process-presentation.md](../plan-thought-process-presentation.md) into a study guide for the one-hour discussion. I reviewed all 10 of your commits, every source and test file, the Dockerfile, the CI workflow, and the deployment guide. I also ran the 68 tests (all pass), ran the API, and called the real upstream to check claims in the plan.

| File | Use it for |
|------|------------|
| 00 (this file) | Agenda, 60-second pitch, corrections to the presentation, things to own |
| [01-story-and-decisions.md](01-story-and-decisions.md) | The narrative, stage by stage, with alternatives and trade-offs |
| [02-code-tour.md](02-code-tour.md) | How a request flows through the code and tests, file by file |
| [03-deep-dives.md](03-deep-dives.md) | XXE and XML security, HttpClient and timeouts, minimal APIs, OpenAPI governance, Docker and Azure, resilience, AI workflow |
| [04-qa.md](04-qa.md) | Likely questions with answer outlines, plus questions to ask them |

## Suggested daily routine

| Day | Read | Then practise out loud |
|-----|------|------------------------|
| 1 | This file and file 01 | The 60-second and 3-minute pitches |
| 2 | File 02 | Trace one request (`/v1/companies/1`) and one failure (`/v1/companies/abc`) without notes |
| 3 | File 03 sections A and B | Explain XXE and the timeout design to an imaginary colleague |
| 4 | File 03 sections C to E | Explain why the YAML is the contract and how the container reaches production |
| 5 | File 04 | Answer ten random questions aloud, then read the "own it" list below |
| Last day | Only the pitch, the agenda, and the "own it" list | Rest |

## 60-minute agenda

| Minutes | Topic | Source |
|---------|-------|--------|
| 0-5 | Brief, constraints, 60-second pitch | 01 stage 1 |
| 5-15 | Transformation approach and why a typed model | 01 stage 2, 03-A |
| 15-25 | Security reasoning (SSRF, XXE, limits) | 01 stage 4, 03-A |
| 25-35 | Error contract, status codes, OpenAPI decisions | 01 stages 3 and 5, 03-D |
| 35-42 | Code and test tour, minimal APIs, timeouts | 02, 03-B, 03-C |
| 42-50 | Deployment: Docker, CI, Azure Container Apps | 03-E |
| 50-56 | Production gaps, resilience, observability, contract strategy | 03-F, 03-D |
| 56-60 | What I would do differently, AI workflow, my questions to them | 03-G, 04 |

You will not cover everything. The interviewer will pull on threads. Treat the agenda as a safety net for when the conversation stalls.

## The 60-second pitch

> The brief was to accept a request, call a static XML service, and return JSON that matches the supplied OpenAPI contract, with error handling and tests. I built a .NET 10 minimal API. The upstream only returns one XML shape, so instead of a generic XML-to-JSON converter I parse into a small typed model with a hardened XML reader, validate the required fields, and map to a separate JSON model. That gives me real integers, clear failures on bad payloads, and an output contract decoupled from the upstream format.
>
> The id is parsed to an integer before anything else, so the upstream URL is built from a number and nothing the caller typed. Upstream failures map to explicit statuses: 404 when the company does not exist, 502 when the upstream fails or sends a bad document, 504 on timeout. The spec only defined a 404, so I documented the rest in an additive copy of the spec and left the original untouched. It ships with 68 tests, a Dockerfile, a CI pipeline that builds, tests, and smoke-tests the container, and a deployment guide. I deliberately did not build retries, caching, telemetry, or auth, and I can explain how I would add each.

## The 3-minute version (add these beats)

1. Why typed model over generic converter (one shape, integers, validation, testability).
2. Security: integer-first id, DTD prohibited, size cap, no redirects, generic error text.
3. Error contract: status table, stable machine-readable codes, one global exception handler, no try/catch in endpoints.
4. Quality: the test pyramid (parser unit tests, service tests with a stub handler, in-memory endpoint tests, optional live tests) and the CI gates.
5. Deployment: stateless container, config by environment variables, liveness-only health check.
6. What I left out and why.

## Corrections to the presentation document

These are the places where the presentation is wrong, unverified, overclaims, or is unclear. Fix them in the document before the interview (I did not edit it). Where I say "verified", I checked it myself on 1 December 2026.

| # | Where | Issue | Correct statement |
|---|-------|-------|-------------------|
| 1 | Stage 3, content type | Says "likely text/plain" | **Verified.** raw.githubusercontent.com returns `Content-Type: text/plain; charset=utf-8` for both 200 and 404, plus `X-Content-Type-Options: nosniff`. State it as fact, then explain why you ignore content type on a 200. |
| 2 | Stage 3, `/blob/main` | Reason is not given | `/blob/` is a github.com web page path, not a raw path. `raw.githubusercontent.com/.../blob/main/...` does not serve the file, so the `servers` URL in `openapi-xml.yaml` is wrong. The README curl examples use the correct form, so that is what the code defaults to. |
| 3 | Stage 3, trailing `%` | Fine, but be precise | zsh prints a reverse-video `%` when output lacks a final newline. The upstream 404 body is `404: Not Found` with no trailing newline. |
| 4 | Stage 4, "each control has a matching test" | Overclaim | Most do (XXE, nested entities, oversized document, traversal ids, generic 500). Gaps: (a) redirect disabling is not exercised, because tests replace the primary handler with a stub, so the `HttpClientHandler { AllowAutoRedirect = false }` is never used; the 302 test only proves a non-200 maps to 502. (b) "entity expansion" is rejected because DTDs are prohibited, not because of an expansion limit. (c) There is no test that a non-200 body is never read. Say "most controls have a test" and name these gaps yourself. |
| 5 | Stage 4, SSRF | Missing nuance | The upstream host comes from configuration, not from the caller, so classic SSRF risk is low. The real guard is that the caller only influences one integer, which blocks path traversal, query injection, and `1.xml`-style suffixes. Redirects off stops an upstream redirect pointing us at an internal address. |
| 6 | Stage 2, XSLT | Understated | .NET supports only XSLT 1.0 (`XslCompiledTransform`) and has no JSON output, so XSLT cannot produce this JSON directly. "Overkill" is true, "cannot" is stronger. |
| 7 | Stage 5, RFC 7807 | Outdated reference | RFC 7807 was obsoleted by RFC 9457 (2023). Say "RFC 9457 problem details" and note you chose the spec's own `Error` schema for consistency with the one error shape the spec already defines. |
| 8 | Stage 5, "every error" | Overclaim (also in `src/README.md`) | Unknown routes return an empty framework 404 and `POST` returns an empty 405. Tests assert exactly that. The JSON `Error` body applies to the `/v1/companies/{id}` operation, not to every possible response. |
| 9 | Stage 5, id `0` | Missing consequence | If `Upstream:BaseUrl` is misconfigured to a path that returns 404 for everything, every request becomes `company_not_found` and looks like valid data. See "own it" below. |
| 10 | Stage 6, "existing conventions" | Ambiguous | Say whose conventions (your team's, your own standard, or a template). The interviewer will ask. |
| 11 | Stage 6, `.http` file | Does not exist | Listed under Web API conventions, but `src/CompanyApi/CompanyApi.http` is not in the repository, and `src/README.md` links to it. Add it or remove the claim. |
| 12 | Stage 7, phase 4 | Does not match history | The plan says tests are written alongside each unit. The commits show four feature commits (models, service, endpoint, README) with **no tests**, then one test commit (`bf23fce`). Say "planned alongside, in practice added after the endpoint, in one commit". Be ready to defend it (see Q&A). |
| 13 | Stage 7, phase 5 "parallel with 4" | Misleading | You are one person, so it was sequential. The correct claim is that phases 4 and 5 are independent, so a team could parallelise them. |
| 14 | Stage 8, `SOLUTION.md` | Does not exist | No such file. The scope boundaries currently live only in this presentation and in `docs/deployment-guide.md` step 10. |
| 15 | Stage 8, OpenTelemetry | "Change is confined to `Program.cs`" | Also needs package references in `CompanyApi.csproj`. Say "code change confined to `Program.cs` plus package references". |
| 16 | Contract strategy, generated document drift | Right, but understated | **Verified** against `/openapi/v1.json`: path `id` is `type: string`; `CompanyResponse` lists `id`, `name`, `description` all as `required`; `description` is `["null","string"]` although the service **omits** it when absent, so required-and-nullable contradicts the real behaviour; `id` is `["integer","string"]` with a regex pattern. These are concrete reasons the YAML, not the generated file, is the contract. |
| 17 | Contract strategy, "Development only" | Missing consequence | In production no spec is served at all. Mention that the YAML could be served from a static route, a CDN, or API Management instead. |
| 18 | Stage 2, outcome | Missing decisions | Record three decisions the code makes that the plan never states: `name` is required (missing or blank gives 502), `description` is optional and omitted from JSON when absent, extra XML elements are ignored. State the principle: strict on what we need, tolerant of what we do not. |
| 19 | Stage 7, "Id parsing" | Add the rule | `int.TryParse` with `NumberStyles.None` and invariant culture rejects signs, whitespace, decimals, exponents, and anything over `int.MaxValue`. Leading zeros are accepted and normalised (`01` becomes `1`). |

## Things to own (known gaps, say them before they are found)

Raising these yourself reads as engineering judgement. Being surprised by them does not.

**Repository hygiene**

* Broken links: `src/README.md` links to `docs/implementation-plan.md` (missing) and `src/CompanyApi/CompanyApi.http` (missing). `docs/deployment-guide.md` links to `plan-thought-process.md` (the file is `plan-thought-process-presentation.md`) and to `implementation-plan.md`. The presentation refers to `SOLUTION.md` (missing).
* `src/README.md` still says the project "is being built phase by phase" and the Architecture section is a placeholder.
* Commit messages are inconsistent: some use `feat:`, others are free text (`update README`, `tests for XmlParser CompanyService CompanyEndpoint`).
* Tests arrived in one commit after the endpoint rather than alongside each unit.

**Small defects and risks in the code**

* **Timeout range versus HttpClient default.** `UpstreamOptions.TimeoutSeconds` allows 1 to 120, but `HttpClient.Timeout` keeps its 100-second default. By my reading, a configured value between 101 and 120 is cut short at 100 seconds while waiting for headers (still mapped to 504, so the outcome is the same, only earlier). Fix: set `client.Timeout = Timeout.InfiniteTimeSpan` and keep the single linked-token timeout, or cap the range at 100. I did not test this.
* **404 is ambiguous.** A wrong `BaseUrl` makes every id return a plausible `company_not_found`. Mitigation: alert on a sudden 404 ratio, add a canary request or readiness check against a known id, and validate the URL host in configuration.
* **`[Url]` is permissive.** The attribute accepts schemes other than https, and tests rely on `http://localhost`. A production hardening step is to require https outside Development.
* **Redirect disabling is untested** (see correction 4).
* **Upstream 429 and 5xx both become 502.** Defensible, but 503 with `Retry-After` would be friendlier for rate limits.
* **No request correlation.** Logs have no trace id or company id. OpenTelemetry would add trace ids.
* **Caller cancellation path.** The service lets `OperationCanceledException` propagate. I believe ASP.NET Core's exception handler middleware treats an aborted request specially and does not turn it into a 500, but I did not verify that on .NET 10. Check before you claim it.

**Scope**

* The brief says "a couple of hours or less". The repository contains a Dockerfile, CI, a long deployment guide, and 68 tests. Expect "how long did this take, and what would you cut?". See Q&A.

## Verified facts you can quote

* Upstream 1 and 2 return 200 with `text/plain; charset=utf-8`. Upstream 0 and 3 return 404 with body `404: Not Found`.
* Local run: `/v1/companies/1` returns `{"id":1,"name":"MWNZ","description":"..is awesome"}` (200). `/0` and `/3` return `company_not_found` (404). `abc` and `1.5` return `invalid_id` (400).
* Generated OpenAPI lists responses 200, 404, 400, 500, 502, 504 for the route. The 400 and 404 come from the `Results<Ok, NotFound, BadRequest>` return type. The 500, 502, and 504 come from the explicit `.Produces<ErrorResponse>(...)` calls, because they are thrown, not returned.
* Defaults: timeout 10 s, maximum document 10,000 characters (so at most 40,000 bytes buffered), local port 5143, container port 8080.
* 68 tests run in the default (non-live) filter and complete in about 2 seconds. 4 more live cases hit the real upstream.
