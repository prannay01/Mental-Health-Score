# Mansik Santulan Score

Predicts a student's mental health score from their social media habits, sleep, study time and stress level, using a scikit-learn regression model served over a FastAPI endpoint.

**API:** https://mansik-santulan-score.onrender.com

## How it works

The frontend is a plain HTML/CSS/JS form. It posts twelve inputs to `/predict` on the hosted API, which loads the pickled model and returns a predicted score.

```
index.html + style.css + script.js   ->   POST /predict   ->   FastAPI + Mental_Health_Model.pkl
        (GitHub Pages)                                              (Render)
```

## Inputs

| Field | Type |
|---|---|
| Age | 10-100 |
| Gender | Male / Female |
| Country | free text (top 10 kept, rest grouped as "Other") |
| Academic level | High School / Undergraduate / Graduate |
| Most used platform | Facebook, Instagram, Snapchat, Twitter, YouTube, TikTok, LinkedIn, LINE, KakaoTalk, VKontakte, WhatsApp, WeChat |
| Purpose of use | Networking / Education / Entertainment / News |
| Avg daily usage hours | 0-24 |
| Daily unlocks | 0+ |
| Study hours | 0-24 |
| Physical activity hours | 0-24 |
| Sleep hours per night | 0-24 |
| Stress level | Low / Medium / High / Very High |

Returns a single float: the predicted mental health score.

## Running the backend locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Then point `API_BASE` in `script.js` at `http://localhost:8000` instead of the Render URL. Interactive API docs are at http://localhost:8000/docs once it is running.

## Repository contents

| File | Purpose |
|---|---|
| `index.html`, `style.css`, `script.js` | frontend |
| `main.py` | FastAPI app, single `/predict` endpoint |
| `Mental_Health_Model.pkl` | trained model (25 MB) |
| `ML_Project.ipynb` | training and exploration notebook |
| `Student Social Media And Mental Health Impact.csv` | dataset |
| `requirements.txt` | Python dependencies |

## Note

This is a course project. The score is a model output trained on a small dataset, not a clinical assessment, and should not be used as one.
