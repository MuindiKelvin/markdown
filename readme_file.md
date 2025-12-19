# CIS4044-N Historical Weather Data Application

**Author:** -----
**Student ID:** ---- 
**Module:** Software for Digital Innovation (CIS4044-N)  
**Submission Date:** 6th January 2026

---

## Project Overview

This application processes and visualizes historical weather data using Python, SQLite3, and the Open-Meteo API. The project is divided into three main phases:

1. **Phase 1**: Database queries using SQLite3
2. **Phase 2**: Data visualization using Matplotlib
3. **Phase 3**: API integration and data storage

---



## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Internet connection (for Phase 3 API calls)

### Setup Steps

1. **Clone or extract the project files**

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - **Windows (PowerShell):**
     ```powershell
     .\venv\Scripts\Activate
     ```
   - **Windows (Command Prompt):**
     ```cmd
     venv\Scripts\activate.bat
     ```
   - **macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## Project Structure

```
ICA/
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
├── phase_1.py                            # Database queries implementation
├── phase_2.py                            # Data visualization implementation
├── phase_3.py                            # API integration implementation
├── db/
│   └── CIS4044-N-SDI-OPENMETEO-PARTIAL.db  # SQLite database
├── charts/                               # Generated charts (created automatically)
│   ├── 01_7day_precipitation_*.png
│   ├── 02_precipitation_comparison_*.png
│   ├── 03_avg_precipitation_by_country_*.png
│   ├── 04_grouped_temperature_comparison_*.png
│   ├── 05_temp_precip_dual_axis_*.png
│   ├── 06_multiline_temp_*.png
│   ├── 07_scatter_temp_vs_precip_*.png
│   ├── 08_scatter_by_country_*.png
│   └── 09_seasonal_comparison_*.png
└── testing/
    └── blackbox_testing.xlsx             # Testing documentation
```

---

## Dependencies

The application requires the following Python packages (listed in `requirements.txt`):

```
matplotlib==3.8.2
requests==2.31.0
```

**Note:** `sqlite3` is included in Python's standard library and does not need separate installation.

### Installing Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

### Phase 1: Database Queries

**Purpose:** Demonstrates SQLite3 database querying capabilities with increasing complexity.

**To run:**
```bash
python phase_1.py
```

**What it does:**
- Connects to the SQLite database
- Executes queries organized by complexity level:
  - **Satisfactory (50-59%)**: Basic SELECT queries
  - **Good (60-69%)**: Queries with aggregations and filtering
  - **Very Good (70-79%)**: Complex queries with JOINs and GROUP BY
  - **Excellent (80%+)**: Advanced queries with window functions and CTEs
- Prints results to the console in formatted tables

**Sample Queries Include:**
- Retrieving all countries and cities
- Calculating average annual temperatures
- Finding hottest and coldest days by city
- Generating monthly weather summaries
- Analyzing temperature-precipitation correlations

---

### Phase 2: Data Visualization

**Purpose:** Creates various charts to visualize weather data using Matplotlib.

**To run:**
```bash
python phase_2.py
```

**What it does:**
- Generates 9 different types of visualizations
- Displays charts sequentially (close each window to see the next)
- Automatically saves all charts to the `charts/` directory as high-resolution PNG files (300 DPI)

**Visualization Types:**
1. 7-day precipitation bar chart
2. Multi-city precipitation comparison
3. Average yearly precipitation by country
4. Grouped temperature comparison (min/mean/max)
5. Dual-axis temperature and precipitation chart
6. Multi-line daily temperature variation
7. Scatter plot: temperature vs. precipitation (by city)
8. Scatter plot: temperature vs. precipitation (by country)
9. Seasonal temperature comparison

**Note:** All visualizations include proper:
- Axis labels with units
- Chart titles
- Legends (where applicable)
- Grid lines for readability
- Color coding for clarity

---

### Phase 3: API Integration

**Purpose:** Retrieves weather data from Open-Meteo API and stores it in the database.

**To run:**
```bash
python phase_3.py
```

**What it does:**
- Presents an interactive menu system
- Allows users to:
  1. Update single city data
  2. Batch update multiple cities
  3. Quick update with predefined cities
- Fetches data from Open-Meteo Historical Weather API
- Prevents duplicate entries
- Handles network errors gracefully

**Menu Options:**

1. **Update Single City**
   - Enter city name, country, coordinates
   - Specify date range and timezone
   - Fetches and stores data

2. **Batch Update Multiple Cities**
   - Add multiple cities in one session
   - Input validation for all fields
   - Progress tracking for each city

3. **Quick Update (Predefined Cities)**
   - Pre-configured list of cities:
     - Paris, France
     - Berlin, Germany
     - Madrid, Spain
   - One-click update for 2024 data

4. **Exit**
   - Closes database connection safely

**API Implementation:**
- Uses Python's `requests` module (custom HTTP handling)
- Required for Merit/Distinction grade
- Implements proper error handling for:
  - Network timeouts
  - Connection errors
  - Invalid responses
  - HTTP errors

