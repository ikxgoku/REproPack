# ReproPack

**Prepare useful Linux bug reports without sharing more than you intend.**

ReproPack turns a log you explicitly select into a structured Markdown or JSON draft. It masks common sensitive patterns, suggests a diagnostic category and shows a maintainer checklist. All processing happens locally; no account, API, telemetry, root privileges or third-party runtime packages are required.

> **Alpha (0.1.0):** Redaction is best effort, not anonymization. Always inspect the entire draft before sharing. Do not use this tool as the only protection for highly sensitive data.

[Español: guía rápida](docs/QUICKSTART.es.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)

## Quick start

Requires Python 3.10 or newer. Linux is the intended platform. From the extracted repository directory, no installation is necessary:

```bash
python3 -m repropack demo
python3 -m repropack doctor
```

The demo uses entirely fictional information. Example output:

```text
Possible categories (heuristic): permissions
Error: permission denied opening [HOME]/project/config.ini
Contact: [EMAIL]
server: [IPV4]
[SECRET_FIELD]
```

To prepare a report from a local UTF-8 text log that you own:

```bash
python3 -m repropack analyze examples/sample.log --profile general
python3 -m repropack analyze examples/sample.log --profile python --environment -o report.md
```

The second command displays the exact draft and asks you to type `SAVE` before creating a new file. It will not overwrite an existing file. Review again before posting to any public issue tracker.

## Features

| Feature | Status |
| --- | --- |
| Local file or stdin input, up to 256 KiB | Implemented |
| Common credential, email, IP, MAC, URL, home-prefix and labeled identifier redaction | Implemented, best effort |
| Error category hints | Implemented, rule based |
| Profiles: general, Python, systemd, Podman | Implemented as static checklists, no commands run |
| Minimal OS context | Implemented, opt-in |
| Markdown and JSON drafts | Implemented |
| Interactive review before file creation | Implemented |
| Automatic command capture, upstream recipes and plugins | Not implemented |
| Machine learning / remote AI | Not implemented; not required |

More examples:

```bash
python3 -m repropack redact examples/sample.log
python3 -m repropack analyze examples/sample.log --format json
python3 -m repropack analyze examples/sample.log --title 'Config fails to open' --steps 'Open the example config.' --exit-code 1
python3 -m repropack --help
```

For an installed CLI, optionally create a virtual environment and install the project. Installation may require fetching build tools; execution itself uses only the standard library. No installation is needed for the commands above.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
repropack demo
```

## Design

```text
User-selected text --> Pattern redaction --> Category hints + checklist
                                          --> Markdown / JSON preview
                                          --> Explicit approval --> local file
```

The program does not run the original failing command, collect arbitrary system logs, read environment variables wholesale, scan networks or upload anything. Opt-in OS metadata includes distribution ID/version, system, kernel release and architecture only. Static profiles guide the user to add the relevant information manually.

Why this design? Maintainers need reproducible bug evidence, but collecting too much information risks accidental disclosure. ReproPack aims to combine minimal collection with reviewable drafts. It is an early prototype, not a replacement for mature secret scanning tools or upstream reporting requirements.

## Development

```bash
python3 -m unittest discover -s tests -v
```

A GitHub Actions workflow is included for Python 3.10–3.13. The supplied archive was tested on Linux with Python 3.13; other environments are not yet verified. The test suite uses synthetic data only.

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). We want to validate whether maintainers actually find these drafts useful before adding new collectors or ML. No adoption figures or external integrations are claimed.

## License

Apache-2.0; see [LICENSE](LICENSE). ReproPack is a provisional project name; verify availability before public distribution.
