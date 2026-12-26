# AI & Social Science Prediction League: Forecasting RCT Results

**Status:** in progress. Submissions open in late January 2027, and the first lock date is March 1, 2027.

**Competition:** [DrivenData: AI & Social Science Prediction League](https://www.drivendata.org/competitions/317/ai-social-science-prediction-league/)

The code repository is private while the competition runs.

The AI & Social Science Prediction League is hosted by The Agency Fund with research teams from Stanford, the University of Toronto, Northwestern, 3ie, the Social Science Prediction Platform and SSRC, and runs on DrivenData. Competitors forecast the results of more than 300 social science randomized controlled trials (RCTs) from the American Economic Association's RCT Registry before those results are published. That comes to about 53,000 questions, mostly treatment effects, plus subgroup effects, differences and interactions. Each forecast is a full distribution (seven quantiles from the 2.5th to the 97.5th percentile), not a single number.

## What I am building

- A data pipeline that gathers the trials' pre-analysis plans and registry entries, plus a training corpus of about 1,650 published impact evaluations fetched through 3ie's public API, with every source's licence recorded and an index of the whole corpus
- A local scorer that reproduces the competition's convolved log score, with a validation set of published RCTs, so forecasts can be checked before they go on the leaderboard
- Forecasting baselines, from effect-size priors learned from the published literature to models that read each trial's pre-analysis plan
- An AI-agent-assisted workflow (Claude Code) for running experiments, logging results and tracking the leaderboard, as in the [GEMS Prize Challenge](gems-challenge.md)

## How it is scored

Each question gets a convolved log score (lower is better). Scores are averaged within each trial, then across trials. Only effects that a trial's paper actually reports are scored, but every question has to be forecast. There are two divisions with separate leaderboards: Open, where any method is allowed, and Reproducible, which uses only offline code with openly licensed models and data. The trials' results come out over 2027, so there are three scoring rounds and a final ranking in early 2028.

## Why it matters

Policymakers and funders often have to decide on a programme before its trial reports. If models can forecast RCT results accurately from the study design alone, they can show which interventions are likely to work, which results would be surprising, and where a new trial would teach us the most.
