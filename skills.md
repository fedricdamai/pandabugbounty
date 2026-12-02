# Web security review skills

This guide covers the 32 topics in the [PortSwigger Web Security Academy index](https://portswigger.net/web-security/all-topics). Use it to review in-scope repository code, verify security properties with local fixtures, and write evidence-based bug bounty reports.

## Review a GitHub repository

1. **Define the scope and revision.** Record the program's authorized scope, commit SHA, supported configuration, and affected entry point. For scripts, start from the CLI, scheduled job, CI workflow, webhook, or imported library entry point that actually calls the code. Map file, environment, configuration, and network inputs to the process identity and resources it can access.
2. **Trace the trust boundary.** Follow input through parsing, normalization, validation, permission checks, and wrappers to the operation that consumes it. Check call sites, default settings, feature flags, and framework behavior. Write the expected security rule in one sentence. For example, an unauthenticated product listing may return released products only.
3. **Check the rule locally.** Use the normal code path with synthetic records, test accounts, and stubbed network or tool dependencies. Run the repository's existing tests first. When a gap remains, write a focused security regression check with a positive control for allowed behavior and a negative control for denied behavior. Assert both the response and relevant side effects, such as database state, file writes, or calls to a mocked service. Record the revision, configuration, test command, and result.
4. **Label the evidence.** A *candidate* is a pattern with an unresolved input path or missing context. A *source-confirmed defect* has a reachable path in the reviewed configuration and a clear code-level violation. A *test-confirmed violation* has an observed failing security assertion in the local configuration, with controls passing. A failing mock assertion establishes behavior at the mocked boundary. Deployment reach and downstream consequences require their own evidence. If a fix is available, rerun the same checks against it.

### Worked example for a product listing

The Academy's hidden-products example couples category filtering with a release rule. In a repository, inspect the route, query builder, and driver call. Use a driver spy to check that the SQL statement remains fixed and that the category is passed as a bound value. Seed one released and one unreleased item in the same category and assert that the public route returns only the released item. If the spy shows that a category changes the statement text, document the query construction failure. Report disclosure only to the extent supported by evidence about the application and the data it can return. [PortSwigger hidden-data lab](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

## Estimate impact

- **Prerequisites and likelihood.** Record whether the feature is enabled, who can reach it, which privileges are required, and whether user interaction, timing, or a specific configuration is needed. Separate verified prerequisites from assumptions.
- **Consequence.** Describe the data that could be read, the state that could be changed, or the service that could be disrupted. Identify the actual actor and boundary crossed. Account for database roles, egress restrictions, isolation, or other controls supported by the evidence.
- **Scale.** Estimate affected users, tenants, records, services, or cached responses from configuration, permissions, and data model evidence. Separate a demonstrated effect on a fixture from estimated deployment exposure. Document persistence, repeatability, and recovery cost when relevant.
- **Severity.** Use the bounty program's rubric. If it requests CVSS, record the vector and assumptions alongside the score. Keep evidence confidence separate from severity. For example, disclosure of one unreleased merchandise listing and disclosure of private records across all tenants have different consequences even if both arise from broken query construction. [FIRST CVSS v4.0 specification](https://www.first.org/cvss/v4.0/specification-document)

## Write the finding

Include a concise title, in-scope asset, revision and file references, expected rule, observed result, checks and controls, prerequisites, evidenced impact, assumptions, and remediation. Keep logs redacted and fixture data synthetic. When reading a Daybreak finding, map it to the same evidence categories and use the recorded repository revision.

## Server-side topics

### SQL injection

- **Review** — Raw SQL, ORM escape hatches, dynamic identifiers.
- **Verify** — Assert fixed SQL text and separate bound values, plus visibility rules on seeded rows.
- **Assess impact** — Reachable tables, data sensitivity, database role privileges. [Academy topic](https://portswigger.net/web-security/sql-injection)

### Authentication

- **Review** — Login, recovery, MFA, session lifecycle and throttling.
- **Verify** — Check synthetic accounts for expiry, session rotation, uniform errors and recovery state transitions.
- **Assess impact** — Account privileges, required user interaction and recovery controls. [Academy topic](https://portswigger.net/web-security/authentication)

### Path traversal

- **Review** — Download handlers, archive extraction, path normalization and symlinks.
- **Verify** — Check the resolver confines fixture paths to the intended root and handles symlink policy.
- **Assess impact** — Files available to the process and read versus write access. [Academy topic](https://portswigger.net/web-security/file-path-traversal)

### OS command injection

- **Review** — Shell invocations and process wrappers.
- **Verify** — Use a fake process runner to assert structured arguments and shell-disabled execution.
- **Assess impact** — Service identity, filesystem and network permissions. [Academy topic](https://portswigger.net/web-security/os-command-injection)

### Business logic vulnerabilities

- **Review** — State transitions, pricing, workflow ordering and trust in client fields.
- **Verify** — Test ordinary transitions against explicit balance, quantity and approval invariants.
- **Assess impact** — Financial loss, privilege changes, reversibility and feature limits. [Academy topic](https://portswigger.net/web-security/logic-flaws)

### Information disclosure

- **Review** — Error serializers, logs, debug routes, build artifacts and backups.
- **Verify** — Seed synthetic sensitive fields and assert they stay out of public responses and logs.
- **Assess impact** — Data type, audience, retention and validity of disclosed material. [Academy topic](https://portswigger.net/web-security/information-disclosure)

### Access control vulnerabilities

- **Review** — Middleware, service authorization and ownership predicates across CRUD paths.
- **Verify** — Run a fixture matrix across roles, owners and tenants with reads and writes.
- **Assess impact** — Affected roles, tenant boundaries, records and operations. [Academy topic](https://portswigger.net/web-security/access-control)

### File upload vulnerabilities

- **Review** — Content validation, storage naming, processing, serving and execution settings.
- **Verify** — Check inert fixtures for size and type policy, isolated storage and download headers.
- **Assess impact** — Public reach, overwrite rights, processor privileges and execution settings. [Academy topic](https://portswigger.net/web-security/file-upload)

### Race conditions

- **Review** — Read-then-write logic, transaction isolation, idempotency and partial initialization.
- **Verify** — Use bounded concurrent calls in an isolated fixture to assert unique redemption and atomic state transitions.
- **Assess impact** — Violated invariant, repeatability and cumulative effects. [Academy topic](https://portswigger.net/web-security/race-conditions)

### Server-side request forgery (SSRF)

- **Review** — Webhook, import and preview clients, redirect handling and egress policy.
- **Verify** — Mock DNS and transport to check approved destination policy and policy rechecks on redirects.
- **Assess impact** — Reachable services, credential forwarding and response visibility. [Academy topic](https://portswigger.net/web-security/ssrf)

### XML external entity (XXE) injection

- **Review** — XML parser settings, document import and third-party parser defaults.
- **Verify** — Check parser options and assert the external resolver stays unused with synthetic fixtures.
- **Assess impact** — Filesystem privileges, egress and whether parser output reaches callers. [Academy topic](https://portswigger.net/web-security/xxe)

### NoSQL injection

- **Review** — Structured query construction, operator-bearing inputs and type coercion.
- **Verify** — Assert strict schema validation and fixed query shape through a fake driver.
- **Assess impact** — Data accessible to the query identity and affected login or ownership checks. [Academy topic](https://portswigger.net/web-security/nosql-injection)

### API testing

- **Review** — Router inventory, OpenAPI drift, legacy versions and mass assignment.
- **Verify** — Compare route policies with the schema and check server-managed fields stay unchanged.
- **Assess impact** — Exposed versions, sensitive fields, supported methods and caller roles. [Academy topic](https://portswigger.net/web-security/api-testing)

### Web cache deception

- **Review** — Differences between routing and cache eligibility for personalized responses.
- **Verify** — With a local cache fixture, assert private responses stay out of shared storage for supported path forms.
- **Assess impact** — Which users and private responses could share a cache entry. [Academy topic](https://portswigger.net/web-security/web-cache-deception)

## Client-side topics

### Cross-site scripting (XSS)

- **Review** — Reflected, stored and DOM data flows into HTML, URL and script contexts.
- **Verify** — Use inert marker strings to verify text rendering, contextual escaping and sanitizer policy.
- **Assess impact** — Execution origin, affected viewers, persistence and session privileges. [Academy topic](https://portswigger.net/web-security/cross-site-scripting)

### Cross-site request forgery (CSRF)

- **Review** — Cookie-authenticated state changes and request integrity checks.
- **Verify** — Assert rejected requests without required protection leave fixture state unchanged and valid requests still work.
- **Assess impact** — Victim role, browser cookie behavior and the action performed. [Academy topic](https://portswigger.net/web-security/csrf)

### Cross-origin resource sharing (CORS)

- **Review** — Origin allowlists, credentialed routes and preflight configuration.
- **Verify** — Verify the response policy for approved and unapproved fixture origins.
- **Assess impact** — Whether sensitive responses would be readable with credentials. [Academy topic](https://portswigger.net/web-security/cors)

### Clickjacking

- **Review** — Frame policy on sensitive pages and consistency across routes.
- **Verify** — Assert frame-ancestors policy and expected embedding behavior in a test browser.
- **Assess impact** — Available actions, required interaction and user privileges. [Academy topic](https://portswigger.net/web-security/clickjacking)

### DOM-based vulnerabilities

- **Review** — URL, message and storage inputs flowing into DOM, navigation or execution APIs.
- **Verify** — Assert message origin and schema checks and safe output sinks using inert fixtures.
- **Assess impact** — Origin, sink behavior, exposed state and user interaction. [Academy topic](https://portswigger.net/web-security/dom-based)

### WebSockets

- **Review** — Handshake origin and identity checks, message authorization and reconnect behavior.
- **Verify** — Exercise synthetic sessions and assert role checks per message plus permission revocation.
- **Assess impact** — Exposed channels, cross-tenant data and state-changing operations. [Academy topic](https://portswigger.net/web-security/websockets)

## Advanced topics

### Insecure deserialization

- **Review** — Untrusted serialized objects, type discriminators and constructors with side effects.
- **Verify** — Assert strict decoding to approved data types and reject unknown types without side effects.
- **Assess impact** — Decoder privileges, reachable types and affected resources. [Academy topic](https://portswigger.net/web-security/deserialization)

### MCP server vulnerabilities

- **Review** — Tool schemas, authorization, resource boundaries and trust in upstream results.
- **Verify** — Use a fake MCP client and tools to verify argument validation, permission checks and handling of untrusted tool results.
- **Assess impact** — Tool privileges, accessible resources and external side effects. [Academy topic](https://portswigger.net/web-security/mcp)

### Web LLM attacks

- **Review** — Untrusted content entering model context, tool permissions and output rendering.
- **Verify** — Mock model responses and assert the application enforces permissions and confirmation before side effects.
- **Assess impact** — Data in context, tool capabilities, recipients and persistence. [Academy topic](https://portswigger.net/web-security/llm-attacks)

### GraphQL API vulnerabilities

- **Review** — Resolver authorization, node lookups, field exposure and request limits.
- **Verify** — Verify field and object permissions and query budget enforcement with fixture principals.
- **Assess impact** — Accessible objects and fields, mutations and resource costs. [Academy topic](https://portswigger.net/web-security/graphql)

### Server-side template injection

- **Review** — Template source assembled from user input and rendering context.
- **Verify** — Assert trusted templates remain fixed and user values enter only as data.
- **Assess impact** — Template engine capabilities, exposed objects and process privileges. [Academy topic](https://portswigger.net/web-security/server-side-template-injection)

### Web cache poisoning

- **Review** — Response variation driven by inputs omitted from the shared cache key.
- **Verify** — Assert changes to supported request metadata either vary the cache key or disable shared caching.
- **Assess impact** — Cache reach, cache lifetime and shared response content. [Academy topic](https://portswigger.net/web-security/web-cache-poisoning)

### HTTP Host header attacks

- **Review** — Absolute URL generation, forwarding metadata and virtual-host routing.
- **Verify** — Assert generated links use configured origins and unexpected hosts are rejected by policy.
- **Assess impact** — Reachable services, security-sensitive links and downstream trust. [Academy topic](https://portswigger.net/web-security/host-header)

### HTTP request smuggling

- **Review** — Framing and protocol translation across proxies and backends.
- **Verify** — Review parser settings and assert intermediaries agree on framing and reject ambiguity using approved conformance fixtures.
- **Assess impact** — Shared connections, affected routing and which requests could cross a trust boundary. [Academy topic](https://portswigger.net/web-security/request-smuggling)

### OAuth authentication

- **Review** — Redirect registration, state and PKCE binding, issuer checks and account linking.
- **Verify** — Use a fake identity provider to check bindings, expiry and account ownership rules.
- **Assess impact** — Client grants, scopes, linking behavior and identity-provider assumptions. [Academy topic](https://portswigger.net/web-security/oauth)

### JWT attacks

- **Review** — Signature verification, expected algorithm, key source, issuer and audience.
- **Verify** — Use test keys and verify rejection for invalid signatures and incorrect or expired claims.
- **Assess impact** — Token permissions, audience, lifetime and revocation. [Academy topic](https://portswigger.net/web-security/jwt)

### Prototype pollution

- **Review** — Recursive merge helpers, deep assignment and inherited property reads.
- **Verify** — Assert configuration stays confined to own properties and reserved keys are rejected.
- **Assess impact** — Affected downstream consumers and security decisions influenced by shared state. [Academy topic](https://portswigger.net/web-security/prototype-pollution)

### Essential skills

- **Review** — Map trust boundaries and distinguish hypotheses from evidence.
- **Verify** — Record a baseline, positive control, negative control, revision and environment.
- **Assess impact** — Separate demonstrated behavior, supported reach and unresolved assumptions. [Academy topic](https://portswigger.net/web-security/essential-skills)

## CyLab Security Academy learning guides

These six classroom guides add shell, cryptography, evidence handling, and native-code review skills to the web security material above. The checks below translate their concepts into defensive repository review and local regression testing. [CyLab educator guides](https://cylabacademy.org/educators.html#learning-guides) · [CyLab CTF Primer](https://primer.cylabacademy.org/)

### General Skills

Shell, file handling, and interpreting command output. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-1-General-Skills.pdf)

- **Review** — Trace CLI arguments, environment variables, working directories, and file paths through shell wrappers and CI jobs. Check inherited credentials and subprocess permissions.
- **Verify** — Use a temporary directory, synthetic configuration, and a stub process runner. Assert the expected exit status, output, and file changes, including that an invalid configuration causes no writes.
- **Assess impact** — Which identities run the script and what files, credentials, or services they can access.

### Cryptography

Classical ciphers, encoding, XOR, RSA, and side-channel concepts. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-2-Cryptography.pdf)

- **Review** — Identify encoding used as protection, custom cryptographic constructions, weak randomness, unsafe key storage, and missing integrity checks. Check which library and configuration the deployed code uses.
- **Verify** — Use published test vectors and ephemeral keys to verify the intended algorithm. Assert that a verifier rejects modified data and that the application enforces key and nonce requirements.
- **Assess impact** — What the primitive protects, where keys are reused, and whether failure affects confidentiality, integrity, or identity.

### Web Exploitation

HTTP requests and responses, cookies, SQL injection, and cross-site scripting. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-3-Web-Exploitation.pdf)

- **Review** — Trace security decisions through the route, middleware, storage, and rendering layers. Review cookie settings along with server-side session and authorization checks.
- **Verify** — Exercise a local handler with synthetic accounts and records. Compare permitted and denied requests and assert response content, session changes, and persistent state.
- **Assess impact** — Which roles, sessions, or records are affected and what browser or deployment assumptions apply. Use the PortSwigger sections above for individual web topics.

### Forensics

File formats, metadata, steganography, and packet analysis. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-4-Forensics.pdf)

- **Review** — Check build outputs, exports, images, logs, and diagnostic captures for sensitive material. Inspect both rendered content and structured metadata.
- **Verify** — Use sample artifacts seeded with synthetic markers. Assert that sensitive fields are removed from the exported bytes and that required fields remain intact. Record artifact hashes and tool versions when comparing builds.
- **Assess impact** — Who can obtain the artifacts, how long copies persist, and which data classes are exposed.

### Binary Exploitation

Memory layout, buffer bounds, and control-flow concepts. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-5-Binary-Exploitation.pdf)

- **Review** — Review native components and bindings for unchecked lengths, integer conversions, unsafe copies, and ownership errors. Map each native entry point to the application or service that calls it.
- **Verify** — In an isolated build, run available sanitizer checks with ordinary boundary fixtures and report the diagnostic, stack location, and build settings.
- **Assess impact** — Whether the affected path ships and is reachable, and whether the evidence establishes a crash, memory safety violation, or another consequence. Wider claims require separate evidence.

### Reversing

Disassembly, decompilation, and inspection of compiled programs. [CyLab guide (PDF)](https://cylabacademy.org/learning_guides/Book-6-Reversing.pdf)

- **Review** — For binaries in scope, connect build provenance and architecture to the artifact. Compare behavior to the documented trust boundary, and corroborate decompiler output with surrounding code or runtime observations.
- **Verify** — Use local fixtures to compare expected and observed behavior at an exported interface. Record the artifact hash and build version so results stay tied to the inspected binary.
- **Assess impact** — Which shipped versions and platforms are affected, and whether the behavior influences a server-side security decision or is confined to the client.
