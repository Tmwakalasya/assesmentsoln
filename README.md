# Computer-Use Automation System

This project turns an LLM-discovered workflow over a legacy user interface into a typed,
reviewable capability that can be replayed deterministically without an LLM making production
decisions.

The central lifecycle is:

```text
goal -> live discovery -> capability artifact -> deterministic replay -> structured result
```

Safety policy, evidence capture, and same-session human handoff apply across discovery and
replay.

## Status

The repository is being built as a sequence of small, independently verifiable pull requests.
PR 1 establishes only the project conventions, documentation, packaging, and quality gates.
See [the delivery roadmap](docs/ROADMAP.md) and [the decision records](docs/decisions/).

## Development setup

Prerequisites:

- Python 3.12 through 3.14
- [uv](https://docs.astral.sh/uv/)

Install the development environment:

```bash
uv sync --dev
```

Run the complete local quality gate:

```bash
uv run ruff format --check .
uv run ruff check .
uv run mypy src tests
uv run pytest
uv build --no-sources
uv run --isolated --no-project \
  --with ./dist/computer_use_automation-0.1.0-py3-none-any.whl \
  python -c "import computer_use_automation as package; assert package.__version__ == '0.1.0'"
```

## Demo

The live discovery and replay commands will be added with their corresponding vertical slices.
Until then, the repository intentionally contains no placeholder demo that could be mistaken for
the assignment's required genuine LLM-driven run.

## Documentation

- [REPORT.md](REPORT.md) is the living draft of the required design write-up.
- [docs/ROADMAP.md](docs/ROADMAP.md) defines the small-PR delivery sequence and acceptance gates.
- [docs/decisions/](docs/decisions/) contains durable architectural decision records.
