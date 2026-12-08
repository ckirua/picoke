# picoke project plan

## Intent and status

picoke aims to provide practical Python utilities built on picop. Crypto now covers Base64, Keccak-256, Ed25519, secp256k1, EIP-712 and Bitcoin signed messages; see the [crypto plan](CRYPTO_PLAN.md) for compatibility differences and remaining verification. The [legacy utility inventory](LEGACY_IDEAS.md) identifies further candidates. Picop is the low-level base, not a catalog to copy.

## Compatibility target

- CPython 3.14+; 3.15 is the default development and primary validation interpreter. Older Python versions are out of scope.
- Initially test both 3.14 and 3.15. `>=3.14` in package metadata expresses the minimum, not proof that an untested future interpreter works.
- Aim for regular and free-threaded builds, but claim each only after testing it. Native builds must be separate for each interpreter and ABI; a free-threaded import must not silently enable the GIL if support is claimed.

## Milestones

### 1. Cryptography: legacy parity and performance

- Implementations cover the legacy public capability families; full interoperability, performance characterization and independent security review remain open.
- Follow the [crypto execution plan](CRYPTO_PLAN.md), including actual legacy comparisons and documented intentional behavior differences.
- Set up CI and decide licensing and distribution metadata before publishing.

### 2. Protocol hardening

- Expand independent interoperability vectors and adversarial coverage for recoverable secp256k1, EIP-712 and Bitcoin signed messages; obtain independent security review.
- Evaluate the eth-account dependency footprint and PyCryptodome version constraint against correctness, portability and measured performance.

### 3. Expand and measure

