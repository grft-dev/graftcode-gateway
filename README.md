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
| `--GV` | `true` | Host Graftcode Vision and the informational HTTP routes (`/ugm`, `/idl`, `/discover`, package commands, and the rest). Pass `--GV=0` to hide Vision and those routes. `/`, `/status`, and `/GV` still return `200` with body `OK`. WebSocket `/ws`, TCP, HTTP/2 `POST /h2`, `/mcp`, and `/run` stay available. Stays on when GMA or GSMU is off |
| `--GMA` | `true` | Run the Graftcode Module Analyzer to build the Unified Graft Model. Pass `--GMA=0` to skip analysis. Turning GMA off also turns GSMU off. Model routes then return `200` with `GMA is disabled. Not enough data to display the model.` |
| `--GSMU` | `true` | Upload the Unified Graft Model to GSMU and supply installation-command data. Pass `--GSMU=0` to skip the upload. Forced off when GMA is off. Installation-command routes then return `200` with `GSMU is disabled. Not enough data to build the installation command.` |
| `--wsMaxInFlightPerConnection` | `8` | Maximum number of requests processed concurrently per WebSocket connection (1-1024). Further requests are queued in arrival order up to 1,024 frames or 16 MiB; exceeding either limit closes the connection. Responses retain request order |
| `--types` | *(empty)* | Comma-separated list of types to expose from hosted modules |
| `--methods` | *(empty)* | Comma-separated list of methods to expose from hosted modules |
| `--tcpServer` | `false` | Enable the TCP server |
| `--http2Server` | `false` | Enable the HTTP/2 server |
| `--runApp` | `false` | Run the hosted application entry point |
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
| `--verbosity` | `warning` | Console verbosity: `debug`, `info`, or `warning`. `debug` prints debug and above, leaves GMA and Hypertube logs visible, and prints the summary table after the server lines. `info` prints info and above, leaves GMA and Hypertube logs visible, and prints the summary table after the server lines. `warning` shows the startup logo and a progress line, clears Hypertube lines once the runtime is up, clears GMA traces after analysis, then prints the installation commands and the summary table. `--graftOnly` uses the same logo and progress line, clears those lines too, and prints the IDL instead of the summary table. `GG_VERBOSITY` overrides this option when set |

### Versioning

Versioning behavior is resolved after CLI and environment-variable parsing:

- Without a `--projectKey` (or `GC_PROJECT_KEY`), the gateway runs in standalone mode and **disables versioning** by default.
- `--keepVersioning` (default `true`) re-enables versioning even without a project key.
- `--noVersioning` explicitly disables versioning regardless of project key.

The WebSocket server always starts. Graftcode Vision, its HTTP server, and the informational GET routes are served only when `--GV` is enabled (default). When Vision is off, `GET /`, `GET /status`, and `GET /GV` still return `200` with body `OK`. `/mcp` and `/run` stay available.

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

The HTTP/2 port also exposes the same informational GET routes as the WebSocket port when `--GV` is enabled (`/gatewayname`, `/http2port`, `/mcpport`, `/ugm`, `/libraries`, `/discover`, `/idl`, `/mcpmodel`, package install commands, etc.). `GET /`, `GET /status`, and `GET /GV` return `200` with body `OK` even when Vision is off.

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
