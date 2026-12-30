# Orbit NoSQL Mongo: development

Python 3.11 through 3.14 are supported. Hosted CI results are separate from local and provider
verification.

## Local checks

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip_audit --skip-editable --progress-spinner off
```

The unit cases use injected clients to check repository mapping, error translation, and lifecycle
boundaries. They do not establish MongoDB server behavior. The opt-in integration test requires
`ORBIT_MONGO_URI` to point at a disposable MongoDB deployment:

```bash
python -m pytest tests/test_mongo_integration.py
```

That check covers ping, repository CRUD/list, and Core-owned cleanup. It does not verify replica-set
transactions, TLS, authentication, failover, or production topology. Record the MongoDB version,
topology, and connection security settings when reporting provider checks.

## Contribution expectations

Keep changes within the documented provider boundary. Add focused regression cases for behavior
changes and update the nearest user guide when a contract or operating assumption changes. Report
the checks and provider services actually exercised; do not describe unit or hosted CI results as
live MongoDB verification.
