# Bindofell

Finding the right database column for a business term.

Someone asks for "date of birth". The database has hundreds of columns, with names
that may look nothing like the request. Bindofell is open research into how well
different search methods find the right one, and how to measure that fairly.

It reads only metadata (table names, column names and descriptions), never the data itself.

**Status:** early. There is a keyword search baseline and a way to score it. No accuracy
results yet: the bundled example is a toy that checks the code works, not how good the
search is.

## What works today

- **Loading metadata** from a JSON snapshot, or from the public
  [OMOP health data model](https://github.com/OHDSI/CommonDataModel) (42 tables, 456 columns).
- **Keyword search** over columns with BM25, running locally and offline.
- **Scoring** with Top-1, Recall@5 and MRR. Test cases can also be marked as having no
  matching column, or as too vague to answer.
- **Reproducible runs**: each one records its inputs, settings and results for every case.

## Try it

You need Python 3.11+ and [uv](https://docs.astral.sh/uv/). The search example also uses
[jq](https://jqlang.org/) to shorten the output.

```sh
git clone https://github.com/parthmule28/bindofell.git
cd bindofell
uv sync --locked --all-groups

uv run bindofell search \
  --estate tests/fixtures/benchmark/toy_estate.json \
  --requirement "Alpha key" --profile names --top-k 3 \
  | jq -r '.results[] | [.candidate.rank, .address.table, .address.column, .candidate.raw_score] | @tsv'
```

Score the search on the toy cases:

```sh
mkdir -p .data/example
uv run bindofell evaluate \
  --estate tests/fixtures/benchmark/toy_estate.json \
  --cases tests/fixtures/benchmark/toy_cases.jsonl \
  --split all --seed 17 --profile names \
  --output-dir .data/example/run-1
```

Download the OMOP metadata and check it against known file hashes:

```sh
uv run python scripts/fetch_omop_metadata.py
```

## What's next

1. Search by meaning, using a local embedding model, and combine it with keyword search.
2. Measure how much column descriptions help compared with names alone.
3. Write a reviewed set of test cases on OMOP, so the scores mean something.

## Documentation

- [Command line guide](docs/usage/cli.md)
- [Metadata format](docs/usage/b01-metadata.md) and [scoring](docs/usage/b02-benchmark.md)
- [Core design](docs/design/0001-bindofell-core.md) and [benchmark design](docs/design/0002-benchmark-v0.1.md)
- [How test cases are written](docs/benchmark/annotation-protocol.md)
- [Which public datasets were considered](docs/datasets/source-assessment.md)
- [Implementation plan](docs/plans/b00-b04-implementation.md)

## Development

```sh
uv run pytest tests/unit tests/integration -q -W error
uv run ruff check
uv run pyright
```

## License

Apache-2.0. See [LICENSE](LICENSE). Downloaded datasets keep their own licenses and are
not included in this repository.
