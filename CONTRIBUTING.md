# Contributing

Thanks for helping keep this map useful.

- One project or benchmark per pull request.
- Link the canonical public URL. For a benchmark, link the repository that owns the tasks or grading code, not a leaderboard screenshot or repost.
- Describe what capability is measured or what engineering job the tool does, in one concrete sentence.
- State one limitation: environment cost, nondeterminism, language/domain coverage, hosted-only grading or maintenance risk.
- Add or update the entry in `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

Do not edit `README.md` or `README.zh-CN.md` by hand; both are generated from the catalog. Closed leaderboards without public tasks, dead repositories and promotional submissions are out of scope.
