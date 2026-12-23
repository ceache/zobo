.. _basic_usage:

===========
Basic Usage
===========


Connection Handling
===================

To begin using Kazoo, create a :class:`~kazoo.client.KazooClient` and start
the connection. Always call :meth:`~kazoo.client.KazooClient.stop` and
:meth:`~kazoo.client.KazooClient.close` when shutting down (``KazooClient``
does not implement the context-manager protocol):

.. code-block:: python

    from kazoo.client import KazooClient

    zk = KazooClient(hosts="127.0.0.1:2181")
    zk.start()
    try:
        # Use the client
        pass
    finally:
        zk.stop()
        zk.close()

By default, the client connects to a local ZooKeeper server on port ``2181``.
Make sure ZooKeeper is reachable first, or ``start()`` will block until its
timeout expires and raise :exc:`~kazoo.exceptions.KazooTimeoutError`.

Once connected, the client tries to stay connected across intermittent network
drops and ZooKeeper session expirations until you call ``stop()``.


Logging Setup
-------------

In Python 3, if your application does not configure logging, Python's
``logging.lastResort`` handler prints ``WARNING`` and higher records to
``stderr``. To capture ``INFO`` or ``DEBUG`` logs from ``kazoo.client``, configure
logging at startup:

.. code-block:: python

    import logging

    logging.basicConfig(level=logging.INFO)

Read `Python's logging tutorial <https://docs.python.org/howto/logging.html>`_
for more details.


Listening for Connection Events
-------------------------------

It is often useful to react when a connection drops, recovers, or loses its
session. Register a listener function with
:meth:`~kazoo.client.KazooClient.add_listener` to receive
:class:`~kazoo.client.KazooState` updates:

.. code-block:: python

    from kazoo.client import KazooState

    def my_listener(state: KazooState) -> None:
        match state:
            case KazooState.LOST:
                # Session expired, auth failed, or client stopped
                pass
            case KazooState.SUSPENDED:
                # Disconnected from ZooKeeper; pause operations requiring quorum
                pass
            case KazooState.CONNECTED:
                # Connected or reconnected to ZooKeeper
                pass

    zk.add_listener(my_listener)

When using :class:`~kazoo.recipe.lock.Lock` or creating ephemeral nodes, always
register a state listener so your application can handle interruptions and
session loss.

State listeners run **synchronously** on whichever thread or greenlet triggered
the transition, after Kazoo releases its internal dispatch lock. Avoid blocking
inside a listener.


Understanding Kazoo States
--------------------------

:class:`~kazoo.client.KazooState` simplifies ZooKeeper's lower-level
:class:`~kazoo.client.KeeperState` into three states exposed by
:attr:`~kazoo.client.KazooClient.state`:

.. list-table::
   :header-rows: 1
   :widths: 18 30 52

   * - ``KazooState``
     - ``KeeperState``
     - Meaning
   * - ``LOST``
     - ``CLOSED``, ``EXPIRED_SESSION``, ``AUTH_FAILED``
     - Initial state, after ``stop()``, session expiry, or authentication failure. Ephemeral nodes are gone and locks must be re-acquired.
   * - ``CONNECTED``
     - ``CONNECTED``, ``CONNECTED_RO``
     - Active session with a read-write (or read-only) server.
   * - ``SUSPENDED``
     - ``CONNECTING``
     - Connection dropped; commands wait until reconnect or session expiry.

.. md-mermaid::

   stateDiagram-v2
       [*] --> LOST
       LOST --> CONNECTED: connect / reconnect
       CONNECTED --> SUSPENDED: connection dropped
       CONNECTED --> LOST: stop() / session expired / auth failed
       SUSPENDED --> CONNECTED: reconnected (session valid)
       SUSPENDED --> LOST: stop() / session expired / auth failed

.. note::

    Monitor state changes through a listener rather than polling
    :attr:`~kazoo.client.KazooClient.state`. The property reflects the state
    machine snapshot and can already show the new state before listeners run.

