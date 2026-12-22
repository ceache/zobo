Zobo
====

[![Zobo Testing](https://github.com/ceache/zobo/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/ceache/zobo/actions/workflows/testing.yml?query=branch%3Amain)
[![Latest Version](https://img.shields.io/pypi/v/zobo.svg)](https://pypi.org/project/zobo/)
[![Documentation Status](https://readthedocs.org/projects/zobo/badge/?version=latest)](https://zobo.readthedocs.io/en/latest/?badge=latest)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![codecov](https://codecov.io/gh/ceache/zobo/branch/main/graph/badge.svg)](https://codecov.io/gh/ceache/zobo)

`zobo` is a drop-in preview distribution of
[`kazoo`](https://github.com/python-zk/kazoo), shipping the `kazoo` import
package (`import kazoo`) with fixes and refactors ahead of upstream releases.
Non-branding changes made here are proposed back to
[`python-zk/kazoo`](https://github.com/python-zk/kazoo).

`zobo` implements a higher level API to [Apache
ZooKeeper](https://zookeeper.apache.org/) for Python clients.

See [the full docs](https://zobo.readthedocs.io/) for more information.

Installation
------------

Do **not** install `kazoo` and `zobo` side by side in the same environment,
since both provide the `kazoo` import package. Replace `kazoo` with `zobo`:

```bash
pip uninstall -y kazoo && pip install zobo
```

With `uv`, if a transitive dependency still requires `kazoo`, override it in
`pyproject.toml` so `zobo` satisfies the dependency cleanly:

```toml
[tool.uv]
override-dependencies = ["kazoo; sys_platform == 'never'"]
```

License
-------

`zobo` is offered under the Apache License 2.0, derived from
[`python-zk/kazoo`](https://github.com/python-zk/kazoo).

Authors
-------

`kazoo` started under the [Nimbus
Project](https://www.nimbusproject.org/) and through collaboration with
the open-source community has been merged with code from
[Mozilla](https://www.mozilla.org/) and the [Zope
Corporation](https://zope.com/). It has since gathered an active
community of over one hundred contributors.
