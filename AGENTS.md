# AGENTS.md

Osprey is a real-time transaction monitoring engine for anti-money laundering (AML).
It is one Go binary with an HTTP API. Rules are CEL expressions, and typologies group them.
Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the code.

## Checks

GitHub does not run CI on pull requests. Run the gates on your computer.

- Run `make hooks` one time. This activates the commit-msg hook.
- Run `make ci` before each commit.
- Run `make test-integration` if you change the API, the worker, or the storage.
- Run `make docs-lint` if you change a Markdown file or `docs/api/openapi.yaml`.
- Run `make coverage-check` if you remove tests or code.
- Run `make check-vuln` if you change `go.mod`.

## Rules

- Keep the SQLite and PostgreSQL paths equal. Each schema change must work on the two drivers.
- If the API changes, update `docs/api/openapi.yaml` in the same pull request.
- If a change has an effect on users, update `CHANGELOG.md` under `## [Unreleased]`.
- If the architecture changes, update the `<script id="ontology">` JSON block in [docs/ontology.html](docs/ontology.html) in the same pull request.
  This includes packages, routes, topics, tables, `OSPREY_*` variables, CEL variables, starter rules, and gaps.
  Then set `updated` and `source`, and add a `changelog` line.
  Do not put secrets, tokens, or vulnerability details in the block. The repository is public.
- Before you change detection content, read [docs/RULE_TYPOLOGY_AUTHORING.md](docs/RULE_TYPOLOGY_AUTHORING.md). Use `has()` guards for optional fields in CEL rules.
- Put a regression test next to each bug fix.
- Do not edit `scripts/lint-message.sh`. It is a copy from `josephgoksu/standards`.
- Write all docs in ASD-STE100 Simplified Technical English. [docs/STYLE.md](docs/STYLE.md) gives the rules.

## Pull requests

- Use the pull request template and a conventional commit title of 72 characters or fewer.
- Maintainers squash, so the title and the body become the commit. No workflow checks them. Run `scripts/lint-message.sh` on that text.
- Do not name an AI tool. Do not add a `Co-Authored-By` trailer. Do not use em dashes.

## Safety

- **WARNING:** Do not commit a token, a password, or a `.env` file. The repository is public.
- **WARNING:** Do not report a security problem in a public issue. Follow [SECURITY.md](SECURITY.md).