When a connection transitions to ``SUSPENDED``, pause any work that depends on
exclusive ownership (such as holding a lock). When the connection returns to
``CONNECTED``, continue if it recovered directly from ``SUSPENDED``, or
re-acquire ephemeral nodes and locks if it passed through ``LOST``.


Read-Only Connections
---------------------

ZooKeeper supports a read-only mode (see the `ZooKeeper documentation
<https://zookeeper.apache.org/doc/current/zookeeperAdmin.html#sc_readOnlyMode>`_)
that must be enabled on the cluster servers. Pass ``read_only=True`` to allow
connecting to a partitioned read-only node while Kazoo continues probing for a
read-write server:

.. code-block:: python

    from kazoo.client import KazooClient, KazooState, KeeperState

    zk = KazooClient(hosts="127.0.0.1:2181", read_only=True)

    @zk.add_listener
    def watch_for_ro(state: KazooState) -> None:
        if state is KazooState.CONNECTED:
            if zk.client_state is KeeperState.CONNECTED_RO:
                print("Read-only mode")
            else:
                print("Read/Write mode")

    zk.start()

``KazooState`` itself does not distinguish read-only from read-write; inspect
:attr:`~kazoo.client.KazooClient.client_state` against
:class:`~kazoo.client.KeeperState.CONNECTED_RO`.

.. warning::

    Do not use write-oriented recipes on a read-only client.


Zookeeper CRUD
==============

ZooKeeper stores data in hierarchical nodes (znodes). Kazoo provides Pythonic
create, read, update, and delete helpers.

Creating Nodes
--------------

Methods:

* :meth:`~kazoo.client.KazooClient.ensure_path`
* :meth:`~kazoo.client.KazooClient.create`

:meth:`~kazoo.client.KazooClient.ensure_path` recursively creates a path (with
optional ACLs) without setting data. :meth:`~kazoo.client.KazooClient.create`
creates a node with data and requires its parent to exist unless
``makepath=True``:

.. code-block:: python

    # Ensure parent path exists
    zk.ensure_path("/my/favorite")

    # Create a node with data
    zk.create("/my/favorite/node", b"a value")

Reading Data
------------

Methods:

* :meth:`~kazoo.client.KazooClient.exists`
* :meth:`~kazoo.client.KazooClient.get`
* :meth:`~kazoo.client.KazooClient.get_children`

:meth:`~kazoo.client.KazooClient.get` returns ``tuple[bytes | None, ZnodeStat]``;
guard against ``None`` before decoding, because a znode created with ``None``
data returns ``None``:

.. code-block:: python

    # Determine if a node exists
    if zk.exists("/my/favorite"):
        print("Node exists")

    # Print the version of a node and its data
    data, stat = zk.get("/my/favorite")
    decoded = "" if data is None else data.decode("utf-8")
    print(f"Version: {stat.version}, data: {decoded}")

    # List the children
    children = zk.get_children("/my/favorite")
    print(f"There are {len(children)} children with names {children}")

Updating Data
-------------

Methods:

* :meth:`~kazoo.client.KazooClient.set`

Pass ``version=`` to enforce optimistic concurrency; a mismatch raises
:exc:`~kazoo.exceptions.BadVersionError`:

.. code-block:: python

    zk.set("/my/favorite", b"some data")

Deleting Nodes
--------------

Methods:

* :meth:`~kazoo.client.KazooClient.delete`

:meth:`~kazoo.client.KazooClient.delete` can delete recursively when
``recursive=True`` (explicit ``version != -1`` is rejected with ``ValueError``
for recursive deletes):

.. code-block:: python

    zk.delete("/my/favorite/node", recursive=True)


.. _retrying_commands:

Retrying Commands
=================

Connections to ZooKeeper can drop if a server restarts or becomes unreachable.
By default, Kazoo does not retry individual commands. Use
:meth:`~kazoo.client.KazooClient.retry` to retry idempotent operations on
transient connection errors:

.. code-block:: python

    data, stat = zk.retry(zk.get, "/path/to/node")

Some operations are not blindly retryable: creating a node can succeed on the
server right before the connection drops, causing a retry to raise
:exc:`~kazoo.exceptions.NodeExistsError`. Ephemeral sequential nodes need the
same care (see the `ZooKeeper recipes error-handling note
<https://zookeeper.apache.org/doc/current/recipes.html#sc_recipes_errorHandlingNote>`_).

