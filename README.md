# Hotel Booking Demand - Beginner EDA Project

This project is prepared for CSB314 Major Project / CA 04. It uses **Option 10 - Hotel Booking Demand**, the simplest starting option in the assignment because it has one main CSV file. The assignment explicitly allows a clearly documented student-created lookup table for integration tasks.

## 1. Dataset download (required)

1. Open the official Kaggle dataset page: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
2. Sign in to a free Kaggle account if asked and check the current licence/terms displayed on the page.
3. Download the dataset ZIP and extract `hotel_bookings.csv`.
4. Put the CSV here: `Hotel_Booking_EDA_Project/data/hotel_bookings.csv`

The full Kaggle CSV is not included in this ZIP. The assignment says not to upload the full Kaggle dataset unless requested. The notebook checks for the file at the relative path above and shows an instruction if it is missing.

## 2. Run commands

Open Terminal in this project folder and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `Hotel_Booking_EDA.ipynb`. Select the Python 3 kernel and use **Kernel -> Restart & Run All**. Save the notebook after all cells finish.

## 3. Project files

```text
Hotel_Booking_EDA_Project/
├── Hotel_Booking_EDA.ipynb   # Main documented project (Units I-VI)
├── eda_utils.py              # Reusable missing-value and IQR functions
├── requirements.txt          # Required Python libraries
├── README.md                 # Setup and dataset instructions
├── data/                     # Put hotel_bookings.csv here
└── outputs/                  # Charts and file I/O examples are saved here
```

## 4. Why this dataset was selected

Option 10 has one main table and is easy to begin with. It contains date parts, hotel categories, booking/cancellation flags, guest counts, ADR and stay details. To demonstrate merge, join and concat, the notebook creates a small **student-created month lookup table**. It is clearly labelled and is not claimed to be a second original Kaggle table.

## 5. Important before submission

- Add your name in the notebook title section.
- Verify the licence/terms on Kaggle at the time you download the data.
- Do not submit until the full Kaggle file is in the `data` folder and every notebook cell has been run successfully.
- The assignment requires saved actual outputs, visualisations, at least two observations under each graph, detailed Markdown explanations and the helper script. Run the notebook and save it with those outputs visible.
- Keep the downloaded dataset local unless your instructor specifically asks you to upload it.
- Submit the notebook, `eda_utils.py` and `requirements.txt` through the channel stated by your instructor.

## 6. Viva-friendly project explanation

**What did I do?** I studied hotel booking records to find patterns in booking count, arrival month, cancellations, daily rate and length of stay.

**Why EDA?** Before building any model, I wanted to understand the data, check missing values and see which patterns are present.

**Why NumPy?** NumPy performs fast calculations on arrays and helps with vectorisation, broadcasting and sampling.

**Why Pandas?** Pandas loads the CSV, cleans values, creates new columns, groups records and joins the month lookup.

**Why a lookup table?** The selected Kaggle option has only one original table. The assignment allows a small documented lookup table, so I created one row for each calendar month to practise table integration.

**What is the difference between merge, join and concat?** `merge` combines tables using column keys, `join` combines data using index labels, and `concat` stacks tables along rows or columns.

**What is an outlier?** An outlier is a value far from the rest of the values. I checked ADR using IQR and Z-score and compared retaining, removing and capping it. I did not delete all outliers automatically.

**Does correlation mean causation?** No. Correlation only describes an association. Other variables such as hotel type or arrival month may influence the pattern.

**What is the limitation?** The dataset is historical (2015-2017), and its patterns may not describe current hotel demand.
