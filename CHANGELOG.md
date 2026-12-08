# Changelog

## Unreleased

## 0.1.0rc5

- Declared free-threaded support for the GIL-safe native modules: six crypto
  modules, `ratelimit`, and `_binary_logging_native` via
  `# cython: freethreading_compatible=True`, and `_ipc_native` via
  `py::mod_gil_not_used()`. Verified on CPython 3.14t and 3.15t Linux x86-64
  that declared modules keep the GIL disabled on import and the suite passes
  with `PYTHON_GIL=0`. `queues` (ByteRing) and `_atomic_ipc_native` remain
  GIL-only by design.
- `_background_writer` imports `queues` lazily so `_binary_logging_native`
  no longer transitively re-enables the GIL.
- Added independent interoperability and adversarial vectors for
  recoverable secp256k1, EIP-712, and Bitcoin signed messages (BIP-137,
  EIP-191, eth-account-signed fixtures at scalar boundaries and EIP-2
  high-S).
- Added `.github/dependabot.yml` for GitHub Actions security updates; README
  `## License` (MIT) and `## Security` sections; and a PyPI trusted-publishing
  owner-action checklist in `docs/RELEASE.md`.

## 0.1.0rc4

- Added `picoke.ipc.SharedByteRing`, a bounded Linux shared-memory SPSC byte queue with explicit close and unlink.
- Accelerated shared-memory slot operations with a checked pybind11 extension while retaining process locks and copied-byte ownership.
- Added experimental `picoke.ipc.AtomicSharedByteRing`, a copied-byte SPSC ring for Linux x86-64 GIL-enabled CPython with a distinct atomic shared-memory format.
- Added experimental recoverable atomic SPSC rings with explicit role ownership and manual or automatic recovery after process termination.

## 0.1.0rc3

- Added `picoke.queues.ByteRing`, a bounded single-producer, single-consumer FIFO for immutable bytes on GIL-enabled CPython.
- Added JSON, streaming JSON Lines, filtered text lines, TOML, and YAML file helpers under `picoke.io.files`. TOML writing and YAML use optional extras.
- Added bounded ZIP member reads under `picoke.io.files.zip`, without filesystem extraction.
- JSON Lines writes reuse one encoder per nonempty call; empty inputs still truncate without creating an encoder.
- Added `picoke.logging.JSONFormatter` for compact structured events with standard-library logging handlers.
- Added a bounded background binary writer and structured JSON logging handler with explicit flush, shutdown, and error propagation.
- Added optional MessagePack-framed append-only structured logging with checksums and a bounded streaming reader.
- Reduced copying in MessagePack log framing and optimized complete-frame stream reads without changing the file format.
- Moved binary-log field materialization and validation into a Cython extension while preserving the framed format and field validation semantics.
- Accelerated finite-float validation in binary logging without changing the wire format or accepted numeric values.
- Accelerated fragmented binary-log reads and validation of wide record maps while preserving stream and key-type behavior.

## 0.1.0rc2

- Renamed the distribution and import package from `picore` to `picoke`.

## 0.1.0rc1

- Added Python APIs for Base64, Keccak-256, Ed25519, recoverable secp256k1, EIP-712, and Bitcoin signed messages.
- Native extensions target CPython 3.14 and newer. Python 3.15 is the development default; free-threaded support is not yet claimed.
- Short Base64 decoding validates and decodes in one native pass while preserving strict errors.
- Keccak-256 uses OpenSSL when available for exact `bytes`, accelerating canonical EIP-712 Agent hashing as well.
- Added `picoke.ratelimit.TokenBucket`, a native asyncio limiter with weighted FIFO requests and exact nanosecond refill.
