# Is Season 2 Worth the Investment?

Can a TV show's first season on IMDb predict how its second season will be rated?
MIS 382N (Advanced Machine Learning) term project, UT Austin, Fall 2026.

**Team:** Akanksha Kaushik, Jennifer Zhang, Samira Gonzalez, Sebastian Trevino, Sherif Fahmy

**Blog post:** https://medium.com/@samigi2002/is-season-2-worth-the-investment-f643380289da

## What's here
- `season2_imdb_forecast.ipynb`: the full analysis, from data cleaning to models and business impact.

## Data
We used IMDb's free public datasets (not included here because of their size).
Download them from https://datasets.imdbws.com and unzip them: `title.basics`,
`title.episode`, `title.ratings`, `title.crew`, `title.principals` and `name.basics`.

The notebook runs in Google Colab and reads the `.tsv` files from Google Drive.
Put them in `MyDrive/Project/Data`, or change `DATA_PATH` in the first code cell.
