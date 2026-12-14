# CampusConnect

CampusConnect is a student-focused application that displays campus events and weather information.

## Features

- **Campus Event Scraper:** Uses Selenium and BeautifulSoup to collect event information from the Adrian College events website.
- **Weather API Integration:** Uses the Open-Meteo API to retrieve a seven-day weather forecast for Newberry, South Carolina.
- **SQLite Database:** Stores internal events, externally scraped events, and weather information.
- **Flask Application:** Displays event and weather information through web pages.

## Setting Up the Project

### 1. Install Dependencies

Install the required Python packages:

```bash
py -m pip install flask requests beautifulsoup4 selenium
```

### 2. Initialize the Database

Run the database seeding script:

```bash
py db/seed_data.py
```

This creates the database tables and inserts starter data.

### 3. Run the Event Scraper

To retrieve and store campus events:

```bash
py utils/event_scraper.py
```

### 4. Retrieve Weather Data

To retrieve and store the weather forecast:

```bash
py utils/api_client.py
```

### 5. Start the Application

Run the Flask application:

```bash
py app.py
```

Open the application in your browser at:

`http://127.0.0.1:5000/`

## Application Pages

- `/` — Main dashboard
- `/events` — Internal and externally scraped campus events
- `/api` — Seven-day weather forecast

## Static MVP Website

The project also includes a static frontend in the `docs/` directory for GitHub Pages deployment.

The static website includes:

- `index.html` — CampusConnect home dashboard.
- `events.html` — Searchable campus events page.
- `weather.html` — Weather dashboard using the Open-Meteo API.
- `style.css` — Custom styling and responsive layout.
- `script.js` — Event search functionality and weather API requests.

The static frontend uses HTML, CSS, Bootstrap 5, and JavaScript.

## Technologies Used

- Python
- Flask
- SQLite
- Selenium
- BeautifulSoup
- Requests
- Open-Meteo API

## AI Assistance

ChatGPT was used as a development assistant to help with code implementation, debugging, database integration, web scraping, API integration, and documentation. The generated code was reviewed, adapted, and tested as part of the project development process.

## GitHub Pages Deployment

The static MVP frontend is designed to be deployed through GitHub Pages using the `docs/` folder on the main branch. The Flask backend continues to run separately and requires a Python-compatible hosting environment.

## MVP Completion Status

The CampusConnect MVP frontend has been completed and deployed using GitHub Pages.

Completed functionality:
- Home dashboard with navigation.
- Searchable campus events.
- Live weather information through the Open-Meteo API.
- Responsive Bootstrap layout.
- Separate static frontend for GitHub Pages deployment.

The original Flask backend, SQLite database, event scraper, and API integration remain part of the project.

**Live Website:** https://jacobkuss.github.io/CampusConnect/

## Future Improvements

- Add student account registration and login.
- Improve event filtering and search.
- Display more detailed weather forecasts.
- Add additional campus resources and student organizations.