# Kobe Job Scraper

A Python tool that collects convenience-store job listings in Kobe, Japan from Baitoru, stores them in PostgreSQL, and reports only the new ones on each run.

Built for my own job hunt: night-shift konbini work around Kobe.

## What it does

1. `scraper.py` fetches the Baitoru Kobe konbini listing page and extracts store name, hourly wage, location and job URL for each listing.
2. Listings are saved to PostgreSQL with the Baitoru job ID as the primary key. Re-runs skip duplicates (ON CONFLICT DO NOTHING) and print only genuinely new jobs.
3. `report.py` exports everything stored to `jobs.csv` (UTF-8 with BOM, so Japanese text opens correctly in Excel).

## Tech

- Python 3.14, requests, BeautifulSoup4
- PostgreSQL + psycopg 3
- Database password kept in a local `.env` file (never committed)

## Setup

    python -m venv venv
    venv\Scripts\activate
    python -m pip install -r requirements.txt

Create a `.env` file with your own database password:

    DB_PASSWORD=your_password

You also need a PostgreSQL database named `shopdb` (the jobs table is created automatically).

## Run

    python scraper.py
    python report.py

## Sample output

See `jobs.csv` — 30 real listings collected on 2026-12-31.

