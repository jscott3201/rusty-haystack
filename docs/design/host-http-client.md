# A host application's own HTTP client

Status: draft for review, 2026-12-23. Read against `bda6630`. Nothing here is built yet.

A host application may have to send all of its outbound traffic through one HTTP client:
for its proxy and address rules, its choice of crypto library, or a licence policy that
refuses the certificate bundles that `reqwest` and `tokio-tungstenite` bring in. It cannot use
`haystack-client` today. Both crates are required dependencies, and a custom `Transport`
works on whole grids, so the host would have to write sign-in, codecs, status handling and
size limits again.

## The decision

One small trait, `HttpClient`, sits below `HttpTransport`. It sends one request and returns
the response, with the body in pieces. Sign-in, codecs, limits, errors, history and the Xeto
repository client are written once above it. The built-in `reqwest` client becomes one
implementation of the trait, behind a feature that is on by default.

| The host's client owns | This crate owns |
| --- | --- |
| Connections, pool, proxy, name lookup | URLs, headers, request bodies |
| TLS, trusted roots, client identity, pinning | SCRAM, Basic and bearer credentials |
| Which servers may be reached | Status codes, media types, codecs |
| Its own limits on connections and headers | Limits on body size, deadlines, cancellation |

## The trait

Module `haystack_client::http_client`. It uses the `http` and `bytes` crates, which are
already in the dependency tree, and names nothing from `reqwest`.

```rust
pub type HttpFuture<'a> =
    Pin<Box<dyn Future<Output = Result<http::Response<ResponseBody>, HttpError>> + Send + 'a>>;

/// Sends one HTTP request. Everything above it belongs to this crate.
pub trait HttpClient: Send + Sync + 'static {
    /// Send `request`, and return as soon as the response headers are in.
    fn send(&self, request: http::Request<Bytes>) -> HttpFuture<'_>;

    /// Whether this client keeps every promise of `HttpContract::Strict`.
    /// It has no default, so every implementer answers the question.
    fn contract(&self) -> HttpContract;
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum HttpContract { Strict, Unspecified }

/// A response body, read piece by piece. Dropping it ends the response.
pub struct ResponseBody(/* private */);

impl ResponseBody {
    pub fn from_stream(
        stream: impl Stream<Item = Result<Bytes, HttpError>> + Send + 'static,
    ) -> Self;
}

/// Why no complete response arrived. It carries no text, because text from below
/// could hold a URL or a credential. A host logs its own details itself.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[non_exhaustive]
pub enum HttpError {
    /// The host's own rules refused the request. Nothing was sent.
    Refused,
    /// No connection was made. Nothing was sent.
    Connect,
    /// The host's own time limit ran out. The request may have arrived.
    Timeout,
    /// The response body broke off.
    Body,
    /// Anything else. The request may have arrived.
    Other,
}
```

`HttpTransport` holds an `Arc<dyn HttpClient>`, so its type and
`HaystackClient<HttpTransport>` stay as they are for the Python, CLI and analytics crates. The
cost is one boxed future for each request.

### What an implementer promises

`HttpContract::Strict` means all five:

1. **No redirect is followed.** A 3xx response is returned as it came.
2. **Nothing is sent twice.** Once any byte of a request may have left, it is never sent again.
3. **The body is not decoded.** No decompression, and `Content-Encoding` stays in the headers.
4. **The request goes out as given.** No credentials or cookies are added, and headers marked
   sensitive are not logged.
5. **Dropping stops the work.** Dropping the future or the body stops the exchange, and no task
   carries on with it.

A client that cannot promise all five returns `Unspecified`. These calls then fail with a typed
error, and send nothing:

* entity changes, history writes and their receipts, and state subscriptions
* bounded and streamed history reads
* typed Haystack 5 reads
* the Xeto repository client
* HTTP Basic sign-in, since a followed redirect could hand the password to another server

SCRAM sign-in and the ordinary operations work on either. The contract replaces the private
`entity_submission_safe` flag: a client made from `ClientConfig` is `Strict`, and a
`reqwest::Client` that a caller passes to `with_bearer` or `with_basic` is `Unspecified`. Both of those
constructors keep working as they do today, so the refusal of Basic applies to `HttpClient` only.

The crate cannot prove a promise. It does check what it can see: a 3xx status and an unexpected
`Content-Encoding` are refused where they are refused today.

### An example

A host on `hyper`, with its own connector `C` for TLS and address rules:

```rust
struct HostClient<C>(hyper_util::client::legacy::Client<C, Full<Bytes>>);

impl<C: Connect + Clone + Send + Sync + 'static> HttpClient for HostClient<C> {
    fn send(&self, request: http::Request<Bytes>) -> HttpFuture<'_> {
        Box::pin(async move {
            if !allowed(request.uri()) {
                return Err(HttpError::Refused);
            }
            let response = self.0.request(request.map(Full::new)).await.map_err(|error| {
                if error.is_connect() { HttpError::Connect } else { HttpError::Other }
            })?;
            Ok(response.map(|body| {
                let frames = BodyStream::new(body.map_err(|_| HttpError::Body));
                // Keep the data frames, and leave out trailers.
                ResponseBody::from_stream(frames.filter_map(|frame| {
                    ready(frame.map(|frame| frame.into_data().ok()).transpose())
                }))
            }))
        })
    }

    // The client was built with `retry_canceled_requests(false)`. hyper follows no
    // redirects, and it decodes no bodies.
    fn contract(&self) -> HttpContract {
        HttpContract::Strict
    }
}
```

## Deadlines

This crate owns them. It wraps the sending and the reading of the body in one deadline from
`ClientConfig::timeout`, and drops the exchange when it passes. Sign-in, history, Haystack 5 reads
and repository calls keep the deadlines and cancellation they have. A host may have shorter
limits of its own, for example for connecting, and reports them as `HttpError::Timeout`.

