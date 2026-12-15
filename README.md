# Graftcode Gateway (GG)

Native gateway that hosts your modules behind WebSocket, HTTP, optional TCP, and optional HTTP/2 servers. It can run **Graftcode Vision** (web UI) and the **Graftcode Module Analyzer (GMA)** for a graph view of loaded modules.

Installers and archives are published on [GitHub Releases](https://github.com/grft-dev/graftcode-gateway/releases).

## Installation

### Windows

```powershell
iwr https://grft.dev/get | iex
```

### Linux / macOS

```bash
curl -fsSL https://grft.dev/get | sh
```

## Usage

All Graftcode Gateway CLI options are optional.

GG can be used just by launching it in a directory which contains the modules to host. By default, GG will scan the current directory for modules and try to detect the runtime. If you want to specify the modules and runtime explicitly, use the `--modules` and `--runtime` options.

See Known issues below for common pitfalls and troubleshooting tips, especially when communication with the gateway fails or modules are not loaded.

Run `gg --help` (or `gg.exe --help` on Windows) for the full CLI.

You may pass the main module path as the **first positional argument** instead of `--modules` (for example: `./gg ./MyApp.dll --port 8888`). If both are provided, `--modules` takes precedence.

Option names are case-insensitive (for example `--httpport` and `--httpPort` are equivalent).

### CLI options

| Option | Default | Description |
|--------|---------|-------------|
| `--runtime` | `auto` | Runtime to host: `auto`, `clr`, `netcore`, `java`, `jvm`, `python`, `python27`, `ruby`, `nodejs`, `php` |
| `--modules` | *(empty)* | Comma-separated list of modules to host (DLLs, JARs, package paths, etc.) |
| `--config` | *(empty)* | Path to a JSON config file or inline JSON string (see [Plugin server config](#plugin-server-config)) |
| `--paymentConfig` | *(empty)* | Path to an agent-payments JSON file, or inline JSON. Omit to run without payments. When set, `merchantId` and `network` are required, along with signing keys, at least one provider plugin, and at least one paid tool (see [Agent payments](#agent-payments)) |
| `--projectKey` | *(empty)* | Project key for portal authentication and project metadata. Use `env:jwt` form (for example `dev:eyJ...`) or a bare JWT. Get your key from [Graftcode Portal](https://portal.graftcode.com/). |
| `--gatewayName` | *(empty)* | Stable gateway name sent to GSMU. When set, GSMU finds or creates that gateway and later runs reuse it. When omitted, GSMU assigns a new random name each run (for example `false-candlewood`). GG and Vision always show the name returned by GSMU. |
| `--endpoint` | `https://grft.dev` | Graftcode API endpoint URL used for GSMU upload and related services |
| `--port` | `80` | WebSocket server port |
| `--httpPort` | `81` | HTTP server port for Graftcode Vision (used when `--GV` is enabled) |
| `--tcpPort` | `82` | TCP server port when `--tcpServer` is enabled |
| `--http2Port` | `83` | HTTP/2 server port when `--http2Server` is enabled |
| `--GV` | `true` | Host Graftcode Vision and the informational HTTP routes (`/ugm`, `/idl`, `/discover`, package commands, and the rest). Pass `--GV=0` to hide Vision and those routes. `/`, `/status`, and `/GV` still return `200` with body `OK`. WebSocket `/ws`, TCP, HTTP/2 `POST /h2`, `/mcp`, and `/run` (with `--runEndpoint`) stay available. Stays on when GMA or GSMU is off |
| `--GMA` | `true` | Run the Graftcode Module Analyzer to build the Unified Graft Model. Pass `--GMA=0` to skip analysis. Turning GMA off also turns GSMU off. Model routes then return `200` with `GMA is disabled. Not enough data to display the model.` |
| `--GSMU` | `true` | Upload the Unified Graft Model to GSMU and supply installation-command data. Pass `--GSMU=0` to skip the upload. Forced off when GMA is off. Installation-command routes then return `200` with `GSMU is disabled. Not enough data to build the installation command.` |
| `--wsMaxInFlightPerConnection` | `8` | Maximum number of requests processed concurrently per WebSocket connection (1-1024). Further requests are queued in arrival order up to 1,024 frames or 16 MiB; exceeding either limit closes the connection. Responses retain request order |
| `--types` | *(empty)* | Comma-separated list of types to expose from hosted modules |
| `--methods` | *(empty)* | Comma-separated list of methods to expose from hosted modules. A name is a method name (`Add`) or a type-qualified one (`MyNamespace.MyClass.Add`); `*` and `?` wildcards are allowed and matching ignores case. Combines with `--types` (both must match). Empty means no filtering. See [Filtering methods with `--methods`](#filtering-methods-with---methods) |
| `--tcpServer` | `false` | Enable the TCP server |
| `--http2Server` | `false` | Enable the HTTP/2 server |
| `--runApp` | `false` | Run the hosted application entry point |
| `--runEndpoint` | `false` | Enable the experimental `POST /run` endpoint (WebSocket/HTTP port and HTTP/2). Off by default: without the flag `/run` returns `404` like any unknown route. It has known limitations, including no per-call `--methods` enforcement (Task 5458) |
| `--initMethod` | *(empty)* | Static method to invoke after modules are loaded. Use `Class.Method` (C#, Java, Python, Node.js) or `Class::method` (Ruby, PHP) |
| `--initMethodArgs` | *(empty)* | Optional comma-separated arguments for `--initMethod`. Values are passed as strings, numbers, or `true`/`false` |
| `--mcpBaseClass` | *(empty)* | Optional declaring type FQN from the UGM (for example `MyAsm.MyNs.MyClass`, `com.app.Util`, `package.module`, `MyModule::MyClass`, or `My\Php\Class`) used when MCP `tools/call` uses a bare method name, `params.class` is empty, and the name is not in the MCP registry. Dotted names are normalized for Ruby and PHP. |
| `--noVersioning` | `false` | Disable versioning for hosted modules |
| `--keepVersioning` | `true` | Enable versioning for hosted modules |
| `--useContext` | `false` | **[DEPRECATED]** Previously enabled Graftcode Context manually. Context is now auto-detected at startup when the hosted module provides it |
| `--corsAllowedOrigins` | *(empty)* | Comma-separated CORS origin allowlist (for example `http://localhost:3000,https://app.example.com` or `*`) |
| `--corsConfig` | *(empty)* | Path to a CORS config file (`key=value` format) |
| `--doNotExtractBinaries` | `false` | Do not extract bundled binaries; you must provide them yourself |
| `--doNotExtractGMA` | `false` | Do not extract the bundled Graftcode Module Analyzer; you must provide the `GMA` directory yourself |
| `--doNotExtractGVFE` | `false` | Do not extract the bundled Graftcode Vision frontend; you must provide the `GVFE` directory yourself |
| `--graftOnly` | `false` | Generate and publish the Unified Graft Model without starting any servers |
| `--singleRequest` | `false` | Single-request mode: load the module and the payment config without starting any servers (every server toggle is off). MCP requests are handled one at a time through the `gg_mcp_handle` C API (PHP SDK: `GraftcodeGateway::handleMcp`), so each request can come from a short-lived process. Requests other than `initialize` are accepted without a session created by that process. Only for a host that embeds GG through the C API (see [Embedding GG through the C API](#embedding-gg-through-the-c-api)); the `gg` executable stops at startup with an error |
| `--webSocketServer` | `true` | Start the WebSocket server on `--port`. It also serves `/mcp` and Graftcode Vision. Pass `--webSocketServer=0` to disable it; its port is then not checked or listed |
| `--httpServer` | `true` | Start the HTTP server on `--httpPort` (it runs only with `--GV`). Pass `--httpServer=0` to disable it; its port is then not checked or listed |
| `--mcp` | `true` | Serve MCP: `/mcp` and `/mcpmodel` on the WebSocket, HTTP and HTTP/2 servers, and the `gg_mcp_handle` C API. Pass `--mcp=0` to disable it; `/mcp` and `/mcpmodel` then answer 404 and `gg_mcp_handle` returns status 404 with a JSON-RPC error (-32601, `MCP is disabled (--mcp=0)`) |
| `--verbosity` | `warning` | Console verbosity: `debug`, `info`, or `warning`. `debug` prints debug and above, leaves GMA and Hypertube logs visible, and prints the summary table after the server lines. `info` prints info and above, leaves GMA and Hypertube logs visible, and prints the summary table after the server lines. `warning` shows the startup logo and a progress line, clears Hypertube lines once the runtime is up, clears GMA traces after analysis, then prints the installation commands and the summary table. `--graftOnly` uses the same logo and progress line, clears those lines too, and prints the IDL instead of the summary table. `GG_VERBOSITY` overrides this option when set |

### Versioning

Versioning behavior is resolved after CLI and environment-variable parsing:

- Without a `--projectKey` (or `GC_PROJECT_KEY`), the gateway runs in standalone mode and **disables versioning** by default.
- `--keepVersioning` (default `true`) re-enables versioning even without a project key.
- `--noVersioning` explicitly disables versioning regardless of project key.

The WebSocket server always starts. Graftcode Vision, its HTTP server, and the informational GET routes are served only when `--GV` is enabled (default). When Vision is off, `GET /`, `GET /status`, and `GET /GV` still return `200` with body `OK`. `/mcp` and `/run` (with `--runEndpoint`) stay available.

### Runtimes (typical setups)

- **`auto`** — Let GG detect the runtime (default)
- **`netcore`** — latest .NET (Core) runtime installed on machine. Supported versions: .NET Core 3.1, .NET 5 or newer
- **`clr`** — .NET Framework runtime installed on the machine; 4.8 or newer
- **`java` / `jvm`** — Java installed on the machine; `JAVA_HOME` should point at the JDK; Java 8 or newer
- **`python`** — Python 3.6 or newer installed on the machine. GG loads the Python shared library (`python3XX.dll`, `libpython3.XX.so`, `libpython3.XX.dylib`), see [Runtime library discovery](#runtime-library-discovery)
- **`python27`** — Python 2.7 installed on the machine
- **`ruby`** — Ruby 3.0 or newer installed on the machine (up to Ruby 4.0). GG loads the Ruby shared library (`x64-ucrt-ruby340.dll`, `libruby.so`, `libruby.dylib`). With RubyInstaller keep `bin\ruby_builtin_dlls` next to the Ruby DLL
- **`nodejs`** — built in. GG ships its own Node.js 22 library, nothing to install
- **`php`** — Thread Safe PHP 8.5 built with the embed SAPI (PHP 8.4 on Windows ARM64). GG loads `php8ts.dll`, `libphp.so` or `libphp.dylib`; the `php` CLI alone and the NTS `php8.dll` are not enough

### Examples

```bash
./gg /path/to/your.dll --port 8888 --httpPort 8889
./gg /path/to/package/dir --port 8888 --httpPort=8889
./gg /path/to/your.jar --port 8888 --httpPort 8889
./gg /path/to/lib.dll --http2Server --http2Port 8989 --tcpServer --tcpPort 8990
./gg /path/to/lib.dll --httpPort 8888 --corsConfig ./cors.config
./gg /path/to/lib.dll --types MyClass.MyClass --methods Add,Subtract
./gg --runtime netcore --types MyNamespace.MyClass --http2Server
./gg /path/to/lib.dll --projectKey env:eyJ... --gatewayName my-gateway
./gg /path/to/lib.dll --projectKey env:eyJ...
```

When no module path is provided, GG uses `AnalyzeLocalRuntime` (via GMA, enabled
by default) to analyze types already loaded in the process. In this mode, set
`--runtime` explicitly and pass `--types` (and optionally `--methods`).

### Filtering methods with `--methods`

`--methods` narrows the hosted methods the same way `--types` narrows the hosted types, and applies only when it is passed.
GG hands the list to GMA, so the Unified Graft Model, the Graft (`--graftOnly` and the hosted installation commands), the IDL,
Graftcode Vision and the MCP `tools/list` contain only the matching methods. When `--types` is passed too, a method must belong
to a matching type and match `--methods`.
When `--methods` admits an instance method of a type, GMA also keeps that type's constructors, so the instance method can be
called without listing the constructor. Types whose admitted methods are all static get no constructor.

```bash
./gg /path/to/lib.dll --types MyNamespace.Calculator --methods Add,Subtract
./gg /path/to/lib.dll --methods "MyNamespace.Calculator.Add,Get*"
```

Names in `--methods` that match no analyzed method (wildcards excepted) are listed in a `[GG] Methods in --methods not found ...`
warning at startup.
`--methods` is an analysis filter, not an access-control boundary: GG does not check it per call, so methods left out of the
Graft can still be invoked over MCP `tools/call`, `POST /run` (when enabled with `--runEndpoint`) and the WebSocket, TCP and HTTP/2 Hypertube transports.

### Startup checks and the graftability report

GG stops with a message that says what to change when it cannot host a module: no supported module files in the
scanned directory, a file whose runtime it cannot detect, an unsupported `--runtime`, modules with different runtimes,
a .NET or Java directory instead of a `.dll` / `.jar` (also with an explicit `--runtime netcore` or `--runtime java`), or a module that exposes no public types or no methods and no properties.
When no type matches `--types`, GG stops with an error. When only some names in `--types` match no analyzed type, GG warns
and lists them; the other types are hosted.

When it analyzed modules, GG prints a graftability report as a warning with stable `[GG]` labels, before the installation
commands and the Summary table (or the IDL in `--graftOnly`). `--graftOnly` always prints it; in the default hosted mode it is
printed only when some types are excluded, so a start without problems stays quiet. The report is not fatal and, when printed,
is shown at every verbosity level, including the quietest (`warning`). Names from `--types` that match no type are listed
in a `[GG] Types in --types not found ...` line. The report lists the types whose members use
types that cannot be included in a downloadable Graft, names the supported types and suggests a `--types` filter with them.
A `--types` filter is what limits the hosted or published surface in both modes; it is not reserved for `--graftOnly`.
The suggested command includes `--graftOnly` only when the current run used that flag. A type that uses an excluded type of the same
module is excluded too, so the suggested filter is complete. Type names
follow GMA's `--types` format for the runtime: `Namespace\Class` for PHP, `Module::Class` for Ruby, `Namespace.Class` otherwise.
Each issue names its member, for example `GetRows() return type`, `Send() parameter client` or `property Http`.
The rules follow Graftcode Vision. In addition, complex types from framework assemblies of the hosted runtime (for example
`System.Net.Http.HttpClient` for .NET or `java.net.http.HttpClient` for Java) are reported, because the Graft package generator rejects them:

```text
[GG] Unsupported or excluded types
[GG]   MyNamespace.Reports: 1 method can't be included in the Graft - they use unsupported types
[GG]     GetRows() return type: Generic type `System.Collections.Generic.List<MyNamespace.Row>` cannot be included in a downloadable Graft.
[GG] Supported types: 2, excluded types: 1
[GG] Graft-compatible types: MyNamespace.Calculator, MyNamespace.Row
[GG] Apply a `--types` filter when hosting with GG to expose only graft-compatible facades.
[GG] Suggested command: gg --graftOnly --endpoint https://grft.dev --runtime netcore --modules ./MyLibrary.dll --types MyNamespace.Calculator,MyNamespace.Row
```

With `--graftOnly`, when every analyzed type is supported (with or without `--types`), the report ends with
`[GG] All analyzed types can be included in a downloadable Graft.` In hosted mode nothing is printed in that case; when types
are excluded, the suggested command is the same but starts with `gg` rather than `gg --graftOnly`.

With `--graftOnly`, GG starts no servers (the settings show `Servers: not started (--graftOnly)`) and needs GMA:
with `--GMA=0` it stops with an error.

### MCP (Model Context Protocol)

GG exposes hosted module methods as MCP tools via Streamable HTTP at `POST /mcp`.

| Server | Default port | MCP endpoint |
|--------|--------------|--------------|
| HTTP (Drogon) | `--httpPort` (81) | `http://localhost:81/mcp` |
| WebSocket (uWebSockets) | `--port` (80) | `http://localhost:80/mcp` |
| HTTP/2 (optional) | `--http2Port` (83) | `http://localhost:83/mcp` |

Example MCP client config (Streamable HTTP):

```json
{
  "mcpServers": {
    "graftcode-gateway": {
      "url": "http://localhost:81/mcp"
    }
  }
}
```

Clients that only support stdio MCP servers can bridge over HTTP with `mcp-remote`:

```json
{
  "mcpServers": {
    "graftcode-gateway": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:81/mcp"]
    }
  }
}
```

`POST /mcp` handles JSON-RPC (`initialize`, `tools/list`, `tools/call`). `GET /mcp` returns 405. `DELETE /mcp` with `Mcp-Session-Id` ends the session.

**Single-port HTTP/2 mode:** When your deployment can expose only one port, enable the HTTP/2 server and use it for both the binary graft protocol and MCP:

- `POST /h2` — binary byte-array protocol (HTTP/2 clients)
- `POST /mcp` — MCP Streamable HTTP (HTTP/1.1 or HTTP/2)

```bash
./gg ./MyApp.dll --http2Server --http2Port 8989
```

Point MCP clients at `http://localhost:8989/mcp`. Standard MCP clients use HTTP/1.1, which the gateway accepts on the same port alongside HTTP/2 for graft traffic.

The HTTP/2 port also exposes the same informational GET routes as the WebSocket port when `--GV` is enabled (`/gatewayname`, `/http2port`, `/mcpport`, `/ugm`, `/libraries`, `/discover`, `/idl`, `/mcpmodel` (only with `--mcp`), package install commands, etc.). `GET /`, `GET /status`, and `GET /GV` return `200` with body `OK` even when Vision is off.

A notification (a JSON-RPC message without `id`) always gets `202` with an empty body, also for an unknown method (for example `notifications/cancelled`) or invalid params.

### Embedding GG through the C API

`graftcode-gateway-sdk` loads `libgraftcode_gateway_api` (`gg_api.h`) into the host process and checks `gg_api_version()` against the `GG_API_VERSION` it was written for (currently 2). `gg_mcp_handle` handles one MCP request without a network server (with `--singleRequest`, or next to the servers):

```c
gg_status gg_mcp_handle(const uint8_t* body, size_t body_len, const char* session_id_utf8, gg_mcp_response* response_out);
void gg_mcp_response_free(gg_mcp_response* response);
```

- The body is passed with its length (it is not NUL-terminated). On `GG_STATUS_OK` the `gg_mcp_response` holds the HTTP status and three GG-allocated byte buffers (`data`, `len`): the JSON-RPC response body (empty for 202 and 403), the `Mcp-Session-Id` and the `MCP-Protocol-Version` values. Free it with `gg_mcp_response_free`, which zeroes it and is safe to call on a zeroed or null response.

- Each request runs on a thread of a fixed-size GG pool; more concurrent calls wait for a free thread.
- Send-command callbacks (calls into the hosted runtime) run on that GG thread with `GG_CALLBACK_DISPATCH_DIRECT` (the default). With `GG_CALLBACK_DISPATCH_QUEUED` the thread that calls `gg_mcp_handle`, `gg_wait` or `gg_poll` runs them. Hosts that cannot run code on other threads (for example PHP) must call `gg_set_callback_dispatch_mode(GG_CALLBACK_DISPATCH_QUEUED)` before `gg_start`.
- `gg_mcp_handle` must not be called from a send-command callback: it returns `GG_STATUS_INVALID_ARGUMENT`.
- When startup fails (for example a payment config error), `gg_mcp_handle` returns `GG_STATUS_START_FAILED` and `gg_last_error` holds the cause. `gg_mcp_response_free` does not change `gg_last_error`.
- After `gg_stop`, `gg_wait` returns only when the running `gg_mcp_handle` calls have finished.

### CORS config file (`--corsConfig`)

Pass a file path with `--corsConfig` to control CORS from configuration instead of code.

Supported keys:

- `allowedOrigins` or `origins`
- `allowedMethods` or `methods`
- `allowedHeaders` or `headers`
- `exposedHeaders` or `exposeHeaders`
- `allowCredentials` or `credentials` (`true/false`, `1/0`, `yes/no`)

Example `cors.config`:

```ini
# Comma-separated values
allowedOrigins=http://localhost:3000,https://app.example.com
allowedMethods=GET,POST,PUT,PATCH,DELETE,OPTIONS
allowedHeaders=content-type,authorization,MCP-Protocol-Version,Mcp-Session-Id
exposedHeaders=Mcp-Session-Id,MCP-Protocol-Version
allowCredentials=false
```

Notes:

- If `allowedOrigins` is empty or missing, CORS headers are not added.
- If `allowedOrigins=*` and `allowCredentials=true`, gateway responds with request origin (not `*`) to keep browser behavior valid.
- `--corsAllowedOrigins` works without a config file; when both are provided, values from `--corsConfig` are applied during startup and can override CLI defaults.

## Environment variables

Environment variables are read after CLI parsing and override matching CLI values.

| Variable | Purpose |
|----------|---------|
| `GG_GV` | Overrides `--GV`. `1` or `true` hosts Graftcode Vision and informational routes; `0` or `false` hides them |
| `GG_GMA` | Overrides `--GMA`. `0` or `false` skips module analysis and forces GSMU off |
| `GG_GSMU` | Overrides `--GSMU`. `0` or `false` skips uploading the model. Has no effect while GMA is off |
| `GG_VERBOSITY` | Overrides `--verbosity`. `debug`, `info`, or `warning` |
| `GSMU_ENDPOINT` | When set, overrides the gateway endpoint from `--endpoint` (default CLI value is `https://grft.dev`) |
| `GC_PROJECT_KEY` | Project key in `env:token` form (for example `dev:eyJ...`) or as a bare JWT; when set, overrides `--projectKey` |
| `UWS_HTTP_MAX_HEADERS_SIZE` | Max HTTP request header size in bytes for the WebSocket/HTTP listener. Default is `16384` |

### Runtime library discovery

GG hosts every runtime in-process (in-memory channel). .NET uses the latest runtime installed on the system, Java uses `JAVA_HOME` and Node.js is built in. Python, Ruby and PHP need the runtime's shared library, not only the interpreter executable. These variables are read by the Hypertube runtime loader, not by the CLI, and do not override CLI options. The library is resolved in this order:

1. `runtimePath` set for the runtime's channel in the Hypertube configuration
2. The `HYPERTUBE_*_RUNTIME_PATH` variable below, with the full path to the library
3. The library file name in the system library search path: `PATH` on Windows, `LD_LIBRARY_PATH`, the ldconfig cache and default directories on Linux, dyld search paths on macOS

| Variable | Purpose |
|----------|---------|
| `HYPERTUBE_PYTHON_RUNTIME_PATH` | Full path to the Python shared library, for example `C:\Python313\python313.dll` or `/usr/lib/x86_64-linux-gnu/libpython3.13.so` |
| `HYPERTUBE_PYTHON_VERSION` | Python version to load from the system library search path: `3.13` on Linux and macOS, `313` on Windows. Without it GG tries Python 3.14 down to 3.6 |
| `HYPERTUBE_RUBY_RUNTIME_PATH` | Full path to the Ruby shared library, for example `C:\Ruby34-x64\bin\x64-ucrt-ruby340.dll` or `/usr/local/lib/libruby.so.3.4` |
| `HYPERTUBE_PHP_RUNTIME_PATH` | Full path to the Thread Safe PHP embed library, for example `C:\php85\php8ts.dll` or `/opt/php/8.5/lib/libphp.so` |


## Agent payments

When `--paymentConfig` is set, GG speaks the agent payment protocol (x402 over MCP) for the tools listed in that file. A native payment provider plugin (loaded with `LoadLibrary`/`dlopen`) talks to the payment service. Without `--paymentConfig`, GG runs as before.

The value may be a file path or inline JSON. Secrets use `{"secretRef":"env:NAME"}` and are resolved at startup. A missing environment variable, or a signing key shorter than 16 characters, stops GG. Typical variable names are `GRAFTCODE_PAYMENT_HMAC_KEY` for `challengeKey` and `GRAFTCODE_PAYMENT_CONTEXT_KEY` for `contextKey` (the same variable `Graftcode.Payment` reads). `GG_NODE_NAME` is optional; if it is unset, GG uses `nodeName` from the file, or `gg`.

Required fields in the file: `merchantId`, `network` (GG will not start if either is missing or empty), `challengeKey`, `contextKey`, `providers` (at least one), and `tools` (at least one paid tool).

Pricing for each paid tool:

- **`offer`** (the default when `pricing` is omitted; the offer key then defaults to the tool name). On a 402 with no proof, GG always calls `PaymentProviderQuote` on the plugin for the current offer price. When the client sends a signed challenge, GG uses the amount and currency from that challenge and does not quote again.
- **`sdk`** (`"pricing":{"mode":"sdk","class":"...","method":"..."}`). The merchant module computes the quote from the tool arguments. That method is not an MCP tool. The quote must return a `reference`, which GG passes to the provider in `createSession` and `verify`. Whether the computed price can be charged depends on the provider. The Zevio plugin maps `reference` to a Zevio offer (`offers` or a `qr_...` id), reads that offer again and rejects the session with `price_mismatch` unless the computed amount and currency equal the offer price exactly, because Zevio's `POST /payments/{qrId}` has no amount field. With Zevio, `sdk` mode therefore cannot charge dynamic prices; it only picks one of the predefined offers.

Plugin libraries are resolved like transport plugins: a relative `library` is searched next to the config file, then in the process working directory, then next to the gg executable. The loader requires ABI version 2, including the `PaymentProviderQuote` export.

Payment proofs:

- A proof that GG cannot use (`params._meta["x402/payment"]` that is not `{"x402Version":2,"challenge":"..."}`, a challenge that is not a Graftcode challenge token, or one that was changed or signed with another key) gets an error result only: `isError: true` with `structuredContent` `{"x402Version":2,"error":"payment_malformed" | "challenge_malformed" | "challenge_signature_invalid","detail":"...","resource":{"tool":"..."},"accepts":[]}`. GG does not ask the provider for a quote and does not open a checkout session; the client gets a new quote by calling the tool again without `x402/payment`. The answer contains no values the client sent.
- Replaying a challenge that was already paid is by design: GG does not keep a list of used challenges. Each call with that challenge is verified with the provider again and, while the challenge is valid, the tool runs again. A module that must run once per payment uses `x-graftcode-payment-consumption-key` (or `x-graftcode-payment-id`) to detect the repeat.
- A payment covers only the GG that charged it. Every GG drops incoming `x-graftcode-*` headers, so in a GG-to-GG chain (a module behind one GG calling a module behind another GG) the payment is not passed on. A paid tool behind the second GG must be paid at that GG through MCP; a module there that calls `PaymentContext.TakeRequired` on a call that came in through a graft gets "no payment" (`payment_context_missing`).

Request headers:

- `Authorization` and `Cookie` are forwarded to the hosted module like every other request header (Graftcode Context headers), by design: the module may need the caller's identity. GG never logs header values, only names and lengths. Headers named `x-graftcode-*` are reserved for GG and are dropped when a client sends them.

### Pending payments are remembered by the host

GG keeps no record of the payment requests it issued. Several GG instances can serve the same paid tool, and with `--singleRequest` every request may come from a new process, so GG never looks up an earlier request:

1. A `tools/call` of a paid tool without a proof gets a quote, opens a new checkout session with the provider plugin (`createSession`; `metadata.challenge_id` is a new random challenge id) and answers `PaymentRequired` with `error` `payment_required` and `accepts[0].extra` holding `challenge`, `paymentUrl`, `shortUrl` and `expiresAt`. Every such call creates a new session and a new link, even when the arguments are identical.
2. How `PaymentRequired` is answered depends on `paymentRequiredResponse` in the payment config:
   - `toolResult` (default): a tool result with `isError: true`, `structuredContent` = `PaymentRequired`, and a text that names the payment link and says to call the tool again with the same arguments (for hosts that show only text).
   - `urlElicitation`: a JSON-RPC error `-32042` (MCP `URLElicitationRequiredError`). `error.data.elicitations[0]` is `{"mode":"url","elicitationId":"<challenge id>","url":"<paymentUrl>","message":"..."}`, and `error.data` also holds every `PaymentRequired` field. Only `payment_required` and `payment_pending` use this form; other payment errors stay tool results.
3. The challenge is the only state. It is signed with `challengeKey` and carries the tool, `argsHash` (`sha256:` of the arguments as canonical JSON: keys sorted at every level, no whitespace), the amount, the currency and the expiry.
4. After paying, the client repeats the same call with the same arguments plus the proof, in either form:
   - `params._meta["x402/payment"]` (wins when both are sent): the x402 envelope `{"x402Version":2,"accepted":{"scheme":"<accepts[0].scheme>"},"payload":{"challenge":"<challenge>"}}` or the short form `{"x402Version":2,"challenge":"<challenge>"}`. In the envelope, `accepted.scheme` must match the scheme of the challenge.
   - the reserved `x402Payment` argument, for hosts that forward only tool arguments: the same object, that object as a JSON string, or the bare challenge string. It is not listed in the tool schema, and GG removes it before computing `argsHash` and calling the tool.

   GG checks the signature, tool, arguments, merchant, provider and expiry, then asks the plugin (`verify`) whether the session was paid. The Zevio plugin calls `GET /payments` and looks for the payment whose `metadata.challenge_id` is the challenge id. Not paid yet: `payment_pending` with the same challenge and link. Paid: the tool runs and the result gets `_meta["x402/payment-response"]`.

A client that repeats the call without the proof (for example an AI agent that only read "call it again with the same arguments") gets a new session and a new link, and the payment it made is never matched. Remembering the pending payment is the host's job: the app that embeds GG through `graftcode-gateway-sdk` (for example with `gg_mcp_handle` in `--singleRequest` mode), or a proxy in front of GG's `/mcp`.

- **Key**: the customer or MCP session, the tool name and `sha256(toolName + canonical JSON of the arguments)`, without `x402Payment`.
- **Value**: `challenge`, `paymentUrl` and `expiresAt` from `accepts[0].extra`.
- **Store**: a shared store (database table, Redis) when more than one host instance or process serves requests; process memory is lost between PHP-FPM requests and is not shared between pods. Give each entry a TTL that ends at `expiresAt`.
- **Repeated call without a proof**: send it to GG with the stored challenge as the proof. `payment_pending` goes back to the client with the same link; a tool result means paid, so delete the entry. Any other payment error (`challenge_expired`, a failed payment) also deletes the entry, and the call is sent again without a proof for a new quote.

```javascript
// store: shared key-value store with TTL (Redis, a database table), not process memory.
// PaymentRequired is in result.structuredContent (toolResult) or in error.data (urlElicitation, -32042).
const paymentOf = (r) => r.error?.code === -32042 ? r.error.data : (r.result?.isError ? r.result.structuredContent : null);

async function callPaidTool(customerId, request) {
  const { name, arguments: args = {}, _meta = {} } = request.params;
  if (_meta["x402/payment"] || args.x402Payment) return gg.call(request); // the client sent its own proof

  const key = `pay:${customerId}:${sha256(name + canonicalJson(args))}`;
  const pending = await store.get(key);
  const forwarded = pending
    ? { ...request, params: { ...request.params, _meta: { ..._meta, "x402/payment": { x402Version: 2, challenge: pending.challenge } } } }
    : request;

  const response = await gg.call(forwarded);
  const payment = paymentOf(response);
  if (payment?.error === "payment_required" || payment?.error === "payment_pending") {
    const { challenge, paymentUrl, expiresAt } = payment.accepts[0].extra;
    await store.set(key, { challenge, paymentUrl, expiresAt }, { expiresAt });
    return response;                                            // the same link until it is paid or expires
  }
  if (pending) {
    await store.delete(key);                                    // paid, or the challenge can no longer be used
    if (payment?.x402Version) return callPaidTool(customerId, request); // expired or failed: one new quote
  }
  return response;
}
```

The `graftcode-woocommerce` plugin does this on the shop side with a pending WooCommerce order: the order stores `_graftcode_args_hash` (sha256 of the tool name and the canonical JSON of the arguments, `x402Payment` ignored), and a repeated call with the same arguments finds that order first and returns its payment link instead of creating a new order.

## Plugin server config

You can run an external server plugin by passing a config file path or inline JSON to `--config`:

```bash
./gg --config /path/to/plugin-config.json
./gg /path/to/lib.dll --config '{"name":"RabbitmqPlugin","queue":"gg"}'
```

Example config:

```json
{
  "name": "RabbitmqPlugin",
  "queue": "gg",
  "user": "guest",
  "password": "guest",
  "vhost": "/",
  "rpcTimeoutMs": 30000
}
```

`name` is treated as a base library name and mapped by OS:

- Windows: `<name>.dll`
- Linux: `lib<name>.so`
- macOS: `lib<name>.dylib`

The library is searched first in the same directory as the config file (when a file path is used), then in the current working directory.

The plugin library must export both factory functions:

- `CreateServer`
- `DestroyServer`

and return an instance implementing `GraftcodeGateway::IServer`. The gateway calls `configure(jsonConfig, processMessage)` on the plugin before `start()`, passing the JSON config and a callback used to process incoming messages and write responses.

The same `--config` value is also forwarded to the runtime transmitter configuration.

## Known issues

- If Graftcode Gateway does not respond on default ports, check if the ports are not blocked by firewall or used by other applications. You can also specify custom ports using `--port`, `--httpPort`, `--tcpPort`, and `--http2Port` options. Default ports may require elevated permissions on some operating systems. If you encounter permission issues, try using different ports. Default port for WebSocket is set to 80 to be easily accessible, e.g. on web applications without the need to specify port in the URL. If you are hosting a web application on the same machine, make sure to use different ports for the gateway and your application to avoid conflicts.

- If Graftcode Gateway is launched in auto mode it will try to detect the runtime based on the provided modules.

- If `--modules` are not specified, GG will scan current directory for modules to host. If current directory contains many different files, GG may fail to detect the runtime or load modules. To fix this, specify the modules explicitly or run GG in a directory with only the relevant modules.

- If you are hosting .NET Framework runtime (CLR) and your modules target .NET Core, GG may fail to load them. Make sure to use the appropriate runtime for your modules.

- If you are hosting Java runtime and your modules are not packaged as JAR files, GG may fail to load them. Make sure to package your Java modules as JAR files or specify the correct paths to the class files.

- If you are hosting Python runtime and your modules have dependencies that are not installed in the Python environment, GG may fail to load them. Make sure to install all required dependencies in the Python environment before hosting the modules.

- If you are hosting Ruby runtime and your modules have dependencies that are not installed in the Ruby environment, GG may fail to load them. Make sure to install all required dependencies in the Ruby environment before hosting the modules.

- If you are hosting Node.js or PHP runtimes and your modules have dependencies that are not installed in that environment, GG may fail to load them. Install the required packages before hosting the modules.
