# MBTA-Commute-Intelligence

Predicting Boston commute reliability by route, time, and weather.

> I commute from Franklin, MA into Boston every day on the
> Franklin/Foxboro Line - So I built a tool to predict whether
> my train will show up on time.

> Another important note is I want to see the model before the world cup affects the train lines

## What this project does

Collects real-time predictions, alerts, and vehicle positions
from the **MBTA V3 API** every 60 seconds and stores them in a local SQLite database. Covers all 20 MBTA routes - commuter rail,
subway, and Silver Line - with the personal focus on the
**Franklin/Foxboro commuter rail line**

## Roadmap
- [x] Phase 1 - Data pipeline -> Currently working on
- [ ] Phase 2 - Analysis & reliability scores
- [ ] Phase 3 - ML prediction model
- [ ] Phase 4 - Live Streamlit dashboard

## Setup
```bash
pip install -r requirements.txt
echo "MBTA_API_KEY=your_key_here" > .env
python collector.py --loop
```

## Data sources
- **MBTA V3 API** - predictions, alerts, vehicles (free key at api-v3.mbta.com)
- **Open-Meteo** - Boston weather, no key needed