# Zobo Changelog

`zobo` tracks release notes here so `CHANGES.md` remains upstream-owned for
`python-zk/kazoo` merges.

## 3.0.0.dev0 (unreleased)

Preview distribution ahead of `python-zk/kazoo` 2.11.0 (`96f0741`).

### Packaging & Distribution

- Packaged with `hatchling>=1.30.1`, PEP 639 SPDX license expression, and
  PEP 794 `import-names = ["kazoo"]`.
- Includes `kazoo`'s `CHANGES.md` entries for full upstream change history.

### Breaking Changes

- **python:**
  - Python 3.9 support is dropped (`requires-python >= 3.10`) to adopt structural pattern matching (`match`/`case`) in the protocol state machine.
- **security:**
  - `ACL` and `Id` are no longer tuples; they are now slotted, ordered frozen dataclasses. Direct attribute access (`.scheme`, `.id`, `.perms`) should be used. Tuple indexing, length, and iteration are deprecated and emit `DeprecationWarning`. `bool(acl)` and `bool(id)` explicitly return `True` without warning. Non-integer (including `bool`) `perms` values are rejected with `TypeError`, and negative raw integer `perms` values are rejected with `ValueError`. Pickles created with the previous `NamedTuple`-based `ACL` and `Id` classes are not compatible with the new dataclass definitions.
  - `ACL` and `Id` no longer compare equal to plain tuples (`ACL(perms, id) == (perms, id)` is now `False`), `isinstance(acl, tuple)` is `False`, and the `NamedTuple` helpers (`_asdict`, `_replace`, `_fields`) are gone.
  - `ACL.acl_list` is deprecated and emits `DeprecationWarning`; inspect `.perms` with `Permissions` flags instead.
  - `Permissions` is now an `enum.IntFlag`.
  - `OPEN_ACL_UNSAFE`, `CREATOR_ALL_ACL`, and `READ_ACL_UNSAFE` are now immutable `tuple[ACL, ...]` constants (previously mutable `list[ACL]`), and `kazoo.security` declares `__all__`. Code that compares them directly against `list[ACL]` from `get_acls()` or concatenates them with a `list` should convert with `list(...)` or `[*OPEN_ACL_UNSAFE, ...]`.
- **exceptions:**
  - Unified timeout handling onto `KazooTimeoutError(KazooException, TimeoutError)` in `kazoo.exceptions` across threading, gevent, and eventlet handlers (replacing `kazoo.handlers.threading.KazooTimeoutError`, `gevent.Timeout`, and `kazoo.handlers.eventlet.TimeoutError`, and removing `handler.timeout_exception`). Callers that previously caught `kazoo.handlers.threading.KazooTimeoutError`, `gevent.Timeout`, or `kazoo.handlers.eventlet.TimeoutError` from `KazooClient.start()` or `IAsyncResult.get()` should catch `kazoo.exceptions.KazooTimeoutError`; because it subclasses `TimeoutError` (`OSError`), `except OSError:` around `start()`/`get()` now also catches timeouts.
- **retry:**
  - `KazooRetry.max_tries` now requires an `int` (non-`bool`) or `None`/`-1` (rejecting floats such as `3.0` with `TypeError` and values `< -1` with `ValueError`); `max_tries=0` means a single call with no retries.
  - `KazooRetry` now rejects `bool` or non-numeric `delay`, `backoff`, `max_delay`, `max_jitter`, and `deadline` values with `TypeError`, and non-finite values (or negative values for `delay`, `backoff`, `max_delay`, and `deadline`) with `ValueError`; finite out-of-range `max_jitter` values continue to be clamped to `[0.0, 1.0]`.
  - `KazooRetry.copy()` now returns an instance of the same subclass with its attributes, so subclass overrides apply to `client.retry()` and to connection retries.
