# A24 Box Office Analysis

**IS 4487 Final Group Project | Fall 2026 | University of Utah, David Eccles School of Business**

## Team
- Landon Kirk (Project Manager)
- [Teammate 2]
- [Teammate 3]
- [Teammate 4]

## Business Problem
The target company for our final project is A24, an indie production company that distributes both movies and TV shows, founded in 2012. This company has built their whole brand on distinctive, low-budget filmmaking, and that's where the problem comes in. This model carries real financial risk. If A24 has a movie that flops at the box office, they take a much bigger hit than a major studio like Disney would. To solve this problem, A24 needs a data-driven framework that is built from public movie data to help them predict which projects will make a profit.

## Goal
Build and compare 2-3 models that predict whether a film's revenue will beat its production budget, and compare A24 against similar studios (NEON & Blumhouse) to see what makes A24 different.

## Studio Comparison
Our professor suggested comparing A24 to other studios to see if A24 can differentiate itself and what makes it stand out. We plan to compare A24 against:
- **Neon:** the closest like-for-like rival, with a similar mix of genres and a focus on prestige and international films
- **Blumhouse:** a contrast case, known for very low budgets and mostly horror

We will use studio as a feature in our models and compare budgets, returns, genre mix, and release timing across the three studios in our charts. The final list of studios depends on how many films each one has with usable budget and revenue data.

## Data Sources
1. **Full TMDB Movies Dataset 2024 (1M Movies)** (primary): budget, revenue, genre, runtime, popularity, ratings, release date, and production companies.
   https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies
2. **Rotten Tomatoes Movies and Critic Reviews Dataset** (supplemental): critic and audience scores. Data was scraped in October 2020, so it does not cover recent releases.
   https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset
3. **Letterboxd Movie Ratings Data** (supplemental): movie metadata and user ratings, with TMDB IDs for merging. It is an older snapshot and an incomplete set of Letterboxd films.
   https://www.kaggle.com/datasets/samlearner/letterboxd-movie-ratings-data

The raw datasets are not stored in this repository because of their size. Download them from the links above to run the notebook.

## Approach
We follow the CRISP-DM process:
1. Business understanding
2. Data understanding (loading, exploration, quality checks)
3. Data preparation (cleaning, merging, feature engineering)
4. Modeling (planned: logistic regression, decision tree, and KNN)
5. Evaluation (model comparison and business interpretation)
6. Deployment (conclusions, recommendations, and final presentation)

## Repository Contents
- `final_notebook.ipynb`: the final project notebook
- `drafts/`: individual working notebooks
- `README.md`: project overview

## Deliverables
- Final notebook: `final_notebook.ipynb`
- Presentation video: [link to be added]
- Slides: [link to be added]

## Status
- [x] Repository created
- [ ] Datasets downloaded and checked
- [ ] Data cleaning and EDA
- [ ] Models built and compared
- [ ] Final charts, slides, and video
- [ ] Submitted on Canvas
