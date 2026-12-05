# Assignment 4: The Retrieval Decision Record

Search over 200 made-up IIT notices, for an agent that answers student questions in Bangla, English and Banglish.
Write-up: [decisions.md](decisions.md) · Brief: [docs/ASSIGNMENT.md](docs/ASSIGNMENT.md) · Starter: [jiteshsureka/ase-2026-assignment4-retrieval](https://github.com/jiteshsureka/ase-2026-assignment4-retrieval)

## Layout

| Path | What it holds |
|------|---------------|
| `config.yaml` | The four decisions (tokenizer, chunking, retriever, old notices) |
| `decisions.md` | Measurements and reasons |
| `retrieval/` | `text.py` tokenizers and chunkers, `search.py` retrievers, `metrics.py`, `report.py` |
| `data/` | `notices.jsonl` and `queries/visible.jsonl` (50 given questions and 10 added) |
| `results/` | Saved report for each option tried |
| `tests/` | What CI runs |
| `docs/` | Assignment brief |

## Run

```bash
pip install -r requirements-dense.txt   # hybrid retrieval; downloads the embedding model on first run
pytest -q
python -m retrieval.report --compare baseline --misses
```
