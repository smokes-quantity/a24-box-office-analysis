# A24 Box Office Analysis

**IS 4487 Final Group Project | Fall 2026 | University of Utah, David Eccles School of Business**

## Team
- Landon Kirk (Project Manager)
- Ben Boss
- Sophia O Hara
- Ethan Herteux

## Business Problem
The target company for our final project is A24, an indie production company that distributes both movies and TV shows, founded in 2012. This company has built their whole brand on distinctive, low-budget filmmaking, and that's where the problem comes in. This model carries real financial risk. If A24 has a movie that flops at the box office, they take a much bigger hit than a major studio like Disney would. To solve this problem, A24 needs a data-driven framework that is built from public movie data to help them predict which projects will make a profit.

## Goal
Build and compare 2-3 models that predict whether a film's revenue will beat its production budget, then use the results to see what makes A24 different from other studios.

## Studio Comparison
Our professor suggested comparing A24 to other studios to see if A24 can differentiate itself and what makes it stand out. We plan to compare A24 against:
- **Blumhouse:** a low-budget, horror-heavy contrast
- **Searchlight Pictures:** a prestige studio similar in taste to A24
- **Warner Bros:** a major-studio benchmark

We also looked at Neon, A24's closest rival, but only 5 of its films in our primary dataset have usable budget and revenue figures, which is too few to compare.

We will compare budgets, returns, genre mix, and release timing across these studios in our charts. A24's sample is small, so findings about A24 will be descriptive rather than statistically strong.

## Data Sources
1. **Full TMDB Movies Dataset 2024 (1M Movies)** (primary): budget, revenue, genre, runtime, popularity, ratings, release date, and production companies. It has about 1.5 million films, of which roughly 18,800 have both budget and revenue before cleaning.
   https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies
2. **Rotten Tomatoes Movies and Critic Reviews Dataset** (supplemental): critic and audience scores. Data was scraped in October 2020, so it does not cover recent releases.
   https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset
3. **Letterboxd Movie Ratings Data** (supplemental): movie metadata and user ratings, with TMDB IDs for merging. It is an older snapshot and an incomplete set of Letterboxd films.
   https://www.kaggle.com/datasets/samlearner/letterboxd-movie-ratings-data

The raw datasets are not stored in this repository because of their size. Download them from the links above to run the notebook.

## Data Notes
- **Missing and fake values:** Many films in TMDB have budget or revenue recorded as 0, and some entries have fake or impossible values. We clean these before modeling.
- **Identifying A24 films:** TMDB usually lists the companies that produced a film, not the one that distributed it, so searching for "A24" misses many of its best-known films (for example Hereditary, Midsommar, and Lady Bird). We plan to identify A24 films with a title list instead.
- **Training data:** The models are trained on all films with usable budget and revenue data, not only A24 films, because A24 alone has too few.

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
- [x] TMDB dataset downloaded and checked
- [ ] Rotten Tomatoes and Letterboxd datasets checked
- [ ] Data cleaning and EDA
- [ ] Models built and compared
- [ ] Final charts, slides, and video
- [ ] Submitted on Canvas
