# Understanding Movie Ratings From Pre-Release Factors

Ruben Ruiz-Barriga
***Course: BAN 6003 (Data Management and Analytics Integration)***

This repository contains the project notebook, curated data files, environment files, and output folders for the final project.

## Start Here

The main project notebook is located at:

`notebooks/movie_final_project.ipynb`

The notebook documents the complete project workflow, including:


1. Project Summary
2. Business problem and analytical question
3. Data sources and raw data description
4. Data profiling summary
5. Cleaning and transformation summary
6. Integration, database, SQL and ABT construction
7. Data dictionary and final ABT checks
8. Modeling or analytical method
9. Results and business interpretation
10. Limitations, ethics and responsible use
11. Business recommendations
12. AI Use Disclosure

## Data

The original CSV datasets used in this project are stored in the `data/` directory.

The project uses the following datasets:

- movies_metadata.csv
- ratings.csv
- credits_curated.csv
- keywords_curated.csv

This project uses movie metadata, user ratings, credits, and keywords. The final ABT contains one row per movie.

Important: `ratings.csv` is rating-event-level, not movie-level. Aggregate ratings by `movieId` before merging ratings into a movie-level ABT.

See `data/README.md` for row meaning, expected keys, and join guidance for each file.

## Working Environment

Recommended path:

1. Clone or download the project repository from this template.
2. You can work in GitHub Codespaces or in local VS Code.
3. Install dependencies with python -m pip install -r requirements.txt if working locally.
4. Open notebooks/movie_final_project.ipynb.
5. Run cells from top to bottom.

Local path:

```bash
conda activate base
python -m pip install -r requirements.txt
code .
```

## Expected Repository Organization

project/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── movie_final_project.ipynb
│
├── outputs/
│   ├── movies_data_dictionary.csv
│   ├── movies_final_abt.csv
│   └── movies_model_metrics.csv
│
├── reports/
│   └── movies_final_report.html
│
├── README.md
└── requirements.txt

## AI Use Disclosure
ChatGPT was used as an AI assistance tool throughout this project to explain and provide Python and SQL syntax support, clarify modeling concepts, and assist with understanding model evaluation metrics.

ChatGPT also assisted with troubleshooting model reproducibility issues related to data ordering and train/test splitting. Additionally, it was used to review and revise selected written explanations, provide feedback on grammar, sentence structure, and clarity, clarify technical concepts, and provide a template for organizing the project's README file.

The code, data preparation, model development, results, analysis, interpretations, and conclusions submitted in this project are my own.
