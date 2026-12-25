# NFL Flask REST API

A Python-based REST API built with Flask that provides access to historical NFL player, team, draft, and statistical data. The project uses a MySQL database to store and retrieve football data through HTTP endpoints.

## Overview

This project demonstrates the development of a backend REST API using Python and Flask. It connects a relational database to API endpoints, allowing clients to retrieve NFL-related information through HTTP GET requests.

The application supports querying football data using player names, player IDs, team names, draft selections, and draft years.

## Features

- Retrieve NFL player information by name.
- Retrieve NFL player information by player ID.
- Look up players using draft pick selections.
- Retrieve information associated with NFL teams.
- Query historical NFL draft classes.
- Store and retrieve structured football data using MySQL.
- Return API responses in JSON format.

## Technologies Used

- **Python** — Backend programming language.
- **Flask** — Web application framework.
- **Flask-RESTful** — REST API development.
- **MySQL** — Relational database management system.
- **SQLAlchemy** — Database interaction.
- **Requests** — HTTP requests.
- **JSON** — API response formatting.

## Project Structure

```text
nfl-flask-rest-api/
│
├── main.py
├── test.py
├── requirements.txt
└── README.md
```

## API Endpoints

The API provides endpoints for retrieving NFL-related information.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/player/<name>` | Retrieve a player using their name. |
| GET | `/playerid/<id>` | Retrieve a player using their ID. |
| GET | `/draftpick/<pick>` | Retrieve information using a draft pick. |
| GET | `/team/<team_name>` | Retrieve information associated with a team. |
| GET | `/draftclass/<year>` | Retrieve information for a particular draft class. |

Replace the parameters in each endpoint with the appropriate player name, player ID, draft pick, team name, or draft year.

## Data Source

The project uses NFL data sourced from [NFLsavant](https://nflsavant.com/), which provides downloadable datasets containing historical NFL information.

The data is imported into a MySQL database and accessed through the Flask API.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ArianR03/nfl-flask-rest-api.git
cd nfl-flask-rest-api
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Database

Set up a MySQL database and configure the database connection before running the application.

For security, database credentials should be stored in environment variables rather than hardcoded in the source code.

### 5. Run the API

```bash
python main.py
```

Once running, the API can be accessed locally through:

```text
http://127.0.0.1:5000/
```

## Testing

The repository includes a `test.py` file containing example HTTP requests for interacting with the API.

Run the examples with:

```bash
python test.py
```

## Future Improvements

- Implement environment-based database configuration.
- Add input validation and more consistent error handling.
- Expand endpoint functionality and filtering options.
- Introduce automated unit and integration tests.
- Add API documentation with example requests and responses.
- Improve database query efficiency.

## Author

**Arian Rasoli**

- [GitHub](https://github.com/ArianR03)
- [LinkedIn](https://www.linkedin.com/in/arian-rasoli/)
