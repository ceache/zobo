.. _async_usage:

==================
Asynchronous Usage
==================

Kazoo's asynchronous API returns :class:`~kazoo.interfaces.IAsyncResult`
objects from every ``*_async`` method. Register callbacks with
:meth:`~kazoo.interfaces.IAsyncResult.rawlink`, which behaves consistently
across threads, ``gevent``, and ``eventlet``.

Pass a bundled handler instance as ``handler=`` when creating
:class:`~kazoo.client.KazooClient`:

* :class:`~kazoo.handlers.threading.SequentialThreadingHandler` (default)
* :class:`~kazoo.handlers.gevent.SequentialGeventHandler`
* :class:`~kazoo.handlers.eventlet.SequentialEventletHandler`

Kazoo does not require ``gevent`` or ``eventlet`` monkey patching.


Connection Handling
===================

:meth:`~kazoo.client.KazooClient.start_async` returns an
:class:`~kazoo.interfaces.IAsyncResult` (not a ``threading.Event``):

.. code-block:: python

    from kazoo.client import KazooClient
    from kazoo.handlers.gevent import SequentialGeventHandler

    zk = KazooClient(handler=SequentialGeventHandler())

    # Returns immediately with an IAsyncResult
    result = zk.start_async()

    # Wait up to 30 seconds for the connection
    if not result.wait(timeout=30) or not zk.connected:
        zk.stop()
        zk.close()
        raise TimeoutError("Unable to connect to ZooKeeper")

Always pass a ``timeout`` to ``wait()`` or ``get()`` so startup fails cleanly
if no server is reachable.


Asynchronous Callbacks
======================

Register completion callbacks with
:meth:`~kazoo.interfaces.IAsyncResult.rawlink`. The callback receives the
:class:`~kazoo.interfaces.IAsyncResult` instance; call
:meth:`~kazoo.interfaces.IAsyncResult.get` inside it to fetch the result or
handle errors:

.. code-block:: python

    from kazoo.exceptions import ConnectionLoss, NoAuthError
    from kazoo.interfaces import IAsyncResult

    def my_callback(async_obj: IAsyncResult) -> None:
        try:
            children: list[str] = async_obj.get()
            print(f"Children: {children}")
        except (ConnectionLoss, NoAuthError) as exc:
            print(f"Request failed: {exc}")

    async_obj = zk.get_children_async("/some/node")
    async_obj.rawlink(my_callback)


ZooKeeper CRUD
==============

These methods mirror their synchronous counterparts and return
:class:`~kazoo.interfaces.IAsyncResult`:

* :meth:`~kazoo.client.KazooClient.create_async`
* :meth:`~kazoo.client.KazooClient.ensure_path_async`
* :meth:`~kazoo.client.KazooClient.exists_async`
* :meth:`~kazoo.client.KazooClient.get_async`
* :meth:`~kazoo.client.KazooClient.get_children_async`
* :meth:`~kazoo.client.KazooClient.set_async`
* :meth:`~kazoo.client.KazooClient.delete_async`

Note that :meth:`~kazoo.client.KazooClient.delete_async` does not support
``recursive=True``.

Next steps: :doc:`implementation` and :doc:`api`.