- **client:**
  - `KazooClient.start_async()` now always returns an `IAsyncResult` (was `threading.Event`; callers using `.is_set()` should switch to `.ready()` or `.get()`), and returns a fresh, already-resolved result when already connected. `KazooClient.connected` is now `False` during a graceful close.
  - `AuthFailed` now persists after the connection loop exits (`client_state` remains `AUTH_FAILED` and subsequent operations raise `AuthFailedError` instead of `ConnectionClosedError`, rather than transitioning to `CLOSED`).
  - `KazooClient(use_ssl=True, ...)` validates TLS configuration eagerly at construction: `check_hostname=True` with `verify_certs=False` now raises `ValueError` (previously hung inside `start()`), providing a `keyfile` without a `certfile` raises `ValueError` while a combined PEM `certfile` with `keyfile=None` is supported, providing a custom `ca` path no longer loads default system root CAs (narrowing trust to the configured CA), and `options` is OR'd (`|=`) onto the default `SSLContext` flags so callers cannot clear default flags (such as `OP_NO_SSLv2` / `OP_NO_SSLv3`).
  - `KazooClient` now raises `ConfigurationError` for invalid `command_retry` / `connection_retry` types and when legacy retry kwargs (`max_retries`, `retry_delay`, `retry_backoff`, `retry_max_delay`) are combined with both `command_retry` and `connection_retry` (previously raised `TypeError`).
  - `KazooClient` now raises `ConfigurationError` for a `timeout` that is not a positive finite number of at least 1 ms (including `bool`), and for non-`int` `concurrent_request_limit` or `max_buffer` values.
  - `collect_hosts()` now rejects port `0`, empty hosts, embedded whitespace, trailing commas, a trailing `:`, malformed bracketed IPv6 syntax, non-ASCII/signed/underscored ports, and URL components (user info, `?` query, or `#` fragment) with `ValueError`, strips whitespace around the chroot, and normalizes a bare `"/"` chroot in list form to `None` (matching string form).
  - `sasl_options` validation now raises `ConfigurationError` for a value that is not a mapping, a blank `service`, non-string credential fields, or a `host` key.
  - `KazooClient.stop()` now also cleans up after the connection loop has exited on its own (for example once `connection_retry` is exhausted), stopping the handler workers the client started. The client stops only a handler it started: `stop()` on a client that was never started leaves a shared, already-running handler alone.
  - `KazooClient.start()` / `start_async()` called from a handler callback (watch or `rawlink` callback) while another caller is closing the client now raises `RuntimeError` instead of deadlocking; `stop()` in that situation returns, since the close is already under way.
  - `KazooClient.delete(..., version=..., recursive=True)` now rejects explicit `version != -1` with `ValueError` instead of silently ignoring it.
  - `bool` values are now rejected with `TypeError` for `version`, `ttl`, and `mode` parameters.
  - Empty `acl` values (`[]` and `()`) are now consistently treated as `default_acl` (falling back to `OPEN_ACL_UNSAFE` when unset) across `create()`, `create_async()`, `ensure_path_async()`, and `TransactionRequest.create()`, while invalid falsy non-list/tuple values (such as `""` or `0`) raise `TypeError`.
  - `KazooClient.state` is now a snapshot derived from the internal state machine rather than an independently stored mutable attribute. It may already show the new state before listeners are called; rely on state change listeners, not on polling `state`, for ordering. State listeners execute synchronously on whichever thread/greenlet triggered the transition (for example `zk_loop` or a `stop()` caller), after Kazoo releases its internal state-machine dispatch lock.
  - `KazooClient` caches its constructed `ssl.SSLContext` across connections and automatically rebuilds it whenever TLS attributes change or the configured `ca`, `certfile`, or `keyfile` changes on disk (`st_mtime_ns` / `st_ino` / `st_size`).
  - Replies larger than `max_buffer + 88` bytes (`1,048,663` bytes by default with `JUTE_MAX_BUFFER = 0xFFFFF`) now skip the remainder of the frame and fail that request with `ReplyTooLargeError` (without resetting the session), while oversize non-request/control frames (`xid <= 0`) and oversize SASL replies raise `ConnectionDropped` instead of allocating beyond the receive buffer limit. Pass a larger `max_buffer` to `KazooClient` to match a server configured with a larger `jute.maxbuffer`.
- **protocol:**
  - Every `deserialize(buffer, offset)` classmethod in `kazoo.protocol.serialization` now returns `(value, end_offset)` instead of the bare value.
  - A reply whose fields do not exactly span its frame now fails that request with `MarshallingError` (the session stays up); a connect, watch, or SASL frame that is malformed or does not exactly span its frame raises `ConnectionDropped`.
  - Wire packet dataclasses in `kazoo.protocol.serialization` are `@dataclass(slots=True)` decorated with `@typing_extensions.dataclass_transform(frozen_default=True)` instead of `frozen=True`: static type checkers (`mypy`) still reject mutation, while at runtime packet instances are mutable and unhashable.
  - Removed legacy/internal serialization, state, and connection helpers: `read_string`, `write_string`, `read_buffer`, `write_buffer`, `read_acl`, `ReplyHeader.deserialize`, `Watch`, `MultiHeader`, `CloseInstance`, `PingInstance`, `Transaction_Response`, `Transaction_Types` from `kazoo.protocol.serialization`; `CLOSED_STATES` from `kazoo.protocol.states`; and `ReturnValue`, `CLOSE_RESPONSE`, `*_EVENT`, `ConnectionHandler.ping_outstanding`, and `ConnectionHandler.sasl_options` (constructor parameter renamed to `sasl_config`) from `kazoo.protocol.connection` (`kazoo.protocol.connection.__all__` now exports only `ConnectionHandler` and `RWPinger`; internal session helpers live in `kazoo.protocol.session`). `FrameDecoder` now lives in `kazoo.protocol.framing`.
