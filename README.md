# Chuva Forte

**How rain falls on Rio de Janeiro and when it turns into flooding: a quality-checked rain record, rain maps between the gauges, intensity-duration-frequency curves, a storm catalogue and the link from rain to its impacts, from the City's open data.**

Rio has kept rain gauges since 1997. The Alerta Rio network reads every 15 minutes (every 5 minutes since 2024), and other networks (INEA, Cemaden, the community sirens) add more gauges. The City's operations centre (COR) records flooded streets and fallen trees, and the 1746 service line records drainage complaints. These records are rarely joined. Chuva Forte joins them, carefully, with numbers that can be checked.

## The hard problem

1. **A trustworthy rain record.** A quality engine flags stuck sensors, spikes, gaps, duplicated readings, clock errors and impossible dates, comparing each gauge with its neighbours. Every flag has a reason and nothing is silently deleted.
2. **Rain between the gauges.** For each 15-minute step, a rain field over the whole city by ordinary kriging with a variogram fitted per storm, compared with inverse-distance weighting. Each method is judged by leaving one gauge out at a time.
3. **Intensity-duration-frequency curves** for every gauge and duration (15 min to 24 h), from annual maxima with GEV and Gumbel fits and bootstrap confidence intervals, plus return periods for every recorded storm.
4. **A storm catalogue.** Storm events are segmented across all gauges, with start, end, peak, volume, area and the path of the heaviest cell over time.
5. **Rain to impact.** COR flooding and fallen-tree occurrences and 1746 drainage requests are matched to the rain that preceded them in their area. The result is the rain thresholds by bairro beyond which impacts become likely, stated as rules and checked on years left out of the analysis.
6. **A storm explorer page.** Replay any storm on the map: rain field, gauges and impacts as they happened.

## How it is checked

- Every quality rule has planted-fault tests on generated gauge series.
- Rain maps are judged on gauges left out, never on the gauges used to build them.
- IDF fits are checked on synthetic series with known parameters before they touch real data.
- Impact thresholds are set on some years and scored on the others.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

Open data of the City of Rio de Janeiro (Data.Rio), from the public BigQuery project `datario`:
- `clima_pluviometro` (gauges and readings);
- `adm_cor_comando` (COR occurrences);
- `adm_central_atendimento_1746` (drainage requests, aggregated by street segment);
- `dados_mestres` (bairros and streets).

The tables are exported and uploaded in a session. Until then, tests run on generated series in the same columns. No personal data: 1746 requests are used only as counts by street segment and time.

## Rules this project follows

- No machine learning: statistics, geostatistics and explicit rules.
- Every number on the page can be traced to readings and a method in `docs/`.
- Results describe the record, not a forecast service.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, SciPy, FastAPI and a TypeScript map page.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
