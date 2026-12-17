# Customer Feedback Data Cleaning System

## Project Overview
A Python-based mini project developed in **JupyterLab** to clean and preprocess customer feedback data stored in JSON format.

The project focuses on improving data quality by handling inconsistent ratings, missing values, unnecessary whitespace, and duplicate records.

## Key Features
- **Rating Standardization:** Converts text-based ratings into numeric values.
- **Whitespace Handling:** Removes unnecessary spaces from ratings and feedback.
- **Missing Value Handling:** Identifies and handles missing age values.
- **Duplicate Detection:** Identifies duplicate customer records.
- **JSON File Handling:** Reads and processes data from JSON files.

## Technologies Used
- Python
- JupyterLab
- Anaconda
- JSON

## Data Structures Used
| Data Structure | Purpose |
|---|---|
| List | Stores multiple customer records |
| Dictionary | Stores individual customer details |
| Set | Tracks unique customer names |

## Project Structure
```text
Customer-Feedback-Data-Cleaning/
│
├── customer_feedback.ipynb
├── data/
│   └── store_data.json
├── README.md
└── requirements.txt
```

## How to Run
1. Clone this repository:
   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```
2. Open the project in JupyterLab.
3. Install required libraries if needed.
4. Open `customer_feedback.ipynb`.
5. Run all cells to see the results.

## Learning Outcomes
- Practical understanding of Python data structures.
- JSON file handling.
- Data cleaning and preprocessing.
- Writing reusable Python functions.
- Handling real-world data inconsistencies.

## Author
Developed as part of my Python programming and AI/ML learning journey.

**If you find this project useful, feel free to explore the repository!**
