# Card-Transaction-Anomaly-Engine

A scalable, portfolio-ready Python project that detects subtle card transaction anomalies by mining patterns from multi-source digital footprints (device logs, sessions, locations). Built with Pandas, scikitlearn, matplotlib, IsolationForest.  

## Features  

- Simulated realistic payment data and digital footprints  
- Anomaly detection algorithms for card risk analytics  

## Tech Stack

- Python 3  
- Jupyter Notebook  
- Pandas, scikit-learn, Faker, Seaborn, Matplotlib  

**Start: Step 1 – Project setup & environment ready**  

- Created a dedicated project folder (`card-anomaly-engine`) with organized subfolders:    
  `data/` for datasets, `notebooks/` for Jupyter notebooks, `scripts/` for Python scripts, `results/` for outputs, and `docs/` for documentation.  
- Initialized a Python virtual environment and installed all required packages (`pandas`, `numpy`, `matplotlib`, `seaborn`, `pyspark`, `jupyter`, `scikit-learn`, `faker`) for reproducible, isolated development.  
- Set up Git for version control and added a `.gitignore` file to keep virtual environments and raw data out of version tracking.  

---  

**Step 2: Data Generation with Synthetic Data**  

- Generated realistic, privacy-safe datasets to simulate credit card transactions and user digital footprints.  
- Built separate tables for:  
  - Card transactions: `transaction_id`, `user_id`, `amount`, `timestamp`, `merchant`, `location`, `channel`, `device_id`.  
  - Digital footprints: `device_id`, `user_id`, `ip_address`, `user_agent`, `session_id`, `geo_location`, `timestamp`.  
- Used [`Faker`], `pandas`, `numpy`, and `random` in a Jupyter notebook to generate thousands of fake records.  
- Saved all generated data as CSV files in the `data/` folder for later analysis and modeling.  
- This enables testing, exploration, and business analytics workflows without using sensitive real-world information.  

---  

**Step 3: Data Exploration, Cleaning & Feature Engineering**  

- Loaded the synthetic datasets (`transactions.csv` and `footprints.csv`) into Pandas DataFrames.  
- Performed initial exploratory data analysis (EDA) to:  
  - Review data shapes, data types, and sample records.  
  - Summarize key statistics and distributions using `.describe()`, `.info()`, and value counts.  
  - Visualize important features with `Seaborn` and `Matplotlib` (histograms, boxplots, heatmaps, count plots).  
  - Detect and address missing or inconsistent values.  
  - Check for and handle duplicate records.  

- Engineered new features critical for anomaly detection, such as:  
  - Five maximum transaction frequency per `user_id` and `device_id`.  
  - Average transaction amounts per user and per merchant.  
  - Time gaps between consecutive transactions.  
  - Finding and removing outliers.

---  

**Step 4: Modeling with Isolation Forest**  

- Used the Isolation Forest algorithm from `scikit-learn` for anomaly detection.  
- Prepared the feature set with engineered metrics like transaction frequency, average amounts, and time gaps.  
- Trained the model on cleaned, engineered datasets.  
- Tuned key parameters:  
	•	`random_state` — To make the dataset re-usable for the model  
	•	`contamination` — Expected proportion of anomalies  

---  

**Step 5: Anomaly Scoring & Results Analysis**  

- Generated anomaly scores for each transaction.
- Classified transactions below the decision function threshold as anomalies.

card-anomaly-engine/  
│  
├── data/                    # Synthetic datasets (CSV)    
├── notebooks/             # Jupyter notebooks for each stage  
│   ├── 01_data_generation.ipynb  
│   ├── 02_eda_feature_engineering.ipynb  
│   └── 03_modeling_isolation_forest.ipynb  
├── scripts/               # Python scripts for reproducible workflow  
├── results/               # Model results and anomaly reports  
└── docs/                  # Documentation and reports  



