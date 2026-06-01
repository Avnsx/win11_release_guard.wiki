# Quick Start

## Install From Source

```powershell
python -m pip install -e ".[test]"
```

## Run The Guard

```powershell
python -m win11_release_guard --pretty
python -m win11_release_guard --json-pretty
python -m win11_release_guard --no-wua --json-pretty
```

## Verify Local Package Integrity

```powershell
python -m compileall -q win11_release_guard tools
python -m win11_release_guard --self-test
python -m win11_release_guard --diagnose-config
pytest -q
```

## Verify The Public Feed

```powershell
python -m win11_release_guard --check-policy-source
python -m win11_release_guard --check-public-pages
```

## Important Behavior

- The public signed policy feed is authoritative for the broad-fleet target.
- WUA is read-only secondary evidence.
- The tool does not install, schedule, hide, or trigger Windows updates.
- Runtime clients fetch public JSON plus `.sig` and verify Ed25519 signatures locally.
