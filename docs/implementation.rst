.. _implementation_details:

======================
Implementation Details
======================

Up to version 0.3, Kazoo used Python bindings to the ZooKeeper C library.
Those bindings required awkward workarounds to bridge the C library's OS thread
with Python code, ``gevent``, and ``eventlet``.

Starting with version 0.4, Kazoo implements the entire ZooKeeper wire
protocol in pure Python.


Handlers & Dispatch Model
=========================

Kazoo ships three bundled handlers:

* :class:`~kazoo.handlers.threading.SequentialThreadingHandler` (OS threads, default)
* :class:`~kazoo.handlers.gevent.SequentialGeventHandler` (``gevent`` greenlets)
* :class:`~kazoo.handlers.eventlet.SequentialEventletHandler` (``eventlet`` greenlets)

Each handler runs **two** sequential worker queues so callbacks stay ordered
without blocking the I/O loop:

1. ``callback_queue`` — watch callbacks (one-time watches, ``DataWatch``,
   ``ChildrenWatch``, ``ExistingDataWatch``).
2. ``completion_queue`` — :meth:`~kazoo.interfaces.IAsyncResult.rawlink`
   completion callbacks.

State listeners registered with :meth:`~kazoo.client.KazooClient.add_listener`
run **synchronously** on whichever thread or greenlet triggered the state
transition, immediately after the state machine releases its dispatch lock.

.. md-mermaid::

   flowchart LR
       IO["ConnectionHandler<br/>(selector loop)"]
       SM["StateMachineDriver"]
       SL["State listeners<br/>(synchronous, off-lock)"]
       WQ["callback_queue worker<br/>(watches)"]
       CQ["completion_queue worker<br/>(AsyncResult rawlink)"]

       IO --> SM
       SM --> SL
       IO --> WQ
       IO --> CQ

.. warning::

    Because each worker queue runs sequentially, blocking inside a watch or
    completion callback stalls every later callback on that same queue. Offload
    blocking work to your own thread or greenlet. Similarly, avoid blocking
    calls inside state listeners.
