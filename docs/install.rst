.. _install:

==========
Installing
==========

``kazoo`` requires **Python 3.10 or newer** (Python 3.8 and 3.9 support was
dropped) and implements the ZooKeeper wire protocol in pure Python, so no C
ZooKeeper library is needed.

Standard install
================

.. code-block:: bash

    pip install kazoo

Using ``uv``:

.. code-block:: bash

    uv add kazoo

Installing ``zobo`` (drop-in preview distribution)
==================================================

``zobo`` ships the ``kazoo`` import package (``import kazoo``) with features,
fixes, and refactors ahead of upstream releases. Do **not** install ``kazoo``
and ``zobo`` side by side in the same environment:

.. code-block:: bash

    pip uninstall -y kazoo && pip install zobo

With ``uv``, if a transitive dependency still declares ``kazoo``, override it
in ``pyproject.toml`` so ``zobo`` satisfies the import cleanly:

.. code-block:: toml

    [tool.uv]
    override-dependencies = ["kazoo; sys_platform == 'never'"]

Because preview builds may introduce breaking changes ahead of upstream
``kazoo``, review :doc:`changelog` when migrating from ``kazoo`` 2.x.

Optional extras
===============

.. list-table::
   :header-rows: 1
   :widths: 20 35 45

   * - Extra
     - Installs
     - Notes
   * - ``[gevent]``
     - ``gevent>=1.2``
     - CPython only (``SequentialGeventHandler``)
   * - ``[eventlet]``
     - ``eventlet>=0.17.1``
     - CPython only (``SequentialEventletHandler``)
   * - ``[sasl]``
     - ``pure_sasl>=0.5.1``
     - Client-side SASL (DIGEST-MD5, GSSAPI). For GSSAPI/Kerberos, also install system Kerberos client tools and headers (e.g. ``krb5-user`` and ``libkrb5-dev`` on Debian/Ubuntu) plus ``kerberos``.

Install one or more extras (swap ``kazoo`` for ``zobo`` if using ``zobo``):

.. code-block:: bash

    pip install "kazoo[gevent]"
    pip install "kazoo[eventlet]"
    pip install "kazoo[sasl]"
    pip install "kazoo[gevent,sasl]"

Development and test dependencies
=================================

Install the repository with the PEP 735 ``test`` dependency group (see
:doc:`testing` for Docker requirements):

.. code-block:: bash

    pip install -e . --group test

Or with ``uv``:

.. code-block:: bash

    uv sync --group test

Next step: :doc:`basic_usage`.
