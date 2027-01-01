# Contributing to Findlet

Read [the repository instructions](AGENTS.md), [current evidence and known limits](README.md) and [the product contract](docs/specs/local-search.md) first. Keep each pull request focused on one change.

Keep retrieval in QMD. For corpus, generation or result-handling changes, describe how original files stay untouched and how a failed rebuild preserves a complete generation. Do not include queries, document contents, private paths, indexes, bookmarks, models or credentials in a report. Follow the repository’s explicit boundaries for engine work, setup, native checks and preview distribution. Avoid rerunning closed checks.

## Review checklist

- Describe a reproducible problem or an observable documentation improvement. Include expected and actual behavior, the platform and any relevant tool versions. Use fictional examples and remove private information.
- Check the diff with `git diff --check`. For [the offline exercise](docs/launch/index.html), open the HTML locally in a browser. Try a narrow and a wide viewport, keyboard navigation and the interaction below. Keep the example standalone and free of external requests.
- Set the count to 2,000, the largest file to 1,024 KiB and each other file to 32 KiB. Check the three limits, then raise the count to 2,050 and verify the count warning.
- Follow the repository’s Storage Guard and authorization boundaries for native work. List the checks that ran and any that remain unverified. Keep historical evidence intact and separate browser checks from native results.

[MIT license](LICENSE)
