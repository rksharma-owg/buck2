---
id: remote_execution
title: Remote Execution
---

Buck2 can use services that expose
[Bazel's remote execution API](https://github.com/bazelbuild/remote-apis) in
order to run actions remotely.

Buck2 projects have been successfully tested for remote execution against
[EngFlow](https://www.engflow.com/),
[BuildBarn](https://github.com/buildbarn/bb-remote-execution) and
[BuildBuddy](https://www.buildbuddy.io). Sample project configurations for those
providers are available under
[examples/remote_execution](https://github.com/facebook/buck2/tree/main/examples/remote_execution).

## RE configuration in `.buckconfig`

Configuration for remote execution can be found under `[buck2_re_client]` in
`.buckconfig`.

Keys supported include:

- `engine_address` - address to your RE's engine.
- `action_cache_address` - address to your action cache endpoint.
- `cas_address` - address to your content-addressable storage (CAS) endpoint.
- `tls_ca_certs` - path to a CA certificates bundle. This must be PEM-encoded.
  If none is set, a default bundle will be used. This path contains environment
  variables using shell interpolation syntax (i.e. $VAR). They will be
  substituted before reading the file.
- `tls_client_cert` - path to a client certificate (and intermediate chain), as
  well as its associated private key. This must be PEM-encoded. This path can
  contain environment variables using shell interpolation syntax (i.e. $VAR).
  They will be substituted before reading the file.
- `http_headers` - HTTP headers to inject in all requests to RE. This is a
  comma-separated list of `Header: Value` pairs. Minimal validation of those
  headers is done here. This can contain environment variables using shell
  interpolation syntax ($VAR). They will be substituted before reading the file.
- `instance_name` - an instance name to pass on execution, action cache, and CAS
  requests.

Buck2 uses `SHA256` for all its hashing by default. If your RE engine requires
something else, this can be configured in `.buckconfig` as follows:

```ini
[buck2]
# Accepts BLAKE3, SHA1, or SHA256
digest_algorithms = BLAKE3
```

The RE engine and its cache have to support the digest function that Buck2
uses. Buck2 asks them which digest functions they support, and an action fails
when it needs a server that does not list the function.

## RE platform configuration

Next, your build will need an
[execution platform](../concepts/glossary.md#execution-platform)
that specifies how and where actions should be executed. For a sample platform
definition that sets up an execution platform to utilize RE, take a look at the
[EngFlow example](https://github.com/facebook/buck2/blob/main/examples/remote_execution/engflow/platforms/defs.bzl),
[BuildBarn example](https://github.com/facebook/buck2/blob/main/examples/remote_execution/buildbarn/platforms/defs.bzl),
or the
[BuildBuddy example](https://github.com/facebook/buck2/blob/main/examples/remote_execution/buildbuddy/platforms/defs.bzl).

To enable remote execution, configure the following fields in
[CommandExecutorConfig](../api/build/CommandExecutorConfig.md)
as follows:

- `remote_enabled` - set to `True`.
- `local_enabled` - set to `True` if you also want to run actions locally.
- `use_limited_hybrid` - set to `False` unless you want to exclusively run
  remotely when possible.
- `remote_execution_properties` - other additional properties.
  - If the RE engine requires a container image, this can be done by setting
    `container-image` to an image URL, as is done in the example above.

## Remote caching without remote execution

You can use [bazel-remote](https://github.com/buchgr/bazel-remote) to share
build results while running cache misses locally. For a local trial, start
the cache server on loopback:

```sh
bazel-remote --dir ./buck2-cache --max_size 1 \
  --http_address 127.0.0.1:8080 --grpc_address 127.0.0.1:9092
```

Point Buck2 at the gRPC listener in `.buckconfig`:

```ini
[buck2_re_client]
engine_address = grpc://127.0.0.1:9092
action_cache_address = grpc://127.0.0.1:9092
cas_address = grpc://127.0.0.1:9092
tls = false
```

Buck2 uses `engine_address` to check server capabilities even in cache-only
mode. The example uses plaintext gRPC on loopback. For a shared server, use
TLS and configure access controls for the cache.

In your registered execution platform, set its `CommandExecutorConfig` to
run locally and read from the remote cache:

```python
CommandExecutorConfig(
    local_enabled = True,
    remote_enabled = False,
    remote_cache_enabled = True,
    allow_cache_uploads = True,
)
```

`allow_cache_uploads` lets eligible actions populate the cache. To verify the
setup, build a target with an action that allows cache uploads, then build it
again after cleaning its local outputs with `buck2 clean`. Inspect the
cached-command count in the build summary or run `buck2 log what-ran` to see
which actions used the cache.