Because :meth:`~kazoo.client.KazooClient.retry` accepts any callable and its
arguments, you can wrap a multi-step function that checks whether the previous
attempt already created the node (as :class:`~kazoo.recipe.lock.Lock` does):

.. code-block:: python

    # kazoo.recipe.lock snippet
    def acquire(self) -> None:
        """Acquire the mutex, blocking until it is obtained."""
        try:
            self.client.retry(self._inner_acquire)
            self.is_acquired = True
        except KazooException:
            self._best_effort_cleanup()
            self.cancelled = False
            raise

    def _inner_acquire(self) -> None:
        self.wake_event.clear()

        if not self.assured_path:
            self.client.ensure_path(self.path)

        node = self._find_node() if self.create_tried else None
        self.create_tried = True

        if not node:
            node = self.client.create(
                self.create_path,
                self.data,
                ephemeral=True,
                sequence=True,
            )
            node = node[len(self.path) + 1 :]

Custom Retries
--------------

Create a :class:`~kazoo.retry.KazooRetry` instance directly when you need a
different retry policy:

.. code-block:: python

    from kazoo.retry import KazooRetry

    kr = KazooRetry(max_tries=3, ignore_expire=False)
    data, stat = kr(zk.get, "/some/path")

This retries ``zk.get`` up to 3 times and stops immediately if the session
expires.


Watchers
========

Kazoo supports both ZooKeeper's one-time watches and higher-level persistent
watcher recipes.

One-time watches are passed to:

* :meth:`~kazoo.client.KazooClient.get`
* :meth:`~kazoo.client.KazooClient.get_children`
* :meth:`~kazoo.client.KazooClient.exists`

They fire once, receive a :class:`~kazoo.client.WatchedEvent`, and do **not**
receive session events:

.. code-block:: python

    from kazoo.client import WatchedEvent

    def my_func(event: WatchedEvent) -> None:
        print(f"Event {event.type} on {event.path}")

    children = zk.get_children("/my/favorite/node", watch=my_func)

For automatic re-registration, use the higher-level watcher recipes:

* :class:`~kazoo.recipe.watchers.ChildrenWatch`
* :class:`~kazoo.recipe.watchers.DataWatch`
* :class:`~kazoo.recipe.watchers.ExistingDataWatch`

They are bound directly on :class:`~kazoo.client.KazooClient` and can be used
as decorators. The callback runs immediately and after each change until it
returns ``False``:

.. code-block:: python

    from kazoo.client import ZnodeStat

    @zk.ChildrenWatch("/my/favorite/node")
    def watch_children(children: list[str]) -> None:
        print(f"Children are now: {children}")

    @zk.DataWatch("/my/favorite")
    def watch_node(data: bytes | None, stat: ZnodeStat | None) -> None:
        if data is None or stat is None:
            print("Node does not exist")
            return
        print(f"Version: {stat.version}, data: {data.decode('utf-8')}")


Transactions
============

ZooKeeper executes multiple operations atomically as a transaction: either all
succeed or all fail. Call :meth:`~kazoo.client.KazooClient.transaction` to
obtain a :class:`~kazoo.client.TransactionRequest`, queue operations, and call
:meth:`~kazoo.client.TransactionRequest.commit` (or use it as a context
manager):

.. code-block:: python

    with zk.transaction() as tx:
        tx.check("/node/a", version=3)
        tx.create("/node/b", b"a value")
    # Inspect results directly when you need to detect rolled-back ops:
    tx = zk.transaction()
    tx.check("/node/a", version=3)
    tx.create("/node/b", b"a value")
    results = tx.commit()

``commit()`` returns a list with one entry per queued operation (or exception
instances on rollback) — check ``results`` whenever your caller must handle
transaction failures explicitly.

In the example above, ``check`` verifies that ``/node/a`` is at version ``3``;
otherwise ``/node/b`` is not created.

Next steps: :doc:`async_usage` and :doc:`api`.