**Timezone Support:**
Examples of valid timezones:
- `Europe/London` (UK)
- `Europe/Paris` (France)
- `Europe/Berlin` (Germany)
- `GMT0` (Generic GMT)

---

## Database Information

### Database File
- **Name:** `CIS4044-N-SDI-OPENMETEO-PARTIAL.db`
- **Location:** `db/` directory
- **Type:** SQLite3

### Database Schema

**1. countries table**
```sql
CREATE TABLE countries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    timezone TEXT NOT NULL
);
```

**2. cities table**
```sql
CREATE TABLE cities (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    country_id INTEGER NOT NULL,
    latlong TEXT NOT NULL,
    FOREIGN KEY (country_id) REFERENCES countries(id)
);
```

**3. daily_weather_entries table**
```sql
CREATE TABLE daily_weather_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    city_id INTEGER NOT NULL,
    date TEXT NOT NULL,
    min_temp REAL,
    max_temp REAL,
    mean_temp REAL,
    precipitation REAL,
    FOREIGN KEY (city_id) REFERENCES cities(id),
    UNIQUE(city_id, date)
);
```

### Initial Database Content
- **Years:** 2020-2024
- **Countries:** 9 (expandable via Phase 3)
- **Cities:** 12 (expandable via Phase 3)

---

## Features

### Phase 1 Features
✅ Basic SELECT queries with filtering  
✅ Aggregate functions (AVG, SUM, COUNT, MIN, MAX)  
✅ JOIN operations across multiple tables  
✅ GROUP BY with HAVING clauses  
✅ Date filtering using SQLite date functions  
✅ Window functions and Common Table Expressions (CTEs)  
✅ Formatted console output with proper alignment  

### Phase 2 Features
✅ Multiple chart types (bar, line, scatter, grouped)  
✅ Dual-axis visualizations  
✅ Color-coded visualizations  
✅ Data labels on charts  
✅ Proper legends and annotations  
✅ Automatic chart saving (300 DPI PNG)  
✅ Professional chart styling  

### Phase 3 Features
✅ Interactive menu system  
✅ Custom HTTP request handling (requests module)  
✅ Duplicate data prevention  
✅ Input validation (coordinates, dates)  
✅ Batch processing capabilities  
✅ Network error handling  
✅ Progress tracking  
✅ Database integrity maintenance  

### Code Quality Features
✅ Comprehensive docstrings  
✅ PEP 8 compliant code  
✅ Modular function design  
✅ Error handling with try-except blocks  
✅ Type hints in docstrings  
✅ Clear variable naming  
✅ Efficient database queries  

---

## Testing

### Black-Box Testing Documentation

Testing documentation is provided in:
- **File:** `testing/blackbox_testing.xlsx`
- **Format:** Excel workbook with multiple sheets

**Test Coverage:**
- Phase 1: 10 test cases (database queries)
- Phase 2: 10 test cases (visualizations)
- Phase 3: 15 test cases (API integration)
- Integration: 4 test cases (end-to-end workflows)
- Input Validation: 6 test cases (edge cases)

**Test Results:**
- Total Tests: 45
- Passed: 38
- Failed: 0
- Pending: 7 (require manual testing)

### Running Tests

While the application doesn't include automated unit tests, you can verify functionality by:

1. **Phase 1:** Run and verify console output matches expected results
2. **Phase 2:** Check that all 9 charts generate correctly
3. **Phase 3:** Test each menu option with valid and invalid inputs

---

## Charts Generated

### Chart 1: 7-Day Precipitation
- **Type:** Bar chart
- **Shows:** Daily precipitation for 7 consecutive days
- **File:** `charts/01_7day_precipitation_[City]_[Date].png`

### Chart 2: Precipitation Comparison
- **Type:** Multi-city bar chart
- **Shows:** Total precipitation across multiple cities for a period
- **File:** `charts/02_precipitation_comparison_[StartDate]_to_[EndDate].png`

### Chart 3: Average Yearly Precipitation by Country
- **Type:** Bar chart
- **Shows:** Average daily precipitation by country for a year
- **File:** `charts/03_avg_precipitation_by_country_[Year].png`

### Chart 4: Temperature Comparison
- **Type:** Grouped bar chart
- **Shows:** Min, mean, and max temperatures by city
- **File:** `charts/04_grouped_temperature_comparison_[Year].png`

### Chart 5: Temperature and Precipitation
- **Type:** Dual-axis bar chart
- **Shows:** Average temperature and total precipitation side-by-side
- **File:** `charts/05_temp_precip_dual_axis_[Year].png`

### Chart 6: Daily Temperature Variation
- **Type:** Multi-line chart
- **Shows:** Min, mean, and max temperatures for each day of a month
- **File:** `charts/06_multiline_temp_[City]_[Year]_[Month].png`