A `reqwest::Client` that a caller supplies keeps its own time limit, and this crate adds none.
That is today's behaviour.

So the crate still needs a Tokio runtime with its timer when the default features are off. It uses
the timer for deadlines, a task for each history stream, and the blocking pool for the SCRAM key.

## Facts only the host knows

The host puts them in the extensions of the response, and the request reports read them there:

```rust
/// The server's own certificate, in DER.
#[derive(Debug, Clone)]
pub struct ServerCertificate(pub Bytes);

response.extensions_mut().insert(ServerCertificate(der));
```

A host that inserts nothing gets a report without the certificate. The HTTP version is already
part of the response. More facts can be added later as more types, without changing the trait.

## Constructors

```rust
impl HaystackClient<HttpTransport> {
    /// SCRAM or Basic sign-in, by `config.auth_mode`.
    pub async fn connect_with_http_client(
        url: &str, username: &str, password: &str,
        config: &ClientConfig, client: Arc<dyn HttpClient>,
    ) -> Result<Self, ClientError>;
}
impl HttpTransport {
    /// For a caller that already holds a bearer token.
    pub fn with_bearer_http_client(
        base_url: &str, auth_token: String,
        config: &ClientConfig, client: Arc<dyn HttpClient>,
    ) -> Result<Self, ClientError>;
}
impl RepositoryClient {
    pub fn with_http_client(
        base: &str, config: RepositoryConfig, client: Arc<dyn HttpClient>,
    ) -> Result<Self, RepositoryError>;
}
```

**TLS settings are refused, not ignored.** With a host's client, `ClientConfig::tls`,
`tls_verify: false` and `RepositoryConfig::ca_cert_pem` would have no effect. A caller could believe
that a private CA is in use when it is not. Setting any of them is an error before anything is sent.

`RepositoryClient` keeps its own rules above the trait: HTTPS only, redirects within one origin
counted by itself, no credentials, and the digest checks. Its built-in client still uses no proxy.
A host's client may use one, since that is the host's decision.

Basic over plain HTTP stays refused unless `allow_plaintext_basic` is set.

## Features

| Feature | Default | Brings in | Turns on |
| --- | --- | --- | --- |
| `reqwest` | yes | `reqwest`, and `rustls` with `ring` | The built-in HTTP client |
| `websocket` | yes | `tokio-tungstenite`, and `rustls` with `ring` | The WebSocket transports |

With both off, the crate brings in none of `reqwest`, `tokio-tungstenite`, `rustls`, `ring`,
`webpki-roots` and `webpki-root-certs`.

* **`ring` is installed for the process only when one of the two built-in clients is made.** If the
  host installed another provider before that, it stays. `websocket` needs a provider as well,
  because `tokio-tungstenite` takes the one of the process.
* **The check for the dependency tree has to look at all targets**, with `cargo tree --target all`.
  `webpki-root-certs` comes in on some platforms only. On Linux a plain `cargo tree` does not show
  it, but `cargo deny` does.
* Cargo joins the features of one build. If any crate in the host's build uses `haystack-client` with
  default features, `reqwest` is back.

## Public names that change

Nothing is removed for users of the default features. Without the `reqwest` feature, these are
absent:

* names that carry a `reqwest` type: `ClientConfig::build_reqwest_client`,
  `HttpTransport::with_bearer` and `with_basic`, `auth::authenticate` and
  `authenticate_with_timeout`
* names that build a `reqwest` client: `HaystackClient::connect`, `connect_with_config`,
  `connect_with_tls`, `HttpTransport::new`, `with_format`, `with_bearer_config`,
  `RepositoryClient::new` and `with_config`

`HaystackClient::connect_ws` signs in over HTTP first, so it needs both features. `TlsConfig` stays in
every build. Its public parts are plain PEM bytes, and only a private method names `reqwest`.

`Transport` stays public. The WebSocket transports use it, and so do tests that answer with
whole grids. The documentation will point to `HttpClient` for HTTP.

## Order of the build

1. Add the trait, private, and move sign-in and the operations onto it.
2. Move history and the repository client.
3. Add the features and the check of the dependency tree.
4. Make the trait and the constructors public, after a host has built its own client on the branch.

The existing client tests pass unchanged through steps 1 to 3. In step 4 the sign-in and security
tests run on a second implementation as well.

## Considered and left out

* **`HttpTransport<C: HttpClient>`.** It saves one allocation for each request, and puts a type
  parameter into every crate that names the client.
* **`tower::Service`.** It adds readiness and `&mut self`, which nothing here uses, and it does not
  say anything about redirects or repeated requests.
* **Taking a `reqwest::Client` from the host.** This exists, and keeps the dependency that the host
  has to avoid.
* **WebSocket through a host's client.** Without the `websocket` feature, a host polls its watches
  over HTTP.
* **Certificate pinning in the built-in client.** A host with that need supplies its own.

## Questions for the reviewer

1. Is the server's own certificate enough for the reports, or is the whole chain needed?
2. Is there a call on the list of refusals that a host needs, but cannot make the five promises for?
3. Does the host need WebSocket through its own client in the first version?

## What was checked

A throwaway crate with this trait, the example and a `reqwest` implementation compiled and passed
against a local server, on `reqwest` 0.13.5, `hyper` 1.13.1 and `hyper-util` 0.1.22. On both
implementations a 302 came back as it was, the body arrived in pieces, and dropping the body closed
the connection. Building without the `reqwest` feature left none of the listed crates in the tree for any
target. Reading the certificate from `reqwest` compiled, but did not run against a TLS server.
