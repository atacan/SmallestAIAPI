We generate the Swift code using swift-openapi-generator. As we apply complex transformations to the original OpenAPI specification, we use a Python tool to do this. Run the generation with 

```bash
make regenerate
```

As this is a Swift package, you can find the code of the Swift package dependencies in the ".build/checkouts/" directory. Look at that folder when you need to understand how to use the code from the Swift package dependencies.


The HTTP package exposes two products: SmallestAIAPITypes (models) and SmallestAIAPI
(client, shared authentication, and trait-gated transport factories), with package traits
`URLSession` (default) and `AsyncHTTPClient` (opt-in). Keep transport imports guarded by
`#if URLSession` / `#if AsyncHTTPClient` and out of Types. Verified here with Swift 6.4.

URLSession example (default trait):

```swift
import SmallestAIAPI
import SmallestAIAPITypes

let client = Client.urlSession(
    serverURL: try Servers.Server1.url(),
    authentication: .bearer(apiKey)
)
```

AsyncHTTPClient example (enable the `AsyncHTTPClient` trait; declare NIOCore directly when using timeouts):

```swift
import SmallestAIAPI
import SmallestAIAPITypes
import NIOCore

let client = Client.asyncHTTPClient(
    serverURL: try Servers.Server1.url(),
    authentication: .bearer(apiKey),
    transportConfiguration: .init(timeout: .seconds(120))
)
```

BearerAuth is HTTP bearer in the final overlaid specification. Pass an unprefixed
credential through `.bearer(...)`; middleware adds the Bearer prefix. Named
BearerAuth credentials also take unprefixed values. `.apiKey(...)` is the wrong scheme.
Shared middleware lives in the core module; the old Types middleware API is retired.
The public voices operation has no security requirement. Regenerate authentication
metadata from the original spec/overlay instead of editing GeneratedSecurity.
Factory defaults use runtime ISO 8601 dates; fractional seconds can be requested
with `configuration: .init(dateTranscoder: .iso8601WithFractionalSeconds)`.

After dependency changes run `swift package resolve`, then `make regenerate`,
`swift build`, and the offline suites:

```sh
swift test --enable-all-traits --filter 'AuthenticationTests|FactoryTests|ResponseDecodingTests|RequestSerializationTests'
```

Live tests load credentials only with explicit RUN_LIVE_TESTS=1. Do not run them
or read local secrets during offline verification. Keep the live transcription
test's 120-second timeout. Credentials come only from SMALLESTAI_API_KEY or API_KEY in the environment; wrap Data(contentsOf:)
in HTTPBody for the local WAV. Do not restore the UsefulThings branch dependency.
Preserve original spec, overlays, configs, editable factories, tests, platform
settings, and custom Makefile recipes on reruns. `make generate` only regenerates
Swift code; `make regenerate` also updates transformations and operation security.
For authentication failures inspect the final scheme and operation requirements;
for toolchain failures check resolved dependency tools-version headers.
