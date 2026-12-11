# Spotify music analysis

## About the project
This project investigates whether sad sounding songs are more popular than happy sounding song.
It explores whether the mood of a song is related to its popularity.

## Research question
Are sad-sounding songs more popular than happy sounding song?

The aim is to compare the popularity of songs with different moods and explore whether there is a relationship between mood and popularity.

## Results
The analysis suggests that sad sounding and happy sounding songs have similar average popularity scores. 

## Dataset
The project uses the Spotify Tracks Dataset from Kaggle.

Dataset: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

The original dataset contains approximately 114,000 rows with information about songs, artists, genres and audio features.
This analysis uses a random sample of 20,000 songs after cleaning the data and removing duplicate track IDs.

The dataset is downloaded as a CSV file and imported into Python using pandas. 

## Methods
To categorize song based on how positive or negative they are the project uses the Spotify audio feature called "Valence".

Valence ranges from 0 to 1. Lower values indicate a more negative or sad sounding song, while higher values indicate a more positive or happy sounding song.

The song are divided into three categories:
- Sad: Valence below 0.4
- Neutral: Valence between 0.4 and 0.6
- Happy: Valence above 0.6

This categories are defined for this project.

The popularity of songs are then compared in each category. Spotify popularity is measured on a scale from 0 to 100. The analysis compares average popularity and the distribution of popularity across the different mood categories.

The project uses the MusicBrainz API: https://musicbrainz.org/genres to retrieve genre names. These are compared with the genres in the Spotify dataset. Two matching genres, ambient and afrobeat, are used for an additional visualization. 

## Visualizations

Matplotlib is used to create the following figures:

### 1. Bar chart - Average popularity by mood
The bar chart compares the average popularity of sad, neutral and happy song.

They are coded with blue for sad songs, green for neutral songs and yellow for happy songs.

### 2. Dot plot - Average popularity by mood
The dot plot shows the same averages as the bar chart, but uses a narrower y-axis range to make small differences easier to see.

Comparing these two figures illustrates how the choice of visualization can effect the interpertation of the data. 

### 3. Boxplot - Popularity by mood           
The boxplot shows the distribution of popularity within each mood.

It makes it possible to compare the median and variation in popularity rather than only looking at averages.

### 4. Histogram - Distribution of song popularity
The histogram shows how popularity scores are ditributed among the 20 000 song in the sample.

### 5. Hexbin plot - Valence and song popularity
The hexbin explores the relationship between valence and popularity. it groups observations into hexagons to reduce the problem of overlapping points in a larger dataset.

### 6. Stacked bar chart - Mood distribution by genre
The 100% stacked bar chart compares the proportions of sad, neutral and happy songs in the ambient and afrobeat genres.

These genres were retrieved from the MusicBrainz API.

# Tools and libraries

- Python
- pandas
- matplotlib
- Jupyter Notebook
- Visual Studio Code
- GitHub
- MusicBrainz API

# How to run the project

-  Download the Spotify Tracks Dataset from Kaggle
-  Save the CSV file as "dataset.csv" in a project folder
-  Open "Analysis.ipynb" in VS Code or Jupyter Notebook
-  Update the file path in the notebook according to where the file is stored
-  Run the cells in order

The dataset is not included in this GitHub repository.

# Author
This project is created by Helene B. Granseth as a part of a university course project.

# Contributing
This is a student project. Suggestions and improvements can be submitted through GitHub issues.

# How to cite
If you use this project, please cite the author, project and GitHub repository:

Granseth, H. B. (2026). Spotify Music Analysis. GitHub. https://github.com/HeleneGranseth/Spotify-analysis

# License

The project code is licensed under the GNU General Public License v3.0. See the LICENSE file.

The Spotify dataset is provided separately through Kaggle and has its own terms. 

# AI Declaration

I have used ChatGpt (Open AI GPT-6.2) as a support tool during this project. It has been used for debugging, understanding Python code and structuring the documentation.

I have reviewed and adapted the suggestions to my project and take responsibility for the final analysis and results 