- **handlers:**
  - When a handler is stopped, exceptions raised by `AsyncResult` callbacks are now logged and swallowed rather than propagating out of `set()`.
  - Watch callbacks dispatched to a stopped handler are now dropped instead of running in its next session, and calling a handler's `start()` from one of its own callbacks while it is stopping raises `RuntimeError` instead of deadlocking.
  - Removed legacy `IHandler.select()`, `handler.select()`, `FdLike`, and `kazoo.handlers.utils` helpers `selector_select()`, `fileobj_to_fd()`, `create_tcp_socket()`, and `HAS_FNCTL`; `create_socket_pair(module)` no longer accepts a `port` parameter. `IHandler.create_selector()` is now the sole readiness-polling primitive, and `IHandler.create_connection()` accepts only `ssl_context` and `server_hostname` for TLS.
  - Handlers are selected by class and instantiated; nothing else about them is public. `kazoo.interfaces.IHandler` is an internal protocol shared by the bundled threading, gevent, and eventlet handlers, third-party handler implementations are not supported, and handler methods, `client.handler`, and `kazoo.handlers.utils` are no longer documented as public API.
  - Sockets returned by `IHandler.create_connection()` must now implement `recv_into()`; replies are read directly into the decoder's buffer. `IHandler.yield_control()` is a cooperative-yield hook called every 64 buffered replies when draining coalesced receive bursts.
  - gevent/eventlet: the connection loop reads and writes optimistically and yields to the hub only when the socket would block (or via `yield_control()`/`sleep(0)` every 64 buffered replies instead of via `select` after every reply). `SequentialGeventHandler` now dispatches `AsyncResult.rawlink()` callbacks on a dedicated `completion_queue` worker greenlet so blocking callbacks no longer raise `BlockingSwitchOutError`, and `gevent`/`eventlet` use cooperative handler SSL contexts and `getaddrinfo`. Watch callbacks and other greenlets may run later relative to request completion than in 2.11; code or tests that relied on a callback having run by the time a request returns must wait for it explicitly.
- **testing:**
  - The `unittest`-based `kazoo.testing.KazooTestHarness` and `kazoo.testing.KazooTestCase` classes and the `kazoo.testing.harness` module are removed.
  - Moved the internal pytest Docker-compose integration harness from `kazoo.testing` and all tests from `kazoo/tests` out of `kazoo/` to top-level `tests/` (pytest-only; not shipped in the wheel). See the testing documentation.

### Features

- **client:**
  - `kazoo.client` declares `__all__` and is the documented home of the client-facing types defined under `kazoo.protocol`: `KazooState`, `KeeperState`, `EventType`, `WatchedEvent`, `ZnodeStat`, `AddWatchMode`, `WatcherType`, and `SASLConfig`. Importing them from `kazoo.client` now type-checks under `mypy --strict`. `kazoo.protocol.*` is internal; existing imports from `kazoo.protocol.states` keep working but are no longer documented.
  - `TransactionRequest.create()` accepts `include_data`, `container`, and `ttl` like `KazooClient.create()`, and `include_data` alone decides the result shape: a path `str`, or `(path, ZnodeStat)` when `include_data=True`.
  - Add `max_buffer` (default `JUTE_MAX_BUFFER = 0xFFFFF`) to `KazooClient` and `ConnectionHandler`, along with `ReplyTooLargeError` in `kazoo.exceptions`.
- **protocol:**
  - Extract a typed `SASLConfig` and a sans-I/O `SASLExchange` from the connection handler.
  - SASL negotiation requests share the unified client XID counter.
  - Unexpected exceptions raised by the SASL mechanism are reported as `AuthFailedError('Authentication failed')` caused by `SASLException('SASL step failed: <detail>')` (preserving any non-empty exception detail, or `SASLException('SASL step failed')` when empty; was `AuthFailedError('Unknown error')`).
  - The `BLATHER` `Session created` log line no longer includes the session password; connect and read timeouts are reported in seconds.
  - `FrameDecoder` now lazily allocates a linear receive buffer starting at `min(_capacity, READ_WINDOW + MOVE_MAX)` (`320 KiB`), growing on demand up to `READ_WINDOW + 4 + max_buffer + REPLY_OVERHEAD` (`1,310,811` bytes at the default `JUTE_MAX_BUFFER`) for large replies, shrinking back after bursts or `reset()`, and releasing completely on `close()`. It is fed via non-blocking `recv_into()`, dispatches replies uniformly by `xid` (no `is_connect`/`is_sasl` flags), deserializes normal responses in-decoder into `ResponsePacket` (releasing the frame `memoryview` slice immediately without lent-view tracking), coalesces outbound request frames into contiguous write batches, and packs/unpacks `Transaction` multi-headers directly without constructing temporary `MultiHeader` objects.

### Bug Fixes

- **protocol:**
  - Connection dropped during SASL negotiation retries connecting/suspending instead of failing permanently as `AUTH_FAILED` (restores #594).
  - Serialize `StateMachineDriver.send_event()` with an `RLock` across the outermost dispatch, keep `wakeup` registered throughout each connection attempt, and keep `_read_packet()` non-blocking so `stop()` stays responsive across threading, gevent, and eventlet handlers.
  - Track `Auth` (`xid=-4`) responses in a dedicated `auth_pending` queue isolated from positive-XID FIFO requests, and track `_timers.last_recv` for heartbeat and dead-peer timeout detection even under continuous outbound wakeups.
- **client:**
  - Wake connection unconditionally on request enqueue to eliminate lost-wakeup race condition.
  - Make state change listener notifications idempotent and deduplicate against `_last_notified_state` rather than asserting.

### Test

- **integ:**
  - Persistent watch tests wait for callbacks with a handler-aware poll instead of fixed sleeps.
