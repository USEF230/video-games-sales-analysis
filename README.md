# Video Game Sales Analysis

An exploratory data analysis of the video game market, using sales data to answer 20 business questions about genres, platforms, publishers, regions, and long-term trends.

## Project files

- `Video_Games_Sales_Analysis_20Q.ipynb` — the complete analysis, visualizations, and business insights.
- `Video_Games_Sales_Presentation.pdf` — a presentation of the analysis and recommendations.

## Dataset

The notebook expects `vgsales.csv` in the repository root. The dataset is not included; download it from the [Video Game Sales dataset on Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales) and review the dataset page's terms before using or redistributing it.

The notebook creates `vgsales_cleaned.csv` when run. Both the input and generated CSV are intentionally excluded from Git.

## Analysis highlights

The notebook examines regional and global sales, top-selling games, platform and publisher performance, genre preferences, release trends, market share, and the concentration of sales among hit games. It also compares portfolios and sales efficiency to support practical market and product-planning decisions.

The analysis cleans the source data from 16,598 to 16,325 records before answering the 20 questions.

## Run the notebook

Install the required Python packages:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
```

Place the downloaded dataset, named `vgsales.csv`, in the repository root. Then start Jupyter and open the notebook:

```bash
jupyter notebook
```

The notebook loads the CSV with `pandas.read_csv('vgsales.csv')`.

## License

No license is currently included. Making this repository public allows people to view it, but does not grant permission to reuse or redistribute its contents.
