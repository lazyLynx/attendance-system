# Attendance System

A web-based employee attendance application built with Flask and SQLite. It supports separate staff and administrator accounts, clock-in and clock-out records, profile management, attendance history, staff management, and CSV exports.

## Features

### Staff

- Register and log in
- Clock in and clock out
- View personal clock-in and clock-out history
- Edit username and password
- Export personal attendance history to CSV

### Administrator

- Register and log in
- View the staff and administrator dashboard
- Add, edit, and delete staff accounts
- Clock in and clock out
- View administrator and staff clock history
- Export clock records to CSV
- Edit administrator profile information

## Technology Stack

- Python 3
- Flask
- Flask-SQLAlchemy
- SQLite
- Jinja2 templates
- Pandas
- HTML and CSS
- Bootstrap Icons

## Project Structure

```text
.
|-- app.py                 # Application routes and database models
|-- requirements.txt        # Python dependencies
|-- start.sh               # Linux deployment/start script
|-- templates/             # Jinja2 HTML templates
|-- static/                # CSS and static assets
|-- instance/              # SQLite database files
|-- .env                   # Environment configuration
`-- README.md
```

## Requirements

- Python 3.8 or newer
- `pip`
- A virtual environment is recommended

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd "attendance system"
```

### 2. Create and Activate a Virtual Environment

Windows (PowerShell):

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
SECRET_KEY=replace_with_a_random_secret_key
DATABASE_URI=sqlite:///test.db
```

- `SECRET_KEY` signs Flask sessions and should be a strong, unique value in production.
- `DATABASE_URI` is the SQLAlchemy database connection string. The default SQLite URI stores the database in the application's `instance` directory.

Do not commit `.env` or real credentials to source control.

## Running the Application

### Windows

```powershell
python app.py
```

### Linux or macOS

```bash
python3 app.py
```

You can also use the provided shell script on a Linux environment:

```bash
bash start.sh
```

The application runs in debug mode by default and is usually available at:

```text
http://127.0.0.1:5000
```

Flask creates the database tables automatically when `app.py` starts.

## Usage

1. Open the application in a browser.
2. Choose staff or administrator login.
3. Register a staff or administrator account.
4. Log in and use the dashboard menu.
5. Record clock-ins and clock-outs.
6. View history or export records as CSV.

## Database

The application uses two main tables:

- `User`: account ID, username, password, and administrator flag
- `ClockInOut`: user ID, clock type, and timestamp

The default SQLite database is configured through `DATABASE_URI=sqlite:///test.db`.

## CSV Exports

Exports are available for:

- Staff personal attendance history
- Administrator clock-history reports
- Combined administrator/staff clock data

Generated CSV files may be downloaded directly by the browser or written by the application before being returned as downloads.

## Security Notes

This project is intended for learning and local use. Before deploying it publicly:

- Replace the development secret key.
- Hash passwords with a library such as Werkzeug password helpers or an external password hashing package.
- Disable Flask debug mode.
- Add role and session authorization checks on every protected route.
- Use HTTPS and a production WSGI server.
- Use a production database if concurrent access or backup requirements apply.

## Troubleshooting

### `No module named flask`

Activate the virtual environment and install dependencies:

```bash
pip install -r requirements.txt
```

### `No module named pandas`

Install Pandas:

```bash
pip install pandas
```

### Database configuration error

Confirm that `.env` contains valid `SECRET_KEY` and `DATABASE_URI` values.
