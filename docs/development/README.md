# Development

```sh
python -m pip install -e '.[dev]'
pytest
ruff check .
ruff format --check .
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

Tests should use local peer connections or deterministic fakes. Public-browser, TURN, NAT traversal,
load, and multi-instance checks require separate infrastructure and must be reported as such.
Unit tests cover peer negotiation and signaling behavior. They do not establish public NAT
traversal, TURN, browser interoperability, or deployment behavior. Use hosted workflow results for
CI status and report infrastructure-backed checks separately.
