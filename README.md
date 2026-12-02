# Netflix TV Shows Clustering

## Project Overview

This project uses unsupervised machine learning to group TV shows from a Netflix titles dataset based on their numerical features.

The goal is to identify groups of shows with similar characteristics using K-Means and Hierarchical Clustering.

## Dataset

The project uses `netflix_titles.csv`.

The analysis focuses on TV Shows and uses the following five features:

- Seasons
- Release Year
- Maturity
- Number of Genres
- Number of Countries

The final dataset contains 2,408 TV shows after removing records with missing maturity ratings.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Google Colab

## Project Workflow

1. Loaded the Netflix titles dataset and selected TV Shows.
2. Cleaned the data and created numerical features.
3. Applied K-Means clustering to unscaled features to understand the effect of feature scaling.
4. Standardized the features using StandardScaler.
5. Used the Elbow Method to compare different numbers of clusters.
6. Applied K-Means clustering with six groups.
7. Analysed group profiles and Kids' TV tag percentages.
8. Applied Hierarchical Clustering using Ward's method.
9. Compared the K-Means and Hierarchical Clustering results.
10. Repeated K-Means without the number of countries feature to study its impact.

## Key Results

- TV Shows retained for analysis: 2,408
- Number of clusters selected: 6
- Largest K-Means group: 1,059 shows
- Smallest K-Means group: 43 shows
- Hierarchical clustering sample size: 40 shows
- Last join height in the sample dendrogram: 9.38

### K-Means Group Sizes

| Group | Number of Shows |
|---|---:|
| Group 0 | 1,059 |
| Group 1 | 592 |
| Group 2 | 511 |
| Group 3 | 137 |
| Group 4 | 66 |
| Group 5 | 43 |

## Conclusion

The project demonstrates how unsupervised learning can group TV Shows using numerical features. K-Means and Hierarchical Clustering produced broadly similar groups, although some differences were observed. Removing the number of countries feature also changed the group-size distribution, showing that feature selection influences clustering results.

These groups are exploratory patterns and should not be treated as official categories or measures of audience preferences.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Keep `netflix_titles.csv` in the same folder as the notebook.
4. Open `netflix_clustering.ipynb` in Google Colab or Jupyter Notebook.
5. Run all cells from top to bottom.

## Installation

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## Project Files

- `netflix_clustering.ipynb` – Complete analysis and clustering implementation.
- `netflix_titles.csv` – Dataset used for analysis.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project description and instructions.
