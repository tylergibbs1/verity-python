# Backwork Python SDK

[![CI](https://github.com/tylergibbs1/backwork-python/actions/workflows/ci.yml/badge.svg)](https://github.com/tylergibbs1/backwork-python/actions/workflows/ci.yml)

Official Python client for the [Backwork API](https://backworkhealth.com): Medicare coverage policies, medical code intelligence, prior authorization checks, claim validation, compliance review, and drug formulary evidence. Full API docs live at [backworkhealth.com/docs](https://backworkhealth.com/docs).

## Installation

Requires Python 3.8 or newer. The package is not on PyPI yet, so install it from GitHub:

```bash
pip install "git+https://github.com/tylergibbs1/backwork-python@v2.0.0"
```

Once published, it will install with `pip install backwork-api`. Either way it imports as `backwork`.

## Quick start

```python
from backwork import BackworkClient

client = BackworkClient("bwk_live_YOUR_API_KEY")

code = client.lookup_code("76942", include=["rvu", "policies"])
print(code["data"]["description"])

prior_auth = client.check_prior_auth(
    procedure_codes=["76942"],
    diagnosis_codes=["M54.5"],
    state="TX",
    payer="medicare",
)
print(prior_auth["data"]["pa_required"])
```

Get an API key from the [Backwork dashboard](https://backworkhealth.com/dashboard).

## Core workflows

### Code lookup

```python
result = client.lookup_code(
    "76942",
    code_system="CPT",
    jurisdiction="JM",
    include=["rvu", "policies", "rates"],
    fuzzy=True,
)
```

### Policy search and retrieval

```python
policies = client.list_policies(
    q="ultrasound guidance",
    mode="keyword",
    policy_type="LCD",
    status="active",
    limit=25,
)

policy = client.get_policy("L33831", include=["criteria", "codes"])
```

### Prior authorization and claim validation

```python
pa = client.check_prior_auth(
    procedure_codes=["76942"],
    diagnosis_codes=["M54.5"],
    state="TX",
    payer="medicare",
)

claim = client.validate_claim(
    procedure_codes=["99213"],
    diagnosis_codes=["E11.9"],
    payer="Medicare",
    state="TX",
    date_of_service="2026-05-23",
)

print(claim["data"]["coverage_status"], claim["data"]["denial_risk"])
print(claim["data"]["issues"], claim["data"]["matched_policies"])
```

### Coverage, spending, and compliance

```python
criteria = client.search_criteria(q="diabetes", section="indications", limit=10)
print(criteria["data"][0]["policy_id"], criteria["data"][0]["policy_title"])
spending = client.get_spending_by_code(codes=["T1019", "T1020"], year=2023)
changes = client.list_unreviewed_changes(limit=10)
stats = client.get_compliance_stats()
```

### Drug formulary evidence

```python
formulary = client.search_drug_formulary_evidence(
    "ozempic",
    payer="all",
    limit=5,
)
```

## Error handling

```python
from backwork import (
    AuthenticationError,
    NotFoundError,
    RateLimitError,
    ValidationError,
    BackworkError,
)

try:
    result = client.lookup_code("76942")
except AuthenticationError:
    print("Invalid API key")
except ValidationError as error:
    print(f"Invalid request: {error.message}")
except NotFoundError:
    print("Resource not found")
except RateLimitError as error:
    print(f"Rate limit exceeded. Reset: {error.reset}")
except BackworkError as error:
    print(f"Backwork API error: {error.message}")
```

## Configuration

```python
client = BackworkClient(
    api_key="bwk_live_YOUR_API_KEY",
    base_url="https://backworkhealth.com/api/v1",
    timeout=30.0,
)
```

The client can also be used as a context manager:

```python
with BackworkClient("bwk_live_YOUR_API_KEY") as client:
    result = client.lookup_code("76942")
```

## Development

```bash
python -m pip install -e ".[dev]"
PYTHONPATH=src python -m pytest
```

CI runs the test suite on Python 3.8 through 3.13 for pushes to `master` and pull requests, via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Release

The package publishes to PyPI as `backwork-api` and imports as `backwork`. The `v1.0.0` and `v2.0.0` publish runs failed, so Trusted Publishing still needs to be set up (step 1).

1. Configure PyPI Trusted Publishing for `tylergibbs1/backwork-python`, workflow `publish.yml`, environment `pypi`, project `backwork-api`.
2. Update `setup.py` and `src/backwork/__init__.py` to the new version.
3. Push a matching tag, for example `v2.0.0`.
4. The publish workflow builds, checks, and uploads the distributions to PyPI via OIDC.

## Support

- Documentation: https://backworkhealth.com/docs
- Issues: https://github.com/tylergibbs1/backwork-python/issues
- Email: support@backworkhealth.com

## License

MIT
