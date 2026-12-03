# Spotify-analysis

# Spotify music analysis

## About the project
This project investigates whether sad- sounding songs are more populare then happy-sounding song.
It explores whether the mood of a song is related to its popularity.

## Research question
Are sad-sounding songs more popular than happy-sounding song?

The aim is to compare the popularity of songs with different moods and explore whether there is a relationship between mood and popularity.

## Dataset
The project uses the Spotify Tracks Dataset from Kaggle.

Dataset: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

The original dataset contains approximately 114,000 rows with information about songs, artists, generes and audio features.
This analysis uses a random sample of 20,000 songs after cleaning the data and removing duplicate track IDs.

The dataset is downloaded as a CVS file and imported into Python using pandas. 

## Methods
To categorize song based on how positive or negative they are the project uses the Spotify audio feature called "Valence".

Valence ranges form 0 to 1. Lower values indicate a mote negative or sad-sounding song, while higher values indicate a more positive or happy-sounding song.

The song are divided into three categories:
- Sad: Valence below .4
- Neutral: Valence between . 4 and .6
- Happy: Valence above .6

This categories are difined for this project.

The popularity of songs are then compared in each category. Spotify popularity is measured on a scale from 0 to 100.

## Visualizations

Matplotlib is used to create the two figures

## 1. Bar chart
The bar chart compares the average popularity of sad, neutral and happy song.

They are coded with blue for sad songs, green for neutral songs and yellow for happy songs.

## 2. Boxplot

The boxplot shows the distribution of popularity within each category.

This makes it possible to compare the median and variation in popularity, rather than only looking at the avarage.

# Tools and libraries

- Python
- pandas
- matplotlib
- Jupyter Notebook
- Visual Studio Code
- GitHub

# How to run the project

- 1. Download the Spotify Tracks Dataset from Kaggle
- 2. Save the CVS file as "dataset.cvs" in a project folder
- 3. Open "Analysis.ipynb" in VS Code or Jupiter Notebook
- 4. Update the file path in the notebook according to where the file is stored
- 5. Run the cells in order

The dataset is not included in this GitHub repository

# License

The project code is licensed under the GNU General Public License v3.0. See the LICENSE file.

The Spotify dataset is provided separately through Kaggle and has its own terms. 