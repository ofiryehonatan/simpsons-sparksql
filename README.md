
🍩 Spark SQL on The Simpsons Dataset

An exercise in Spark SQL with PySpark, run locally in a Jupyter notebook. The notebook loads the full script of The Simpsons (~158K spoken lines across 28 seasons) and answers questions about it with SQL queries on Spark temporary views.

📂 Project Structure
pyspark/
├── simpsons/
│   ├── simpsons_sparksql.ipynb   # the notebook with all queries and results
│   └── *.csv                     # dataset files (not included, see below)
├── .gitignore
└── README.md
📊 Dataset

The Simpsons Dataset on Kaggle. The CSV files are not in this repo because of their size and license. To run the notebook, download them and extract them into the simpsons/ folder.

File	Contents
simpsons_script_lines.csv	Every line of dialogue: speaker, location, episode, word count, timestamp
simpsons_locations.csv	Location IDs and names
simpsons_episodes.csv	Episode metadata: season, IMDB rating, views, air date
⚙️ Setup

Requirements: Python 3, Java (JDK 17+), PySpark

bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install pyspark jupyter
jupyter notebook

Set JAVA_HOME in the first cell of the notebook so it points to your local JDK.

❓ Questions Answered

The CSV files are loaded into DataFrames and registered as temp views (lines_table, locations_table, episodes_table) so they can be queried with plain SQL.

Given examples

Schema and first rows of the script lines
The 10 shortest script lines
The number of lines spoken after the 10-minute mark of an episode

Exercise

Springfield locations: the first 50 locations with "Springfield" in their name (case-insensitive, LIKE)
Quotes from Jerusalem: 20 lines spoken at any location with "Jerusalem" in its name (JOIN between lines and locations)
Most used locations: the top 20 locations by number of lines spoken (GROUP BY). The Simpson Home wins by far with 34,571 lines, followed by Springfield Elementary and Moe's Tavern.
Best seasons on IMDB: seasons ranked by average IMDB rating, with the episode count of each. Season 5 is the highest at 8.34, and the classic seasons 3–8 hold the top spots.
My own question: dialogue volume across seasons (Big Data analysis). For each season, the query scans every script line, joins it with the episodes table and computes total lines, total words, distinct speaking characters and average words per episode.
🛠️ Tech
Apache Spark / PySpark (Spark SQL, DataFrames, temp views)
Jupyter Notebook
SQL: JOIN, GROUP BY, COUNT DISTINCT, try_cast, aggregations
👤 Author

Ofir Yehonatan, Computer Science student at the Academic College of Tel Aviv-Jaffa
