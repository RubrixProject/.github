# Contribute to Rubrix

Open a small issue in the component you want to improve. Include the revision, operating system, exact steps and expected result. Discuss new formats and behaviour shared between repositories in contracts first. The maintainer records cross-project decisions in the rubrix handbook.

Fork the component. Clone it into a fresh parent, run `python prepare.py --check` and branch from main. Read its README and status. Reproduce the problem with a failing test, make the smallest complete fix and update tests, docs and STATUS.md in the same commit. For a profile change, check the Markdown, links, artwork and licence instead. No visible windows or audio in automated tests.

Sign off with `git commit -s` under the [Developer Certificate of Origin](https://developercertificate.org/). Check your public name and no-reply address first. Submit a pull request with your test results and any manual work left. Identify AI-assisted work, check its provenance and read it before submission. The contributor remains responsible for the change.

The maintainer decides after CI and review. Human inspection of the exact revision is mandatory for unsafe code, sandbox or package loading, keys, credentials and logins. Record findings even when automation does not flag the change. Never include a real key, private invitation, personal path or user data. Use the [security policy](SECURITY.md) for sensitive findings.
