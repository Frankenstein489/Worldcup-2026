# WC2026 Predictor

A web app that compares two machine learning models predicting FIFA World Cup 2026 matches. For every fixture, each model gives a probability of a home win, a draw and an away win. As matches finish, the app scores both models against the real results and ranks them on a leaderboard.

The predictions come from XGBoost classifiers trained on historical match data, not from a language model.

## Results

Scored on the 102 finished matches (the third-place match and the final were not yet played in the data). The metric is the Ranked Probability Score (RPS), where lower is better.

| Model                      | Matches | Avg RPS (lower is better) | Correct outcome picks |
| -------------------------- | ------- | ------------------------- | --------------------- |
| Sunless                    | 102     | **0.2219**                | 56 / 102 (54.9%)      |
| Frank                      | 102     | 0.2433                    | 55 / 102 (53.9%)      |
| Baseline: 1/3 each outcome | 102     | 0.2451                    | n/a                   |

Average RPS by stage:

| Stage          | Matches | Sunless | Frank  |
| -------------- | ------- | ------- | ------ |
| Group stage    | 72      | 0.2174  | 0.2417 |
| Round of 32    | 16      | 0.2085  | 0.2905 |
| Round of 16    | 8       | 0.3042  | 0.2390 |
| Quarter-finals | 4       | 0.1807  | 0.1056 |

| Semi-finals # WC2026 Predictor

A web app that compares two machine learning models predicting FIFA World Cup 2026 matches. For every fixture, each model gives a probability of a home win, a draw and an away win. As matches finish, the app scores both models against the real results and ranks them on a leaderboard.

The predictions come from XGBoost classifiers trained on historical match data, not from a language model.

## Results

Scored on 103 matches: the 102 finished matches in the fixtures data plus the final (Spain 1-0 Argentina). The third-place match (France vs England) is not included because its result is not in the data. The metric is the Ranked Probability Score (RPS), where lower is better.

| Model                      | Matches | Avg RPS (lower is better) | Correct outcome picks |
| -------------------------- | ------- | ------------------------- | --------------------- |
| Sunless                    | 103     | **0.2217**                | 57 / 103 (55.3%)      |
| Frank                      | 103     | 0.2421                    | 56 / 103 (54.4%)      |
| Baseline: 1/3 each outcome | 103     | 0.2454                    | n/a                   |

Average RPS by stage:

| Stage          | Matches | Sunless | Frank  |
| -------------- | ------- | ------- | ------ |
| Group stage    | 72      | 0.2174  | 0.2417 |
| Round of 32    | 16      | 0.2085  | 0.2905 |
| Round of 16    | 8       | 0.3042  | 0.2390 |
| Quarter-finals | 4       | 0.1807  | 0.1056 |
| Semi-finals    | 2       | 0.2441  | 0.2157 |
| Final          | 1       | 0.2029  | 0.1220 |

What this shows:

- Sunless finished ahead overall, mainly in the group stage and the round of 32.
- Frank scored better in the round of 16, quarter-finals, semi-finals and the final, but those stages have only 15 matches in total, so the difference is mostly noise.
- Frank's average RPS is only slightly better than predicting 1/3 for every outcome, so it adds little over a no-information baseline. Sunless is somewhat better than the baseline.
- Both models pick the correct outcome in a little over half of the matches. Of the 103 matches, 51 were home wins, 20 were draws and 32 were away wins.
- With about 100 matches, the gap between the models is small enough that it could change with a different sample.

"Correct outcome picks" counts the match as correct when the outcome with the highest predicted probability happened. RPS and the outcome are calculated the same way as in the app's leaderboard (`App/lib/data.ts`), using the full-time score from the fixtures data.

### The final: Spain vs Argentina (2026-07-20)

Spain won 1-0. Each model's predicted probabilities:

| Model   | Spain win | Draw | Argentina win | RPS    |
| ------- | --------- | ---- | ------------- | ------ |
| Frank   | 62.4%     | 5.7% | 32.0%         | 0.1220 |
| Sunless | 55.0%     | 0.0% | 45.0%         | 0.2029 |

Both models picked Spain, so both called the outcome correctly. Frank was more confident in Spain, which gives it the better score on this one match. For Frank, the largest SHAP contributions came from both teams' recent goals conceded and the Elo difference.

## How it works

