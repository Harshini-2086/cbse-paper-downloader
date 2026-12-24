# CBSE Paper Downloader

A Python command-line tool that finds and downloads CBSE Class 10 question papers, marking schemes and sample papers from the official CBSE websites, then sorts them into folders. This is a passion project.

## Features

- Covers Mathematics, Science, English, Social Studies, Information Technology and Hindi, from 2013 to 2026.
- Collects links from three CBSE sources with different page layouts.
- Filters by year and subject, with a dry-run mode that lists links without downloading.
- Retries failed requests and waits between requests to avoid overloading the server.

## Tech stack

Python 3.10+, Requests, Beautiful Soup, lxml, tqdm

## Getting started

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python cbse_scraper.py --dry-run
```

## Usage

```bash
# Download everything
python cbse_scraper.py

# Choose years and subjects
python cbse_scraper.py --years 2023 2024 --subjects Mathematics Science

# Change the output folder and slow down requests
python cbse_scraper.py --output ./papers --delay 3
```

| Option | Purpose | Default |
|---|---|---|
| `--years` | Years to download | 2013 to 2026 |
| `--subjects` | Subjects to download | All |
| `--output` | Output folder | `CBSE_Papers` |
| `--delay` | Seconds between requests | 1.5 |
| `--dry-run` | List links without downloading | Off |

Each run writes a log to `cbse_scraper.log` and totals to `download_summary.json`.

## Note

The papers belong to CBSE and aren't included in this repository. The tool depends on the layout of the CBSE websites, so a site change may require an update.
