# 📚 Library Management System

A lightweight, interactive **Library Management System** built with **Python** and **Streamlit** to manage book catalogs, member registrations, book issuing/returning, automatic overdue fine calculations, and CSV reporting.

Live app: https://library-management07.streamlit.app

## ✨ Features

- **Real-Time KPI Dashboard:** Live metrics for total book titles, available vs. total copies, registered members, active loans, overdue loans, and total fines.
- **Books Catalog Management:** Add new books with unique ISBN validation, search by title/author/ISBN, and safely delete titles that have no active loans.
- **Member Management:** Register members with duplicate-email checks, search member records, and prevent removal of members holding borrowed books.
- **Circulation & Fine Calculation:**
  - Automatically assigns a **14-day** due date upon issuing a book and decrements available stock.
  - Restores available copies upon return and calculates overdue fines at **5.00/day** past the due date.
  - Filter loan history by **All**, **Active Loans**, or **Overdue Only**.
- **One-Click Sample Data & CSV Export:** Populate sample books, members, and an overdue loan record for quick testing, or export transaction history as a `.csv` file.

## 🛠️ Tech Stack

- **Frontend & App Framework:** Streamlit
- **Language:** Python 3.x (standard library `datetime`, `csv`, `io`)

## 📂 Project Structure

```text
library-management-streamlit/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
