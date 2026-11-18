# Team Guide

This guide is for everyone on the team. If you get stuck on anything, message Landon.

## PART 1: One-time setup

### 1. Make a GitHub account
1. Go to github.com and click **Sign up**.
2. Follow the steps (email, password, username).
3. Send Landon your GitHub **username** in the group chat.

### 2. Accept the invite to our repo
1. After Landon adds you, GitHub sends an email titled something like "invited you to collaborate."
2. Open the email, click **View invitation**, then click **Accept invitation**.

---

## PART 2: How to start your work (every time)

1. Go to colab.research.google.com and sign in with your Google account.
2. Click **New notebook**.
3. Click the notebook name at the top-left (it says "Untitled") and rename it. Use your name and task, like `ben_cleaning`.
4. Paste this into the first code cell and click the play button on its left. It takes about a minute:

```python
!pip install kagglehub -q
import kagglehub
import pandas as pd
path = kagglehub.dataset_download("asaniczka/tmdb-movies-dataset-2023-930k-movies")
df = pd.read_csv(path + "/TMDB_movie_dataset_v11.csv")
print(df.shape)
```

5. You should see `(1537401, 24)` or close to it. That means the data loaded. `df` is now your data table.
6. Colab turns off after being idle for a while, and the data disappears. If that happens, re-run this first cell.

---

## PART 3: How to save your work to our repo

Do this whenever you finish a chunk of work, and always before you stop for the day.

### Method A: Save straight from Colab
1. In Colab click **File**, then **Save a copy in GitHub**.
2. The first time, Colab asks you to authorize GitHub. Follow the prompts and allow it.
3. In the repository dropdown, pick `a24-box-office-analysis`. If you don't see it, look for a checkbox about including private repos and check it.
4. In the file path box type `drafts/yourname_task.ipynb` (example: `drafts/ben_cleaning.ipynb`).
5. Click **OK**.
6. Check that it worked by going to the repo's main page, clicking the **drafts** folder, and looking for your file.

### Method B: Backup if Method A doesn't work
1. In Colab click **File**, then **Download**, then **Download .ipynb**. The file goes to your Downloads folder.
2. Go to the repo's main page, then click the **drafts** folder.
3. Click **Add file** (top right), then **Upload files**.
4. Drag your downloaded file into the box, or click "choose your files."
5. Scroll down and click the green **Commit changes** button.
6. To update your file later, upload a new copy with the same file name. It replaces the old one.

### Rules
- Only work in your own file. Do not edit other people's files or `final_notebook.ipynb`.
- Never upload the big TMDB dataset to GitHub. It's too large and it won't work.

---

## PART 4: How your notebook must be structured

Prof. wants notebooks laid out like our class labs: a few lines of code, then text explaining it. NOT 100 lines of Python with no explanation. Points are taken off for big blocks of unexplained code.

### Every step looks like this
1. **Text cell** explaining what you are about to do and why, in plain English.
2. **Code cell** with about 10 lines of code or less.
3. Run it so the output shows.
4. **Text cell** explaining what the output means.

### How to add cells
- Click **+ Code** at the top for a code cell.
- Click **+ Text** at the top for a text cell.
- In text cells, start a line with `##` to make a heading.

### Example of one step
Text cell:
```
## Step 3: Count the missing budgets
TMDB uses 0 when a budget is unknown. We need to know how many rows have this problem.
```
Code cell:
```python
print((df["budget"] == 0).sum())
```
Text cell:
```
Most films have a budget of 0, which means the real number is missing. We will remove these rows in the next step.
```

### Before you save
- Click **Runtime**, then **Restart session and run all**. Everything should run top to bottom with no red errors.
- Delete any scratch or test cells.
- Make sure every code cell has a text cell explaining it.

---

## PART 5: How to use AI for help

We are allowed to use AI, but not as a copy and paste machine. Prof will check that we understand everything we turn in.
- Ask for one small step at a time, not the whole task.
- Ask the AI to explain every line it gives you.
- Never paste a huge block of code you don't understand. If you can't explain a line, you can't use it.
- Good prompt: "I have a table called df with a column called budget. Show me the simplest way to count how many rows have budget equal to 0, and explain each line."

---

## PART 6: WHO DOES WHAT? (STEP BY STEP FOR EACH PERSON)

### How to use the steps below
Every numbered step below is one step in your notebook. By default, each step is three cells:
1. A **text cell** saying what you're about to do and why
2. A **code cell** with a few lines
3. A **text cell** saying what the output means

Steps marked **(text only)** need no code. They're decisions or checks, so write your reasoning in a text cell.

Also:
- Start your notebook with a **text cell** containing the title, your name, and a short goal for your task.
- End your notebook with a **text cell** summarizing what you did and what you found.

You can use AI to write the code for each step, one step at a time. Give the AI the context so it doesn't guess. Example prompt:

