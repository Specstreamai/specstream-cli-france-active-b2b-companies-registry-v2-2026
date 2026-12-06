# France Active B2B Companies Registry v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **UK France and Europe B2B v2 Directory** (11,890,873 total rows across European B2B company registry lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "France Active B2B Companies Registry v2 2026"
```

## Sample Schema

Columns: `name`, `reg_number`, `country`, `industry`, `legal_form`, `city`, `region`, `status`, `scale_tier`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/uk-fr-europe-b2b-v2-lists
* All 16M+ buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
