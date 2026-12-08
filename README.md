# incentru connector template

Start a WebAssembly connector for [incentru](https://github.com/InCentru/incentru) in Go, TinyGo or
Rust.

A connector lets incentru reach one system for an AI model: it declares the system's actions in
`connector.json`, and its code, compiled to WebAssembly, makes the calls. incentru runs the module in
a sandbox on your machine. The module asks the host for every HTTP request, and the host fills in
the connection's secrets, so neither the code nor the model sees them. See
[WebAssembly connectors](https://github.com/InCentru/incentru/blob/main/docs/wasm-connectors.md)
for the whole picture.

This repository holds the same starter connector twice, for the helpdesk API that `incentru demo`
serves:

| Directory | Language | Actions |
|---|---|---|
| [`go`](go) | Go or TinyGo, with the [Go SDK](https://github.com/InCentru/incentru/tree/main/sdk/go) | `list_tickets`, `get_ticket`, `create_ticket` |
| [`rust`](rust) | Rust, with the [Rust SDK](https://github.com/InCentru/incentru/tree/main/sdk/rust) | `search_articles`, `get_article`, `close_ticket` |

Each directory is a complete integration, in the layout the
[integrations repository](https://github.com/InCentru/integrations) uses:

```
connector.json   what the connector is: key, connection fields, actions, privacy defaults
logo.svg         its logo
README.md        a short description, and a reference part generated from connector.json
CHANGELOG.md     a "## <version>" section for every release
compat.json      the system and the API version the fixtures were written for
build.json       how to build connector.wasm reproducibly, in a container
tests/*.json     fixtures: a call, the answers a stand-in server gives, and the expected result
src/             the code
```

## Start

1. Select **Use this template** on GitHub to create your own repository, and clone it.
2. Keep the directory of the language you want and delete the other one. In Go, you can also
   delete `.github/tinygo-build.json` if you do not want the TinyGo build.
3. Rename the directory to your connector's key, a name in lower-case letters, digits and `_`
   such as `acme_tickets`.
4. In `connector.json`, set `key` to the same name, and `name`, `publisher`, `description` and
   `category` to yours. Then describe the connection (`connection.fields`, and `auth` when the host
   should sign requests in), the actions with their input and output schemas, and the privacy
   classes of the fields they return. [Write a connector](https://github.com/InCentru/incentru/blob/main/docs/write-a-connector.md)
   and the [connector contract](https://github.com/InCentru/incentru/blob/main/docs/connector-contract.md)
   describe every key. `incentru connector schema` prints the JSON Schema of the file, for your
   editor.
5. Write a handler for each action in `src`. In Rust, also rename the crate in `src/Cargo.toml` and
   the file name in the `cp` of `build.json` to match it (`my-connector` builds
   `my_connector.wasm`). In Go, rename the module in `src/go.mod`.
6. Write fixtures in `tests/`: at least one per action, and one for the connection test.
7. Set `system` and the API version in `compat.json`, and write the top of `README.md` (everything
   above the `<!-- generated below: do not edit -->` line).

## Build

The reproducible build runs the image and command in `build.json`, with the directory mounted
read-only, and gives the same bytes on every machine. It needs Docker and Go:

```sh
go install github.com/InCentru/incentru/tools/integrations@3fad79bccd2744d17f80b91830176b1f0b9840bf
integrations build go -out go/connector.wasm
```

While you write the code, the toolchain on your machine is quicker:

```sh
# Go 1.24 or later
cd go/src && GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -trimpath -ldflags=-s -o ../connector.wasm .

# TinyGo 0.45 or later: a module about a quarter of the size
cd go/src && tinygo build -target=wasip1 -buildmode=c-shared -no-debug -o ../connector.wasm .

# Rust, with the wasm32-wasip1 target (rustup target add wasm32-wasip1)
cd rust/src && cargo build --release --target wasm32-wasip1 && cp target/wasm32-wasip1/release/starter_helpdesk_rust.wasm ../connector.wasm
```

To build the Go connector with TinyGo in the reproducible build too, replace `go/build.json` with
`.github/tinygo-build.json`. In `rust/build.json`, the toolchain version that the command installs
must be the version of the image.

## Check and test

Install the `incentru` command (see its
[README](https://github.com/InCentru/incentru#readme)), or build it from the same commit:

```sh
go install github.com/InCentru/incentru/cmd/incentru@3fad79bccd2744d17f80b91830176b1f0b9840bf
```

Then, with `connector.wasm` built:

```sh
incentru connector check go                       # connector.json and the module agree with the contract
incentru connector test --require-coverage go     # run the fixtures; fail if an action has none
integrations readme go                            # rewrite the generated part of README.md
```

Running `connector test --live` also runs live scenarios from `tests/live/*.json` against a real
system; see [Check and fixtures](https://github.com/InCentru/incentru/blob/main/docs/wasm-connectors.md#check-and-fixtures).

## Try it

Install the module from its directory, add a connection, and connect your AI tool:

```sh
incentru integrations install --dev go
incentru connection add starter_helpdesk_go --name my-helpdesk \
  --set base_url=https://helpdesk.example.org --secret api_key
incentru setup <tool>
```

A module installed with `--dev` is marked as not verified wherever incentru lists connectors.

## Continuous integration

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) builds every directory with a
`connector.json` with its `build.json`, then checks it, runs its fixtures and checks its generated
README part. It keeps the built `connector.wasm` files as a workflow artifact. A second job builds
each Go connector with TinyGo. `INCENTRU_REF` in the workflow names the incentru version whose tools
it uses.

## Release

Raise `version` in `connector.json` and add a `## <version>` section to `CHANGELOG.md` with what
changed, in plain words. Do not commit `connector.wasm`: a release builds it from `build.json`.

To publish your connector in the incentru marketplace, copy its directory to
`integrations/<key>/` in the [integrations repository](https://github.com/InCentru/integrations)
and open a pull request; its
[contributing guide](https://github.com/InCentru/integrations/blob/main/CONTRIBUTING.md) describes
what is accepted. [Integration releases](https://github.com/InCentru/incentru/blob/main/docs/integration-releases.md)
describes how a release is built, signed and checked.

## License

Apache-2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
