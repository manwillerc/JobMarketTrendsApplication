# U.S. Employment Explorer

A dashboard for students and job seekers comparing employment, median annual pay, and projected growth across U.S. occupations.

**Website:** https://manwillerc.github.io/JobMarketTrendsApplication/

## Features

- Employment bars showing the ten largest occupations nationally.
- Interactive pay-versus-growth scatter plot with occupation-group filters, title search, and zoom.
- Interactive growth rankings showing the ten highest or lowest projected growth rates, with an independent occupation-group filter.
- Expandable tables with exact wage and growth values.

Scatter controls do not change the employment bars. **Clear filters** shows all eligible occupations; **Reset zoom** restores the view while keeping your filters.

## Run locally

From the repository root:

```bash
python -m http.server 8000 --directory frontend
```

Open http://localhost:8000/. JavaScript and network access to load Plotly from its CDN are needed.

To regenerate the prepared data in a compatible Python environment:

```bash
python -m pip install -r backend/requirements.txt
python backend/process_data.py
```

## Data

The supplied BLS CSV exports cover **May 2025 employment and wages** and **2025–2035 projected growth**. The dataset contains **830 occupations**, including **825 with annual wages** for the scatter plot.

Employment means filled jobs, not current openings. Growth is projected change over the entire decade. National estimates do not describe local conditions or guarantee future outcomes. OEWS employment excludes self-employment, while the projection employment base includes it.

See [sources](frontend/docs/sources.md), [methodology](frontend/docs/methodology.md), and [findings](frontend/docs/findings.md) for details and data limitations.

## Project structure

- `frontend/`: HTML, CSS, JavaScript, prepared JSON, and documentation.
- `backend/`: Python/pandas data preparation and supplied CSV inputs.
- `.github/workflows/pages.yml`: deploys `frontend/` to GitHub Pages on pushes to `main` or manual runs.

The site loads a static JSON snapshot; it does not use a web API, database, or Python application server.
