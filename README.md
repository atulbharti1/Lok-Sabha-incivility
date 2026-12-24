# Incivility in the Lok Sabha, 2013 vs 2018

Code, data and results for the research note **"Has Parliamentary Debate in India Become Less Civil? Personal Attacks and Disorder in the Parliament, 2013 and 2018"** (Natural Language Processing, E1282, Hertie School, December 2026).

## Research question

Was debate in the Lok Sabha (the lower house of India's Parliament) more uncivil under the BJP-led government (16th Lok Sabha) than under the INC-led government (15th Lok Sabha), and does incivility follow the party or the government/opposition role?

- **H1 (identity polarisation):** personal attacks and interruptions are more frequent in the 16th Lok Sabha than in the 15th.
- **H2 (strategic opposition):** opposition members attack more than government members in both Lok Sabhas, whichever party is in opposition.

Each Lok Sabha is measured by its last full year before a general election: **2013** (15th) and **2018** (16th). The period 2011–13 is a robustness check.

## Main findings

- **H1 not supported.** Personal attacks did not increase: 2.5% → 1.5% of passages for government speakers, 3.1% → 2.6% for the opposition. Interruptions were similar.
- **H2 supported in direction.** Both parties attacked about twice as often in opposition as in government (BJP 3.2% vs 1.3%; INC 3.3% vs 1.6%).
- **Method.** Against 100 hand-labelled passages, the zero-shot model ranks attacks far better (AUC 0.74) than a dictionary of unparliamentary words or Detoxify (AUC 0.52–0.57), but at the 0.5 threshold it detects few attacks, so attack shares are a lower bound.

## Repository contents

| File | Description |
|---|---|
| `lok_sabha_full_pipeline.ipynb` | Google Colab notebook that reproduces every result (see below) |
| `label_sample.xlsx` | 100 hand-labelled passages used as the test set: attack (1) or not (0), plus an x flag for difficult cases |
| `results/` | Tables (CSV) and figures (PNG) reported in the note |

### Results

| File | Content |
|---|---|
| `table_2013_vs_2018.csv` | Main results by year and side: attack share, average attack score, interruptions, with 95% bootstrap CIs |
| `table_2013_vs_2018_bench_swap.csv` | Bench swap: BJP and INC in opposition and in government |
| `table_validation_2013_2018.csv` | Precision, recall, F1 and AUC of all methods against the hand labels |
| `table_validation.csv` | Validation on all 100 labelled passages |
| `table_convergent.csv` | Convergent check: interruptions of passages the model flags vs the rest |
| `table_regression_2013_2018.csv` | Logistic regression, 2013 vs 2018 (SEs clustered by speech) |
| `table_results.csv`, `table_bench_swap.csv`, `table_regression.csv` | Robustness check: 2011–13 vs 2018 |
| `figure1_2013_2018.png` | Figure 1: attacks, interruptions and the bench swap |
| `figure2_validation_2013_2018.png` | Figure 2: validation against the hand labels |

## Pipeline

1. **Data preparation:** downloads the English-version transcripts for 2011–13 and 2018, splits sittings into speeches at speaker labels, keeps speeches of 150–6,000 words, assigns party and government/opposition role, and cuts speeches into passages of about 100 words (18,021 passages).
2. **Validation sample:** stratified random sample of 100 passages (25 per period and side, seed 2026).
3. **Annotation:** loads `label_sample.xlsx` from this repository.
4. **Models and analysis:** scores every passage with `MoritzLaurer/deberta-v3-base-zeroshot-v2.0` (zero-shot NLI) and two baselines, validates them, and computes the results with speech-level bootstrap confidence intervals.

## How to run

Open the notebook in Google Colab (the link is at the top of the notebook), set **Runtime → Change runtime type → T4 GPU**, and run all cells. A full run takes roughly half an hour, most of it for scoring the passages with the models.

## Data sources

- Lok Sabha debates: [RaviRasputin/Parliamentary_Debates-Lok-Sabha-](https://github.com/RaviRasputin/Parliamentary_Debates-Lok-Sabha-), an archive of the official Lok Sabha Secretariat transcripts (downloaded by the notebook).
- Party affiliation: MyNeta candidate data via [in-rolls/indian-politician-bios](https://github.com/in-rolls/indian-politician-bios).

## Author

Atul Bharti, Hertie School, Berlin
