Zobo
====

[![Zobo Testing](https://github.com/ceache/zobo/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/ceache/zobo/actions/workflows/testing.yml?query=branch%3Amain)
[![Latest Version](https://img.shields.io/pypi/v/zobo.svg)](https://pypi.org/project/zobo/)
[![Documentation Status](https://readthedocs.org/projects/zobo/badge/?version=latest)](https://zobo.readthedocs.io/en/latest/?badge=latest)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![codecov](https://codecov.io/gh/ceache/zobo/branch/main/graph/badge.svg)](https://codecov.io/gh/ceache/zobo)

`zobo` (named after a 19th-century brass-style horn kazoo) is a drop-in
preview distribution of [`python-zk/kazoo`](https://github.com/python-zk/kazoo)
where new features, fixes, and refactors are tested ahead of upstream releases.
It ships the `kazoo` import package (`import kazoo`), moves faster and is less
conservative than official `kazoo`, and contributes non-branding changes back
upstream; because it may include breaking changes before they reach `kazoo`,
review [`ZOBO_CHANGES.md`](https://github.com/ceache/zobo/blob/main/ZOBO_CHANGES.md)
and [`CHANGES.md`](https://github.com/ceache/zobo/blob/main/CHANGES.md)
when migrating from `kazoo` 2.x, and never install both packages in the same
environment (use `pip uninstall -y kazoo && pip install zobo`, or override
`kazoo` when a dependency pulls it in).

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