### Chart 7: Temperature vs. Precipitation (Cities)
- **Type:** Scatter plot
- **Shows:** Relationship between average temperature and precipitation
- **File:** `charts/07_scatter_temp_vs_precip_[Year].png`

### Chart 8: Temperature vs. Precipitation (Countries)
- **Type:** Scatter plot
- **Shows:** Country-level temperature and total precipitation comparison
- **File:** `charts/08_scatter_by_country_[Year].png`

### Chart 9: Seasonal Temperature Comparison
- **Type:** Grouped bar chart
- **Shows:** Average temperatures by season across multiple cities
- **File:** `charts/09_seasonal_comparison_[Year].png`

---

## Known Limitations

1. **Database Scope**
   - Initial database contains limited date ranges (2020-2024)
   - Can be extended using Phase 3

2. **API Rate Limiting**
   - Open-Meteo API may have rate limits
   - Small delays added between batch requests

3. **Library Restrictions**
   - Phase 1: Only `sqlite3` allowed (no pandas, SQLAlchemy)
   - Phase 2: Only `sqlite3` and `matplotlib` allowed

4. **Timezone Handling**
   - Must manually specify correct timezone for each location
   - No automatic timezone detection

5. **Chart Display**
   - Charts display sequentially
   - Must close each window to see the next

---

## Troubleshooting

### Database Not Found Error

**Problem:** `FileNotFoundError: Database file not found`

**Solution:**
1. Ensure you're running from the project root directory
2. Verify `db/CIS4044-N-SDI-OPENMETEO-PARTIAL.db` exists
3. Check file path in code matches your directory structure

### Module Import Errors

**Problem:** `ModuleNotFoundError: No module named 'matplotlib'` or `'requests'`

**Solution:**
```bash
# Ensure virtual environment is activated
pip install -r requirements.txt
```

### Charts Not Displaying

**Problem:** Charts not showing up on screen

**Solution:**
- Ensure matplotlib backend is properly configured
- Try running with: `python phase_2.py` (not in IDE)
- Check if `charts/` directory was created and contains PNG files

### API Connection Errors

**Problem:** `Error: Could not connect to the API`

**Solution:**
1. Check internet connection
2. Verify Open-Meteo API is accessible
3. Check firewall settings
4. Try again after a short delay

### Invalid Date Format

**Problem:** Date validation errors in Phase 3

**Solution:**
- Use format: `YYYY-MM-DD`
- Example: `2023-06-01`
- Ensure year is 4 digits, month and day are 2 digits

### Duplicate Data Warning

**Problem:** "Skipped X existing records" message

**Solution:**
- This is expected behavior
- The application prevents duplicate entries
- To refresh data, manually delete records from database first

---

## API Information

### Open-Meteo Historical Weather API

- **Base URL:** `https://archive-api.open-meteo.com/v1/archive`
- **Documentation:** https://open-meteo.com/en/docs/historical-weather-api
- **Free Tier:** Yes (no API key required)
- **Rate Limits:** Reasonable limits for educational use

### Parameters Used

```
latitude: Decimal degrees
longitude: Decimal degrees
start_date: YYYY-MM-DD
end_date: YYYY-MM-DD
daily: temperature_2m_max,temperature_2m_min,temperature_2m_mean,precipitation_sum
timezone: Valid timezone identifier (e.g., Europe/London)
```

---

## Code Organization

### Modular Structure

All functions are organized with clear separation of concerns:

**Phase 1 (phase_1.py):**
- Query functions organized by complexity level
- Database connection management
- Result formatting and display

**Phase 2 (phase_2.py):**
- Each visualization in its own function
- Database connection helper
- Chart saving functionality
- Consistent styling across all charts

**Phase 3 (phase_3.py):**
- `WeatherDataManager` class for API operations
- Input validation functions
- Interactive menu system
- Error handling for network operations

### Design Patterns Used

- **Separation of Concerns:** Each phase in separate file
- **DRY Principle:** Reusable database connection functions
- **Error Handling:** Try-except blocks throughout
- **Validation:** Input validation before processing
- **Modularity:** Small, focused functions

---

## Enhancement Opportunities

While not implemented in this submission, the following enhancements were considered:

1. **CLI with argparse:** Command-line argument handling
2. **SQLAlchemy ORM:** Object-Relational Mapping for database operations
3. **Tkinter GUI:** Graphical user interface
4. **FastAPI Web Service:** RESTful API endpoint
5. **Geocoder Integration:** Automatic coordinate lookup

---


## Acknowledgments

- **Data Source:** Open-Meteo Historical Weather API
- **Database:** Partially populated database provided by module
- **Tools:** Visual Studio Code, DB Browser for SQLite
- **Libraries:** Python standard library, matplotlib, requests

---

## License

This project is submitted as coursework for CIS4044-N module at Teesside University.  
All rights reserved. Not for redistribution.

---

**Last Updated:** December 2025  
**Version:** 1.0
