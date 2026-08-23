# linkedin-cli

Unofficial command-line interface for LinkedIn — search jobs, read postings, and look up companies from your terminal. Works in guest mode: **no account, no login, no token.**

```text
$ linkedin jobs "python developer" -l India
$ linkedin job 4452958571
$ linkedin company stripe
```

## Features

- **Job search** — keywords, location, country shortcut (`-g india`), remote-only, recency filters (day/week/month), pagination
- **Job details** — title, company, location, applicant count, seniority/employment criteria and the full description text
- **Company snapshot** — tagline, about, followers, employee count
- **JSON output** everywhere via `--json` for scripting

## Install

```bash
git clone https://github.com/mwmQi/linkedin-cli.git
cd linkedin-cli
sudo cp linkedin /usr/local/bin/     # or: cp linkedin ~/bin/ if ~/bin is on PATH
linkedin --help                      # sanity check
```

Requirements: Python 3.8+ (stdlib only — nothing to pip install).

## Usage

```text
linkedin jobs [keywords]              search jobs (guest results)
linkedin jobs -l "New York"           free-text location filter
linkedin jobs -g india                country shortcut (india/us/uk/canada/
                                      germany/singapore/uae/netherlands/australia)
linkedin jobs --remote --job_type week   remote + posted this week
linkedin jobs -p 2 -n 20              paginate (25 per page)
linkedin job <id|url>                 full posting by numeric id or URL
linkedin company <slug>               company snapshot (stripe, tata-consultancy-services…)
linkedin open <id|url>                print/open any LinkedIn URL
linkedin --json <cmd>                 raw JSON output
```

## Examples

```bash
# remote Django roles posted this week
linkedin jobs django --remote --job_type week

# full posting text
linkedin job 4452958571

# company overview
linkedin company infosys

# pipe JSON into jq
linkedin --json jobs devops -g us | jq '.[].title'
```

## Notes & limitations

- Guest mode sees a subset of what logged-in users see: no saved jobs, no easy-apply, no people search.
- LinkedIn throttles aggressive scraping; the CLI is single-shot by design. If you get empty results, wait a minute.
- Some company slugs redirect or are login-walled — try the full slug from the company page URL.
- This tool fetches public pages and is not affiliated with or endorsed by LinkedIn.

## License

MIT — see [LICENSE](LICENSE).
