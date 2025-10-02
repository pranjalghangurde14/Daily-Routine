# Daily-Routine
Daily Routine Tracker built with Streamlit. Automatically generates sample CSV data if missing and displays summaries, charts, and filters. Users can view raw data, track hours spent on activities by date, and analyze trends with pie, line, and bar charts, plus imbalance detection.
# Daily Routine Tracker Dashboard

## 📋 Overview

The **Daily Routine Tracker Dashboard** is a web-based application built with Streamlit that helps users visualize and analyze their daily routines. It tracks activities like Sleep, Work, Leisure, and more, logging the hours spent on each. The dashboard provides interactive summaries, charts, and insights to help users monitor their time allocation, identify trends, and spot imbalances (e.g., days where total logged hours don't add up to 24).

This tool is ideal for personal productivity tracking, habit building, or data-driven reflections on work-life balance. Data is stored in a simple CSV file, making it easy to edit manually or integrate with other tools.

### Key Features
- **Data Loading & Validation**: Automatically creates sample data if none exists; validates CSV structure for required columns (date, activity, hours_spent).
- **Interactive Filters**: Sidebar date selector to focus on specific days.
- **Summary Table**: Pivot table showing hours per activity per date.
- **Visualizations**:
  - Pie chart for total time breakdown by activity.
  - Line chart for activity trends over time.
  - Bar chart for daily total hours.
- **Insights**: Highlights days with imbalanced logging (under or over 24 hours).
- **Raw Data View**: Optional toggle to inspect the CSV rows directly.

## 🛠️ Tech Stack
- **Frontend/Backend**: Streamlit (for the interactive dashboard).
- **Data Processing**: Pandas (for CSV handling and grouping), NumPy (for numerical operations).
- **Visualization**: Matplotlib (pie charts), Streamlit's built-in charting (line and bar charts).
- **File Handling**: Built-in Python libraries (CSV, OS) for data persistence.
- **Python Version**: 3.8+ (tested with 3.12).

No external databases or servers required—runs locally!

## 🚀 Installation

1. **Prerequisites**:
   - Python 3.8 or higher.
   - pip (Python package manager).

2. **Clone or Download**:
   ```
   git clone <your-repo-url>
   cd daily-routine-tracker
   ```

3. **Install Dependencies**:
   Create a virtual environment (recommended):
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
   
   Install packages:
   ```
   pip install streamlit pandas numpy matplotlib
   ```

4. **Run the App**:
   ```
   streamlit run app.py
   ```
   - The app will open in your browser at `http://localhost:8501`.
   - A sample CSV will be auto-generated in `data/routine_data.csv` if it doesn't exist.

## 📖 Usage Guide

### Step 1: Data Preparation
- Edit `data/routine_data.csv` manually or via scripts to log your routines. Format:
  | date       | activity | hours_spent |
  |------------|----------|-------------|
  | 2025-07-01 | Sleep    | 8           |
  | 2025-07-01 | Work     | 9           |
  | ...        | ...      | ...         |

  - **Date**: YYYY-MM-DD format.
  - **Activity**: String (e.g., Sleep, Work, Exercise).
  - **Hours Spent**: Numeric (e.g., 8.5 for 8 hours 30 mins).

### Step 2: Launch & Interact
- Run the app as above.
- Use the sidebar to filter by dates.
- Toggle "Show Raw CSV Rows" for debugging.
- Explore charts and the summary table.

### Step 3: Extending the App
- Add new activities by updating the CSV.
- Customize charts in `app.py` (e.g., add colors or more metrics like average hours).
- For production, deploy to Streamlit Cloud or Heroku.

### Troubleshooting
- **CSV Errors**: Ensure columns are lowercase and stripped of spaces. Use the raw view to debug.
- **Date Issues**: Invalid dates become NaT (Not a Time); clean your CSV.
- **No Data**: Check if `data/` folder exists and permissions allow writing.

## 📊 Example Screenshots
*(In a deployed version, these would be images; describe for now):*
- **Summary Table**: A pivot table like:
  | date       | Leisure | Sleep | Work |
  |------------|---------|-------|------|
  | 2025-07-01 | 0.0     | 8.0   | 9.0  |
  | 2025-07-02 | 3.0     | 7.0   | 0.0  |

- **Pie Chart**: Circular breakdown (e.g., 40% Work, 35% Sleep, 25% Leisure).
- **Line Chart**: Multi-line plot showing activity hours across dates.
- **Bar Chart**: Vertical bars for daily totals (aim for ~24 hours).

## 🤝 Contributing
Contributions welcome! Fork the repo, make changes, and submit a PR. Focus on:
- New visualizations (e.g., heatmaps).
- Export features (e.g., PDF reports).
- Integration with calendars (e.g., Google Calendar import).

Report issues via GitHub.

## 📄 License
MIT License—free to use, modify, and distribute. See `LICENSE` file for details.

## 👨‍💻 Credits
- **Created by**: Pranjal Ghangurde  
  (Full-Stack Developer passionate about productivity tools and data viz.)
- **Supported by**: New Gen Tech Pvt Ltd  
  (A forward-thinking tech firm specializing in innovative software solutions for modern workflows. Visit [newgentech.com](https://newgentech.com) for more.)

---

*Last Updated: October 02, 2025*  
*Built with ❤️ for better daily habits.*
