# CURIO: TED Talks Discovery

CURIO is a content-based TED Talks recommender with a Streamlit web interface. It was built as the internship project
"Personalized TED Talks Recommendation System Using Machine Learning". It analyses the transcripts and topic tags of
4,005 TED Talks with TF-IDF and cosine similarity, and helps people find talks by liked talks, topics or a phrase.

**Live app:** https://curio-ted-talks-discovery.streamlit.app

![CURIO recommendations (light theme)](ted_discovery/screenshots/light_desktop_recommendations.png)

## Features

- **Discover:** start from talks you like, topics, or a phrase in your own words; combine them freely.
- **Transcript-based recommendations**, with a **topic-tag fallback** for talks that have no transcript.
- **More Like This** on every recommended talk, plus Back, Show more and Surprise me.
- **Explanations:** every card shows the shared topics and the transcript words that contributed most to its score.
- **Library:** search and filter all 4,005 talks; save talks to your account.
- **Accounts:** sign up, log in, profile, saved talks, password reset (see the security notes below).
- **Insights:** the offline evaluation of five approaches (precision, recall, NDCG, MAP, hit rate), read from saved results.
- **Light and dark themes**, background videos and bundled fonts.

## Project structure

```
.
├── .streamlit/config.toml            Streamlit settings (static serving, themes) for Community Cloud
├── ted_discovery/                    The CURIO app
│   ├── app.py                        Entry point
│   ├── pages/                        Home, Discover, Recommendations, Library, Insights, About, Help, Login, Profile, ...
│   ├── recommend.py, original.py     Recommendation logic
│   ├── recommendation_engine.py      Original Module 4 engine
│   ├── data_manager.py, data_access.py   Loading the dataset and trained artefacts
│   ├── flows.py, session.py, auth.py, mailer.py   More Like This and navigation flows, accounts, email
│   ├── components.py, theme.py, styles/          Interface components and styling
│   ├── static/                       Fonts, favicon, background videos
│   ├── ted_talks_prepared.csv        Prepared dataset (4,005 talks)
│   ├── milestone2_outputs/           TF-IDF vectorizers, matrices and similarity matrices (Module 3)
│   ├── module5_outputs/              Evaluation results shown on the Insights page (Module 5)
│   ├── tests/, scripts/              Unit tests and browser tests
│   ├── docs/                         Deployment, security, demo and audit notes
│   ├── screenshots/                  Screenshots of every page in both themes
│   ├── requirements.txt              Runtime dependencies (pinned)
│   └── requirements-dev.txt          Test dependencies
├── module5/                          Evaluation code (metrics and evaluate.py)
├── module5_outputs/                  Evaluation results (same as ted_discovery/module5_outputs)
├── TED_Talks_EDA.ipynb               Module 2: exploratory data analysis
├── Milestone2_Feature_Engineering_Vectorization.ipynb   Module 3: features and vectorization
└── Module5_Evaluation_Metrics.ipynb  Module 5: evaluation
```

## Run locally

Python 3.12 is recommended (tested). From the repository root:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r ted_discovery/requirements.txt
streamlit run ted_discovery/app.py
```

Open http://localhost:8501. The first load takes a few seconds while the similarity matrices load.
Accounts and saved talks are stored in `ted_discovery/data/curio.db`, which is created on first use and never committed.

## Tests

```bash
pip install -r ted_discovery/requirements-dev.txt
python -m pytest ted_discovery/tests
```

Browser tests (Playwright) are in `ted_discovery/scripts/e2e_curio.py`; see `ted_discovery/README_NEW_APP.md`.

## Deploy on Streamlit Community Cloud

1. Fork or use this repository.
2. At https://share.streamlit.io choose **Create app**, then **Deploy a public app from GitHub**.
3. Repository: this repo; branch: `main`; main file path: `ted_discovery/app.py`.
4. Under **Advanced settings** choose Python **3.12**. No secrets are needed.
5. Deploy. Updates: push to `main` and the app redeploys automatically.

Optional environment settings (as secrets) for password-reset email: `CURIO_SMTP_HOST`, `CURIO_SMTP_PORT`,
`CURIO_SMTP_SECURITY`, `CURIO_SMTP_USER`, `CURIO_SMTP_PASSWORD`, `CURIO_MAIL_FROM`, `CURIO_PUBLIC_URL`.
Without them the app works normally and the reset page says that email is not configured.

## Evaluation

Relevance labels are TED's own "related talks" links, which are never used to build recommendations.
The Insights page reads every number from `ted_discovery/module5_outputs/`. Run `python module5/evaluate.py` to regenerate them.
These offline scores measure agreement with TED's links, not user satisfaction.

## Security and data notes (read before sharing the public app)

- Passwords are stored as salted scrypt hashes; sessions are random, hashed, expiring and revocable; repeated failed logins lock an account.
- The session cookie is set by page script, so it is not HttpOnly. There is no email verification. This is a demonstration
  app: do not reuse a password from another site. See `ted_discovery/docs/SECURITY_AND_COOKIES.md`.
- On Streamlit Community Cloud the SQLite database lives on temporary storage: accounts and saved talks are lost whenever the app restarts or redeploys.

## Data and credits

- TED Talks dataset (talk metadata, transcripts and tags) prepared in Modules 1 and 2.
- Fonts: Fraunces, Plus Jakarta Sans and IBM Plex Mono under the SIL Open Font License (`ted_discovery/static/fonts/LICENSE-OFL.txt`).
- Built during the Springboard internship programme.
