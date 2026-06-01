# Operations Checklist

Use this checklist before publishing, changing deployment behavior, or handing the repository to another operator.

```powershell
python -m compileall -q win11_release_guard tools
python tools/check_project_identity.py
python tools/check_github_action_versions.py
python tools/check_dependency_freshness.py --output dependency-freshness.json
pylint --fail-under=8.0 win11_release_guard tools
pip-audit --local
pytest -q
python tools/scan_for_secret_material.py site win11_release_guard tests tools docs README.md AGENTS.md pyproject.toml .github
python tools/export_clean_archive.py
python -m win11_release_guard --self-test
python -m win11_release_guard --diagnose-config
python -m win11_release_guard --check-policy-source
python -m win11_release_guard --check-public-pages
python -m win11_release_guard --json-pretty --no-wua | python -m json.tool
```

## Deployment-Affecting Changes

After workflow, signing, generator, Pages, manifest/API, published URL, or public-check CLI changes, run the live checks before claiming success:

```powershell
python -m win11_release_guard --check-policy-source
python -m win11_release_guard --check-public-pages
```

If a live check fails, record the exact URL, status, and error, fix the issue, and rerun the live check.
