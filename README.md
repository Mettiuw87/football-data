# football-data

Football datasets covering 2016–2026, built to analyse match patterns and the timing of goals.

**Last updated:** 16 December 2026

## Leagues

- Serie A — Italy
- Serie B — Italy
- Premier League — England
- Championship — England
- Bundesliga — Germany
- La Liga — Spain
- Ligue 1 — France
- Eredivisie — Netherlands

Actual season coverage is available in each league’s CSV.

## Available datasets

- A combined CSV containing all eight leagues.
- Separate CSV files for each league.

## Data structure

Each CSV contains 12 columns, separated by semicolons. Column names are in Italian.

| Column | Description |
|---|---|
| campionato | League |
| stagione | Season |
| data | Match date |
| squadra_casa | Home team |
| squadra_trasferta | Away team |
| gol_casa | Home team goals |
| gol_trasferta | Away team goals |
| quota_1 | Pre-match home win odds (Bet365) |
| quota_X | Pre-match draw odds (Bet365) |
| quota_2 | Pre-match away win odds (Bet365) |
| minuti_gol_casa_json | Home goal times as a JSON array |
| minuti_gol_trasferta_json | Away goal times as a JSON array |

Odds are decimal, pre-match only. Source: [football-data.co.uk](https://football-data.co.uk/).

Serie B goal times are collected manually from FBref.

## Analysis approach

Analysis considers the timing of goals, home/away status and the current match minute,
for example to study how often a lead is held or recovered.
