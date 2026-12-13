# python-upskill

My hands-on Python practice to address skill-fade: weekly/monthly drills, problem solving and small tools with a
Cloud/DevOps/SRE flavour. Code written by hand, without AI assistants.

## What I'm initially building

| Project | What it does | Skills | Status |
|---|---|---|---|
| Log parser | Summarises web access logs | Files, dataclasses, regex, CLI, pytest | Not started |
| Health checker | Checks many hosts and ports at once | Sockets, threads, asyncio | Not started |
| Security group auditor | Finds AWS rules open to the internet | boto3, pagination, retries, moto | Not started |
| Request intake CLI | Validates and plans workshop requests | Project structure, validation, templating | Not started |

Alongside these: drills on core Python and practice on data structures and algorithms.

## Running it

Needs [uv](https://docs.astral.sh/uv/) and Python 3.15 or newer.

```bash
uv sync
uv run pytest
uv run ruff check .
```

## Earlier work

Where I started: [ym3r_python](https://github.com/Ym3r/ym3r_python).