"I'm in Google Colab. I have a pandas table called df from the TMDB movies dataset. Its columns are: id, title, vote_average, vote_count, status, release_date, revenue, runtime, adult, backdrop_path, budget, homepage, imdb_id, original_language, original_title, overview, popularity, poster_path, tagline, genres, production_companies, production_countries, spoken_languages, keywords. Step: count how many rows have budget equal to 0. Keep the code to a few lines and explain each line."

Run the code, check that the output makes sense, and write the text cells in your own words.

### Ben: General cleaning (file: `drafts/ben_cleaning.ipynb`)
Goal: turn the messy TMDB data into a clean table we can model.
1. Load the data (Part 2).
2. Look at it: `df.head()` and `df.info()`.
3. Count how many rows have budget of 0 and revenue of 0.
4. Keep only rows where budget and revenue are both above 0.
5. Keep only films with status "Released". Remove future release dates and missing dates.
6. Remove fake entries by requiring a minimum number of votes (`vote_count`). Try a small number like 10, and look at what gets removed.
7. Check for very small budgets (like $200) that look fake and decide a cutoff with the team. (text only)
8. Create a new column called `profitable`: 1 if revenue is greater than budget, 0 if not.
9. Count how many films are profitable vs not.
10. Keep only useful columns (title, release_date, budget, revenue, runtime, genres, production_companies, popularity, vote_average, vote_count, original_language, profitable).
11. Save as a CSV: `df_clean.to_csv("cleaned_movies.csv", index=False)`. In Colab click the folder icon on the left, find the file, click the three dots, then Download. Send it to Landon.

### Ethan: Studio labels (file: `drafts/ethan_studios.ipynb`)
Goal: add a column telling us which studio made each film.
1. Load the data (Part 2).
2. Look at the `production_companies` column. It's text like "Company A, Company B".
3. Make a True/False column for Blumhouse, Searchlight, and Warner Bros using `str.contains`.
4. Count how many films match each studio.
5. Look at 10 or so films per studio to check the matches are real.
6. A24 is different: TMDB usually doesn't list A24 as the company, so Landon will give you a list of A24 titles and years. Match by title and release year.
7. Combine everything into one `studio` column with values A24, Blumhouse, Searchlight, Warner Bros, or Other.
8. Count films per studio.
9. When Ben's cleaned file is ready, run your steps on it.

### Sophie: EDA and charts (file: `drafts/sophie_eda.ipynb`)
Goal: find patterns and make the charts for the presentation.
1. Until the cleaned file is ready, practice on the raw data with budget and revenue above 0.
2. Summary statistics with `df.describe()`.
3. Histograms of budget and revenue.
4. Scatter plot of budget vs revenue.
5. Profitable vs not profitable by genre.
6. When Ethan's studio column is ready, compare the studios: budget, revenue, and how often their films are profitable.
7. Pick the 5 to 6 best charts. Give them consistent colors, clear titles, and labeled axes. These go straight into the slides. (text only)

### Landon: Project Manager
- Intro, business problem, and two credible references (one from an independent source like a news article)
- A24 title list for Ethan
- Schedule and check-ins
- Comparison table, conclusion, and the final notebook
- Slides: builds the deck and keeps the look consistent. Each person sends their slide content for their part by Dec 2.
- Video: sets up the recording, edits the video, uploads it to YouTube, and adds the link to the top of the final notebook

### After cleaning (starting around Nov 25): Models
Ben, Ethan, and Sophie each build one model. Landon will update this guide with detailed steps. The three models are logistic regression, decision tree, and KNN.

---

## PART 7: Using the cleaned data
When Ben finishes, Landon will share the cleaned file link. Load it in Colab like this (replace the link with the one Landon sends):

```python
import pandas as pd
df = pd.read_csv("PASTE_LINK_HERE")
```

---

## PART 8: Timeline (final project due Dec 6)
- **Nov 24:** cleaning done
- **Dec 1:** all three models done
- **Dec 2:** final charts done
- **Dec 3-4:** record the video (everyone presents their own part)
- **Dec 5:** submit on Canvas

---

## PART 9: Slides and video
- Every person writes the slide for their own part (what they did, the key chart or result, one takeaway) and sends it to Landon by Dec 2.
- Charts in the slides must come from the final charts in the notebook.
- Keep slides clean: short bullet points, text big enough to read (11-12 pt or larger), no text running off the slide.
- The video is 8-10 minutes with everyone presenting their own part. Practice once before recording.
- After the video is posted, everyone reviews three other groups' projects in the final week. Check Canvas for the date.

---

## Troubleshooting
- **Data disappeared in Colab:** it disconnected. Re-run the first cell.
- **Can't see the repo in Colab:** use Method B in Part 3.
- **Red error message:** copy the whole error, paste it into an AI chat or send it to Landon, and ask what it means.
- **Not sure what to do next:** message Landon.
