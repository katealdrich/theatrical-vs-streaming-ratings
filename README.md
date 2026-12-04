# Theatrical vs. Streaming: Does Release Platform Affect Film Ratings?

Do films that open in theaters get higher audience ratings than films released straight to streaming? I analyzed **3,765 films (2016–2024)** from TMDB to find out.

**Short answer: barely.** Among films with the same genre, runtime, and release year, streaming films rate about **0.09 points lower on a 10-point scale**. That's statistically significant, but small. What kind of film it is matters far more than where it's released.

*Final project for Statistical Data Mining (Fall 2026). Analysis in R.*

![Rating distribution by platform](images/rating_density.png)

---

## Key findings

- **No raw difference.** Streaming and theatrical films have nearly identical rating distributions.
- **The two groups are different kinds of films.** Streaming films are newer, shorter, and more often documentaries, so a direct comparison isn't fair.
- **Among comparable films, streaming rates 0.05–0.09 points lower**, depending on the model. Significant, but very small next to genre effects (documentaries rate about 0.6 points higher than other films).
- **Runtime and genre drive ratings.** Every model ranked runtime, documentary, and animation well ahead of platform.
- **More complex models barely helped.** Random forest was the most accurate, but only about 2.5% better than linear regression, and no model explained more than 27% of the variation in ratings.

---

## Data

- **Source:** [Full TMDB Movies Dataset 2024](https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies) (Kaggle), file `TMDB_movie_dataset_v11.csv`, downloaded 10/30/2026
- **Raw size:** 1,528,106 rows × 24 columns
- **Final sample:** 3,765 films (1,187 streaming, 2,578 theatrical)

TMDB is user-edited, so the raw data includes TV episodes, clips, podcasts, and unreleased titles. Films were kept if they were:

| Filter | Reason |
|---|---|
| Released, non-adult | Removes rumored, planned, and adult titles |
| Released 2016–2024 | Streaming originals were rare before 2016; the cutoff gives films time to collect votes |
| Runtime 60–240 minutes | Removes shorts, clips, and full TV seasons |
| At least 20 votes | Ratings from a handful of votes are unreliable |

Budget was **not** used as a control: it was missing for 91% of streaming films and 44% of theatrical films.

---

## Building the platform variable

The dataset has no release-platform column, so I built one in three steps:

1. **Production-company credits.** Films credited to a verified list of streaming companies (Netflix, Amazon, Apple, Hulu, HBO Max, Disney+, Paramount+, Peacock). Keyword searches produced too many false matches ("hbo" matched *Neighborhood Watch*), so only hand-verified names were kept. This found just **115 streaming films, mostly Amazon**.
2. **Streaming-service homepages.** Films whose official homepage is on a streaming site (e.g., netflix.com). This raised the streaming group to **1,187 films**.
3. **Box-office revenue.** Films with recorded revenue and no streaming match were labeled theatrical. The 68 films that met both rules were excluded as ambiguous.

![Streaming films found before and after adding homepages](images/platform_before_after.png)

---

## Methods

All rating models use the same 2/3 training, 1/3 test split and predict `vote_average` (TMDB rating, 0–10).

| Method | Purpose |
|---|---|
| Linear regression | Platform effect on rating, with and without controls |
| Lasso (10-fold CV, λ_1se) | Variable selection; streaming left unpenalized |
| Regression tree (CART) | Interpretable splits; pruned with the 1-SE rule |
| Random forest, bagging, boosting | Check whether flexible models change the conclusion |
| Classification tree, logistic regression | Describe how streaming and theatrical films differ |

**Controls:** runtime, release year, COVID-era release (2020–21), original language (English or not), and 19 genre indicators.

---

## Results

### Platform effect

| Model | Streaming effect |
|---|---|
| Linear regression, no controls | −0.025 (not significant, p = 0.47) |
| Linear regression, with controls | **−0.090** (p = 0.0097) |
| Lasso (λ_1se) | −0.048 |
| Regression tree / random forest | Low importance (not used in tree; 10th of 24 in random forest) |

### Model comparison (test set)

| Model | Test RMSE | Test R² |
|---|---|---|
| Random forest | **0.671** | **0.264** |
| Boosting (shrinkage 0.1) | 0.683 | 0.238 |
| Linear regression (with controls) | 0.688 | 0.226 |
| Lasso (λ_1se) | 0.694 | 0.214 |
| Bagging | 0.697 | 0.206 |
| Regression tree (pruned) | 0.706 | 0.186 |
| Baseline (predict the mean) | 0.782 | 0.000 |

### What distinguishes streaming films

| Model | Accuracy | Streaming correctly identified | Theatrical correctly identified |
|---|---|---|---|
| Baseline (always theatrical) | 71.1% | 0% | 100% |
| Classification tree | 76.5% | 47.4% | 88.3% |
| Logistic regression | 78.6% | 53.7% | 88.7% |

Release year was the strongest separator: before 2020, 83% of films were theatrical; from 2020 on, the split was about 50/50. Documentaries released from 2020 on were 89% streaming.

---

## Limitations

- **Association, not causation.** Marketing, exposure, and budget aren't controlled for.
- **Platform labels are a proxy.** Some streaming films get short theatrical runs, and theatrical films without reported box office couldn't be labeled.
- **Netflix-heavy sample.** Netflix makes up 76% of streaming films, so results mainly describe Netflix releases.
- **TMDB ratings only.** Results may differ for IMDb or Rotten Tomatoes.

## Next steps

- Add budget and marketing data
- Compare with IMDb and Rotten Tomatoes ratings
- Use official release-type data for platform labels
- Track audience engagement over time
- Include data with an even split of streaming platforms

---

## Repository structure

- [`Theatrical vs Streaming.ipynb`](Theatrical%20vs%20Streaming.ipynb): full analysis (R)
- [`Theatrical vs. Streaming Films.pdf`](Theatrical%20vs.%20Streaming%20Films.pdf): project presentation
- `images/`: figures used in this README
- `README.md`

## How to run

1. Download `TMDB_movie_dataset_v11.csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies) and place it in the repository folder. (The raw data is not included here.)
2. Install the R packages:
   ```r
   install.packages(c("ggplot2", "showtext", "glmnet", "rpart", "rpart.plot",
                      "randomForest", "gbm"))
   ```
3. Open `Theatrical vs Streaming.ipynb` in Jupyter with an R kernel and run all cells.

Results may differ slightly with a newer download, since TMDB vote counts and popularity change over time.

---

*Film data from The Movie Database (TMDB), via Kaggle. Presentation template by Slidesgo, icons by Flaticon, images by Freepik.*
