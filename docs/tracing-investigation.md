# Gateway tracing investigation (work in progress)

The `shared/go-common` module is **not wired into the gateway**. Response trace
headers, end-to-end propagation, access logging, proxy trust configuration,
upstream error labels, panic recovery, and the requested configuration flags
remain to be implemented. Existing request-path logging elsewhere still includes
PII and raw responses; the current gateway is not compliant with the requested
logging privacy policy. Do not treat the targeted credential-log removals as a
complete redaction solution.

## Header inventory

This inventory distinguishes explicit application handling from headers
processed by Go/Beego itself; Go's HTTP transport may add or process standard
protocol headers not listed here.

* Explicit inbound application reads: `Authorization`, `X-Application-Code`,
  and `Origin`. Beego's configured CORS filter also reads
  `Access-Control-Request-Method` and `Access-Control-Request-Headers`.
  Beego uses `Content-Type` when determining how to parse uploads/forms.
* `X-Application-Code` is supplied by the client. The mobile
  `AuthAndAppMiddleware` requires it, calls the system service to validate it,
  and rejects missing or unsuccessful validation. The role-based middleware
  requires it for users other than `SUPER_ADMIN`, and also rejects failed
  validation. Thus it participates in gateway access-control decisions. The
  `SUPER_ADMIN` bypass is pre-existing.
* Explicit outbound application header: `RefreshToken`, populated by the
  gateway from the refresh token argument for two authentication calls. This is
  not copied from an incoming header. `api.Client` supports arbitrary configured
  `HeaderField` values; the remaining `content-type` assignments found in
  controllers are commented out. Beego's HTTP client sets `Content-Type` for
  JSON, form or multipart requests, `Transfer-Encoding` for multipart requests,
  and a default `User-Agent`; Go may also add transport headers.
* Explicit response headers: `Access-Control-Allow-Origin`,
  `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and
  `Access-Control-Allow-Credentials`; the CORS filter can also emit
  `Access-Control-Expose-Headers` and `Access-Control-Max-Age` according to its
  configuration. Framework/server-generated headers are not exhaustively
  enumerated here.
* No application code was found that forwards the complete inbound header map,
  handles `X-Forwarded-*`, or reads an LB request ID. The Kubernetes ingress
  references NGINX, but its deployed request-ID and trusted-proxy settings are
  unknown. If ingress writes `X-Request-Id`, it cannot be distinguished from an
  app-supplied ID without a separate ingress contract.

## Response shapes found in source

Actual live upstream error bodies were not inspected. The gateway expects
various upstream DTOs such as `StatusCode`, `StatusDesc`, and `Result`, or
`StatusCode`, `StatusMessage`, and `Result`; an `ErrorResponse` DTO has
`StatusCode`, `Error`, and `StatusDesc`. Controllers often transform results
into `Success`, `Result`, and `StatusDesc` gateway DTOs. Auth/permission
middleware emits `{"error":"..."}`. Some transport errors assign an error
string to `c.Data["json"]` but then dereference a nil response, potentially
panicking; this is not evidence of a reliable wire shape. Preserve existing
transformations during implementation and inventory actual response bodies
without logging their contents.
