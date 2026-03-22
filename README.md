# 💸 Expense Tracker App

A simple Python-based Expense Tracker application that allows users to record, view, and analyze their expenses efficiently. This project is designed for beginners to understand core Python concepts like data structures, file handling, and basic UI design.

---

## 🚀 Features

- Add new expense records
- View all recorded expenses
- Categorize expenses (e.g., Food, Travel, Bills, etc.)
- Summarize expenses by category or date
- Persistent data storage using file handling
- Simple and user-friendly interface

---

## 🛠️ Tech Stack

- Python 3.x
- Standard Python Libraries (No heavy dependencies)

# 
---

## ⚙️ Setup Instructions

# 1. Clone the Repository
```bash
git clone https://github.com/your-username/expense-tracker.git
cd expense-tracker

# 2. Create Virtual Environment

python -m venv .venv

# Activate Virtual Environment

.venv\Scripts\activate

## Mac/Linux:

source .venv/bin/activate

# Install Dependencies

pip install -r requirements.txt

 # Run the Application
 python main.py


 # Functional Overview
 
1. Add Expense
Input amount, category, date, and description
Data is stored in a structured format (JSON)

2. View Expenses
Displays all saved expense records
Easy-to-read format

3. Summarize Expenses
By category (e.g., Food, Travel)
By date (daily/monthly insights)

4. Data Persistence
Expenses are saved to a file (expenses.json)
Automatically loaded when the app starts