- Select additional features by concrete need; define their behavior, dependencies and resource lifetime before implementation.
- Measure representative workloads before claiming a performance benefit, and consult picop's public API and safety constraints when a measured use justifies it.
- Document public APIs and limitations; test installed artifacts rather than only the source tree.
- `picoke.ratelimit.TokenBucket` delivers asyncio token-bucket limiting with weighted requests, FIFO ordering, and cancellation without debit. Its Cython implementation uses picop's native monotonic clock; see the [benchmark results](../bench/README.md#cython-implementation). Keep this API independent of future networking utilities.
- `picoke.queues.ByteRing` provides a bounded in-process byte FIFO without payload copies. Keep async waiting and shared-memory IPC separate; see the [queue benchmarks](../bench/README.md#bounded-byte-fifo).
- `picoke.io.files` covers JSON, streaming JSON Lines, filtered text lines, TOML, YAML, and bounded ZIP member reads. See the [file I/O contracts](IO_FILES_PLAN.md) for provider choices, limits, and performance verification.
- `picoke.logging.JSONFormatter` formats structured JSON events for standard-library handlers. Keep sink ownership, background delivery, and transports out of the formatter.
- `picoke.ipc.SharedByteRing` provides a Linux shared-memory SPSC byte queue; see the [IPC plan](IPC_PLAN.md) for lifecycle and validation limits.
- HTTP and WebSocket clients are planned, not implemented; see the [network plan](NETWORK_PLAN.md).

### 4. Harden and prepare a release

- Validate each claimed platform and ABI, including free-threaded correctness and concurrency with the GIL disabled if claimed. Investigate import-time GIL state and use separate builds.
- Follow the [working-version and release policy](RELEASE.md). Finish distribution and vulnerability reporting setup before the first release; document actual support evidence.
- Done when the documented release checklist passes and the release is explicitly approved.

## Next work batch (approved 2026-12-08)

Ordered sequence; each phase gets its own detailed plan and scoped topic branch
when reached. Phases A–C are repo-local; D needs consumer use cases first.

- **A. Free-threaded validation** (Milestone 4 input): build and test picoke on
  CPython 3.14t and 3.15t with the GIL disabled, using separate ABI builds.
  Record build/import/correctness/concurrency evidence per interpreter; decide
  which free-threaded configurations can be claimed. Dependency wheels that
  cannot build free-threaded are documented blockers, not worked around.
  **Status (2026-12-08): validated; support claim made for declared-safe
  modules.** Evidence: 3.14.7+freethreaded and 3.15.0rc2+freethreaded, Linux
  x86-64, separate per-ABI editable builds (all six Cython extensions + both
  pybind11 extensions compiled). GIL-enabled builds: 706 passed / 24 skipped
  (skips are PICOKE_IPC_TEST_HOOKS-gated, pre-existing). GIL-disabled
  (PYTHON_GIL=0): 667 passed, 0 failed; atomic-IPC tests are excluded by the
  existing runtime guards (GIL required, by design). Threaded crypto/base64
  and SPSC ByteRing probes pass under GIL=0. Native modules declare no
  `Py_mod_gil` slot, so imports silently re-enable the GIL unless
  `PYTHON_GIL=0` is set; correctness under true no-GIL execution is proven
  only for the tested surface. Conclusion: free-threaded builds import,
  pass the suite, and survive concurrency probes on 3.14t/3.15t Linux
  x86-64, but picoke does not yet declare GIL-safe operation, so no support
  claim is made. Open decision remains: declaring the slot requires
  per-module audits and a re-verification pass.

  **Update (2026-12-08): `Py_mod_gil` declarations applied and re-verified.**
  Per-module audit (see commit) classified all ten native modules. Eight are
  declared GIL-safe via Cython `# cython: freethreading_compatible=True`
  (six crypto modules, `ratelimit`, `_binary_logging_native`) and one via
  pybind11 `py::mod_gil_not_used()` (`_ipc_native`, caller-owned sync). Two
  remain GIL-requiring and are NOT declared: `queues` (ByteRing, non-atomic
  SPSC fields) and `_atomic_ipc_native` (unlocked global state). Verified per
  ABI (3.14t + 3.15t): declared modules keep the GIL disabled on import under
  the default freethreaded interpreter (no RuntimeWarning); GIL-requiring
  modules re-enable it as before. `PYTHON_GIL=0` full suite: 683 passed /
  5 skipped (atomic-IPC GIL guards); default interpreter: 683 passed / 5
  skipped. Threaded crypto/base64/ratelimit/binary-logging probes and the
  ByteRing SPSC test pass under GIL=0. `_background_writer` now imports
  `queues` lazily so `_binary_logging_native` no longer transitively
  re-enables the GIL. Free-threaded support claim: declared-safe modules on
  3.14t/3.15t Linux x86-64; atomic IPC and ByteRing remain GIL-only.
- **B. Protocol hardening** (Milestone 2): independent interoperability vectors
  and adversarial coverage for recoverable secp256k1, EIP-712, and Bitcoin
  signed messages, per the crypto plan. Independent security review remains
  external and open.
  **Status (2026-12-08): complete.** Added independent interop fixtures:
  secp256k1 recovery signed by eth-account at scalar boundaries 1 and n-1
  (low-S + EIP-2 high-S), BIP-137 compact signature signed by the same
  provider, EIP-191 personal_sign digest/recovery, and ten adversarial
  EIP-712 digests generated with eth-account's TypedDataEncoder plus
  adversarial rejection coverage. All 433 crypto tests pass on CPython
  3.14.7t and 3.15.0rc2 (3.14t full suite: 722 passed, 24 skipped),
  including a `PYTHON_GIL=0` run of the crypto suite. Recorded in
  CRYPTO_PLAN.md.
- **C. Release-readiness hygiene** (Milestone 4): dependency maintenance
  automation (dependabot security updates are currently disabled), reconcile
  the MIT license decision with the package metadata, document the
  vulnerability-reporting flow, and list the PyPI trusted-publishing setup
  steps that require owner action on pypi.org.
  **Status (2026-12-08): complete.** Added `.github/dependabot.yml`
  (github-actions ecosystem, weekly, security-updates note; enabling
  Dependabot security updates in repository settings remains owner action).
  Added README `## License` (MIT, consistent with `pyproject.toml`
  `license = "MIT"` and LICENSE) and `## Security` sections pointing at
  SECURITY.md and GitHub Security Advisories. Recorded the PyPI
  trusted-publishing owner-action checklist in docs/RELEASE.md.
- **D. Network clients Phase 0** (Milestone 3): provider research and decision
  for HTTP/WebSocket per the network plan; blocked on concrete consumer use
  cases.
  **Status (2026-12-08): inventory recorded; decision gate DEFERRED.**
  Added `docs/NETWORK_PROVIDERS.md` with PyPI-verified versions/licenses for
  HTTP (`httpx`, `aiohttp`, `requests`, `urllib3`) and WebSocket
  (`websockets`, `aiohttp`, `websocket-client`) candidates plus a provisional
  reading. No provider selected: Phase 0 requires concrete consumer use cases
  first. Unblocked by recording those use cases, then running the decision
  gate (provider choice, security threat model, contract review).

Update each phase's status here as evidence lands; do not mark a phase complete
without its recorded checks.

## Release candidates

- `0.1.0rc5` (2026-12-08): free-threaded support claim for declared-safe
  modules (#25), protocol-hardening interop/adversarial vectors (#24), and
  release-readiness hygiene (#18, batch C complete). Promotion prepared on
  `chore/release-0.1.0rc5`; tag and GitHub Release follow explicit approval.

## Open decisions

- Specifications and provider choices for later protocol work and other legacy candidates.
- Supported platforms and dependency maintenance policy.
- Project license: MIT decided and recorded (pyproject `license = "MIT"`,
  LICENSE, README License section). Publishing target: PyPI via trusted
  publishing (owner action pending, see RELEASE.md). Publishing
  configuration: `.github/dependabot.yml` added; Dependabot security updates
  and the PyPI pending publisher remain owner actions.
- Which free-threaded configurations can be supported and verified:
  3.14t/3.15t Linux x86-64 validated 2026-12-08 (see batch A status).
  `Py_mod_gil` declarations applied to the eight GIL-safe native modules and
  re-verified per ABI; declared-safe modules are claimed free-threaded on
  3.14t/3.15t Linux x86-64. Atomic IPC (`_atomic_ipc_native`) and ByteRing
  (`queues`) remain GIL-only by design.

Update this plan as decisions are made; mark work complete only with evidence. Picop's existing trackers, benchmark numbers, and release status do not establish picoke's.
