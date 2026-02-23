# Monopoly City Music Lab

AI-generated instrumental reference music for a cartoonish Monopoly-style game set across major U.S. cities.

## What’s included

- 7 cities:
  - New York City
  - San Francisco
  - West Palm Beach (Mar-a-Lago bonus vibe)
  - Las Vegas (Area 51 bonus vibe)
  - Dallas
  - Washington DC
  - Los Angeles
- 35 total tracks (5 per city)
  - Core tracks generated with **ElevenLabs** + **MiniMax**
  - Bonus tracks generated with **Google Gemini (Lyria RealTime)**
- Playlist site: `index.html`

## Run locally

```bash
python3 -m http.server 8080
```

Then open:

- http://localhost:8080

## Notes

All prompts were constrained to:

- instrumental only
- no lyrics
- no voices
- no singing

Track metadata is in `manifest.json`.
