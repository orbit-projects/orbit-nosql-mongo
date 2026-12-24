# Orbit NoSQL Mongo: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Contribution expectations

The last recorded local quality matrix passed on CPython 3.11, 3.12, 3.13, and 3.14. Since that
matrix, failed-close and cancelled-close retry regressions were added; the current suite passes on
CPython 3.13.15 with 10 tests passing and the opt-in MongoDB service test skipped because
`ORBIT_MONGO_URI` is unset. Ruff lint/format, strict mypy, and whitespace checks also pass for the
current changes. Rerun the full interpreter matrix and service test before release; hosted CI and
live MongoDB behavior are not established here.

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.

## Release readiness

Before publication, align the alpha version and Python 3.11–3.14 support range in `pyproject.toml`,
`CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for the Mongo adapter,
optional Core plugin, license, typing marker, and PyMongo dependency metadata. Keep PyMongo out of
the provider-neutral Core, NoSQL, and Data packages.

Review lifecycle and repository behavior against the README. Confirm the URI is redacted, client
creation is lazy, connectivity uses ping, the database resource resolves after startup, and client
ownership remains bound to its application event loop. Verify shared close completion, cancellation
after cleanup, temporary connection-check cleanup, and provider-neutral sanitized errors. Check the
default `id` to `_id` mapping, alternate `key_field`, CRUD behavior, bounded `_id`-sorted list
results, detached validated models, and duplicate-key mapping to `RepositoryConflictError`.

Keep the provider boundary explicit: current repository methods do not implement `UnitOfWork`, and
multi-document transactions require a MongoDB deployment that supports sessions and transactions.
Do not imply that standalone servers provide transaction behavior or that the optional Core plugin
is required for direct repository use.

Separate fake-client/hosted CI evidence from disposable MongoDB validation. A live release check
should record server and PyMongo versions, standalone vs replica-set topology, auth/TLS settings,
ping, CRUD/list ordering, duplicate-key behavior, plugin startup/shutdown, and cancellation/close
cases exercised. The existing opt-in test does not establish transactions, auth, TLS, failover, or
production topology. State untested deployment capabilities clearly.
