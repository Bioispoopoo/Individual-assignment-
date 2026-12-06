# FairSpoke: AI pricing assistant for second-hand bicycles

Individual assignment, AI for Business (4602SBAIB), Leiden University 2026.

## MAIN ANSWER

➡️ **[FINAL_ANSWER.ipynb](FINAL_ANSWER.ipynb)**: Q1–Q7 with code, saved outputs and evidence links.

TRACE records (baseline, improvement rounds, checks): [`TRACE/`](TRACE/README.md)

## Run the notebook

- [ ] Python 3.10+ installed
- [ ] `pip install -r requirements.txt`
- [ ] Get a Gemini API key from Google AI Studio (https://aistudio.google.com)
- [ ] `cp .env.example .env` and put the key in `.env` (never commit `.env`)
- [ ] `jupyter notebook FINAL_ANSWER.ipynb` → *Run All*
- [ ] Q1 and Q6 **replay** the saved real API outputs in `outputs/` by default (labelled REPLAY in the notebook). To call the API again, set `FRESH_Q1=1` and/or `FRESH_Q6=1` before starting Jupyter. The Q5 demo always calls the API live.
- [ ] Real Marktplaats listings for the Q4a check: `data/marktplaats_listings.csv`

Provider: Google Gemini API · Model: see notebook header · Date tested: see notebook header.
