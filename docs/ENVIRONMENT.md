# Environment and reproduction

For mock execution see [Quickstart](../README.md#quickstart). Python 3.11+ package metadata is in [pyproject.toml](../pyproject.toml); physics studies use native Windows Python 3.11 and pinned official Unitree assets.

Historical setup (from repo root, only when authorized):

```powershell
py -3.11 -m venv .venv
.\scripts\enter.ps1
pip install -e ".[dev]"
pip install torch --index-url https://download.pytorch.org/whl/cu130
.\scripts\fetch_g1_models.ps1
```

Official policy and assets go into ignored third_party; they are not committed. Consult [compatibility notes](../experiments/baselines/g1_compat_spike/README.md) and the frozen experiment's environment, source and asset hashes before physics. Preserve checkout line-ending conventions where byte receipts require them. Setup is not acquisition authorization.
