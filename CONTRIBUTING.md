# Contributing

Thanks for taking an interest in this project. Bug reports, questions and pull requests are welcome.

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- Read [docs/architecture.md](docs/architecture.md) and [docs/decisions.md](docs/decisions.md)
  for how the agents, retrieval and security layers fit together.

## Local setup

Follow the Quick start in the [README](README.md). The test suite runs offline, with no API keys:

```bash
python -m pytest -q
```

## Pull requests

- Keep each pull request to one change, with a clear title and a short description of why.
- Add or update tests for any change in behaviour, and make sure all tests pass.
- Never commit `.env`, API keys or real company data. All documents in `data/` are synthetic and
  come from `scripts/generate_documents.py`.
- Security checks (RBAC, tool gates, guardrails) live in code, not in prompts. Keep it that way.

## Reporting security issues

Please do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
