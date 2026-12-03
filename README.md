🏨 Hotel Booking Demand – Data Analysis

📌 Project Overview

This project focuses on exploring, cleaning, and analyzing the Hotel Booking Demand dataset using Python. The dataset contains hotel reservation information, including booking details, cancellation status, guest information, and stay duration.

The main objective is to understand reservation patterns, analyze cancellation rates, identify outliers, and prepare a cleaned dataset for further analysis.

📂 Dataset

- Dataset Name: Hotel Booking Demand
- Source: "Kaggle – Hotel Booking Demand Dataset" (https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- Input File: "hotel_bookings.csv"

🛠️ Technologies Used

- Python
- Pandas
- NumPy

🔍 Project Workflow

1. Dataset Exploration

- Displayed the first and last five rows.
- Checked the number of rows and columns.
- Examined column data types.
- Generated descriptive statistics.
- Analyzed reservation cancellation and repeated guest counts.
- Explored lead-time statistics.

2. Data Cleaning

- Filled missing country values with ""Unknown"".
- Replaced missing agent values with "0".
- Replaced missing company values with "0".
- Removed duplicate records.
- Checked missing values after cleaning.

3. Feature Engineering

Created two new columns:

- "total_stay_duration": Calculates the total number of weekend and weekday nights.
- "total_guests": Calculates the total number of adults, children, and babies.

4. Reservation Analytics

- Calculated the total number of reservations.
- Counted cancelled and non-cancelled reservations.
- Calculated the overall cancellation percentage.
- Compared cancellation rates by hotel type.
- Compared average lead time between hotel types.

5. Outlier Detection

Used the Interquartile Range (IQR) method to detect outliers in:

- "lead_time"
- "adr" (Average Daily Rate)

Calculated the lower and upper bounds and counted the observations outside these bounds.

6. Export Cleaned Dataset

Saved the cleaned dataset as:

"cleaned_hotel_bookings.csv"

📊 Key Metrics Analyzed

- Total reservations
- Cancellation count
- Non-cancellation count
- Cancellation percentage
- Cancellation rate by hotel type
- Average lead time by hotel type
- Outliers in lead time and average daily rate
- Total stay duration
- Total guests

📁 Project Structure

Hotel-Booking-Demand/
│
├── hotel_bookings.csv
├── cleaned_hotel_bookings.csv
├── hotel_booking_analysis.py
└── README.md

▶️ How to Run the Project

Step 1: Install the required libraries

pip install pandas numpy

Step 2: Download the dataset

Download "hotel_bookings.csv" from the Kaggle dataset link provided above and place it in the project directory.

Step 3: Run the Python script

python hotel_booking_analysis.py

Step 4: View the output

The script displays dataset information, reservation statistics, cancellation rates, and outlier counts. It also generates the cleaned CSV file.

🎯 Learning Outcomes

- Understanding real-world hotel booking data.
- Performing exploratory data analysis (EDA).
- Handling missing values and duplicate records.
- Creating new features using Pandas.
- Calculating reservation and cancellation statistics.
- Detecting outliers using the IQR method.
- Exporting cleaned datasets for further analysis.

🏁 Conclusion

This project demonstrates the process of data exploration, data cleaning, feature engineering, and basic reservation analytics using Python. The cleaned dataset can be used for further visualization, business analysis, and hotel booking cancellation prediction.

---

Project: Week 13 – Hotel Booking Demand Data Analysis
Status: Completed