1. Match data: about 50,000 international results are used to build features such as Elo rating, recent form, goals for and against, head-to-head record and match importance. Features use only information from before each match, so there is no leakage.
2. Training: three XGBoost binary classifiers per model (win, draw, loss).
3. Predictions: written as JSON files, one per tournament stage, into `App/public/predictions/`. Each prediction includes SHAP values that explain which features drove it.
4. Web app: a Next.js app reads the fixtures and prediction files, shows the matches, groups, bracket and leaderboard, and scores finished matches.

## Project structure

```text
App/      Next.js web app (matches, groups, bracket, leaderboard, login, signup)
Pranay/   Python pipeline for the "Frank" model (fetch_fixtures.py, run_train.py, run_predict.py)
Pemba/    Python pipeline for a second model (scrapes eloratings.net)
```

## Run the web app

```bash
cd App
npm install
npm run dev
```

Then open http://localhost:3000.

Create `App/.env.local` (it is git-ignored) with:

```text
FD_API_KEY=your_football_data_org_key
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

- `FD_API_KEY` is a free key from football-data.org. It is used by `/api/fixtures`.
- The two Supabase values are only needed for login and signup. Signup writes a row to a `users` table with `id` and `username`.

## Train and predict (Frank model)

```bash
cd Pranay
pip install -r requirements.txt
python fetch_fixtures.py
python run_train.py
python run_predict.py
```

The first training run downloads and caches the historical results. Predictions are written to `Pranay/predictions/` and `App/public/predictions/`.

## Limitations

- The comparison covers about 100 matches, so small differences between models are not reliable.
- Football results are noisy, and draws are hard for any model to predict.
- The score is calculated from the fixtures data's full-time score.
- This is a personal project, not betting advice.
  | 2 | 0.2441 | 0.2157 |

What this shows:

- Sunless finished ahead overall, mainly in the group stage and the round of 32.
- Frank scored better in the round of 16, quarter-finals and semi-finals, but those stages have only 14 matches in total, so the difference is mostly noise.
- Frank's average RPS is only slightly better than predicting 1/3 for every outcome, so it adds little over a no-information baseline. Sunless is clearly better than the baseline.
- Both models pick the correct outcome in a little over half of the matches. In this data, 50 matches were home wins, 20 were draws and 32 were away wins.
- With about 100 matches, the gap between the models is small enough that it could change with a different sample.

"Correct outcome picks" counts the match as correct when the outcome with the highest predicted probability happened. RPS and the outcome are calculated the same way as in the app's leaderboard (`App/lib/data.ts`), using the full-time score from the fixtures data.

## How it works

1. Match data: about 50,000 international results are used to build features such as Elo rating, recent form, goals for and against, head-to-head record and match importance. Features use only information from before each match, so there is no leakage.
2. Training: three XGBoost binary classifiers per model (win, draw, loss).
3. Predictions: written as JSON files, one per tournament stage, into `App/public/predictions/`. Each prediction includes SHAP values that explain which features drove it.
4. Web app: a Next.js app reads the fixtures and prediction files, shows the matches, groups, bracket and leaderboard, and scores finished matches.

## Project structure

```text
App/      Next.js web app (matches, groups, bracket, leaderboard, login, signup)
Pranay/   Python pipeline for the "Frank" model (fetch_fixtures.py, run_train.py, run_predict.py)
Pemba/    Python pipeline for a second model (scrapes eloratings.net)
```

## Run the web app

```bash
cd App
npm install
npm run dev
```

Then open http://localhost:3000.

Create `App/.env.local` (it is git-ignored) with:

```text
FD_API_KEY=your_football_data_org_key
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

- `FD_API_KEY` is a free key from football-data.org. It is used by `/api/fixtures`.
- The two Supabase values are only needed for login and signup. Signup writes a row to a `users` table with `id` and `username`.

## Train and predict (Frank model)

```bash
cd Pranay
pip install -r requirements.txt
python fetch_fixtures.py
python run_train.py
python run_predict.py
```

The first training run downloads and caches the historical results. Predictions are written to `Pranay/predictions/` and `App/public/predictions/`.

## Limitations

- The comparison covers about 100 matches, so small differences between models are not reliable.
- Football results are noisy, and draws are hard for any model to predict.
- The score is calculated from the fixtures data's full-time score.
- This is a personal project, not betting advice.
