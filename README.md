# 🌤️ Weather Engine - Professional Weather Forecasting with Analytics Dashboard

**Professional-Grade Weather Monitoring & Data Visualization System**

A complete weather application providing accurate 10-day forecasts, real-time weather alerts, and comprehensive data visualization through an interactive analytics dashboard. Built for professional weather monitoring with advanced charting and insights.

## 📋 Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Dashboard Features](#dashboard-features)
- [File Structure](#file-structure)
- [Troubleshooting](#troubleshooting)

## ✨ Features

### 🎯 Core Functionality
- **10-Day Weather Forecasts**: Extended predictions using premium weather APIs
- **Real-Time Weather Alerts**: Cyclone warnings, severe weather alerts, wind notifications
- **Current Weather Conditions**: Detailed current weather with comprehensive metrics
- **Global City Search**: Search and get weather for any city worldwide
- **Professional Interface**: Clean, modern web-based dashboard

### 📊 Analytics Dashboard
- **Interactive Charts**: Temperature trends, weather conditions, humidity/pressure analysis
- **Data Visualization**: Chart.js powered graphs and visual analytics
- **Statistics Overview**: Real-time weather metrics and key performance indicators
- **Trend Analysis**: Historical and predictive weather data visualization
- **Export Analytics**: Save weather data with visual analytics

### 🚨 Alert System
- **Severe Weather Warnings**: Thunderstorms, tornadoes, extreme conditions
- **Cyclone Detection**: Tropical storm and hurricane warnings
- **Wind Alerts**: High wind speed notifications
- **Weather Hazards**: Fog, visibility, and hazardous conditions
- **Real-Time Monitoring**: Continuous monitoring for dangerous weather

## 🚀 Quick Start

### Prerequisites
- **Python 3.7+** installed on your system
- **Internet connection** for API calls
- **Modern web browser** (Chrome, Firefox, Safari, Edge)

### Installation

1. **Extract the application files**
   ```bash
   # Ensure all files are in the same directory
   cd weather-engine-dashboard
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install manually:
   ```bash
   pip install Flask requests
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the dashboard**
   Open your browser and navigate to: `http://localhost:5000`

## 🔧 Installation

### Option 1: Using requirements.txt (Recommended)
```bash
# Clone or extract the project
cd weather-engine-dashboard

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

### Option 2: Manual Installation
```bash
# Install core dependencies
pip install Flask>=3.0.0
pip install requests>=2.31.0

# Optional: For production deployment
pip install gunicorn>=21.2.0
pip install python-dotenv>=1.0.0

# Run the application
python app.py
```

### Option 3: Virtual Environment (Best Practice)
```bash
# Create virtual environment
python -m venv weather-env

# Activate virtual environment
# Windows:
weather-env\Scripts\activate
# macOS/Linux:
source weather-env/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run application
python app.py
```

## ⚙️ Configuration

### Pre-configured API Keys
This application comes with **working API keys** already configured:

#### Visual Crossing Weather API ✅
- **Key**: `CW53RQEBPG99V5V5VGHCN2NDL`
- **Capabilities**: 15-day forecasts, weather alerts, global coverage
- **Free Tier**: 1,000 calls per day
- **Status**: Active and ready to use

#### OpenWeatherMap API ✅
- **Key**: `d9d7c7c122f9ca2b16d6b6566cc88393`
- **Capabilities**: 5-day forecasts, current weather, city search
- **Free Tier**: 1,000 calls per day, 60 calls per minute
- **Status**: Active and ready to use

### Configuration File (config.ini)
```ini
[API]
visual_crossing_key = CW53RQEBPG99V5V5VGHCN2NDL
openweather_key = d9d7c7c122f9ca2b16d6b6566cc88393

[DASHBOARD]
enable_charts = true
chart_refresh_interval = 300
analytics_enabled = true
insights_enabled = true

[FLASK]
debug = true
host = 0.0.0.0
port = 5000
```

## 📖 Usage

### Basic Usage
1. **Start the application**: Run `python app.py`
2. **Open browser**: Navigate to `http://localhost:5000`
3. **Enter city name**: Type any city (e.g., "London", "Tokyo", "New York")
4. **Get current weather**: Click "Get Weather" for current conditions
5. **View forecast**: Click "10-Day Forecast" for extended predictions
6. **Access dashboard**: Click "Dashboard" for analytics and visualizations

### Dashboard Features
1. **Statistics Cards**: Overview of key weather metrics
2. **Temperature Charts**: Interactive temperature trend visualization
3. **Conditions Analysis**: Weather pattern distribution charts
4. **Environmental Metrics**: Humidity, pressure, and wind analysis
5. **Smart Insights**: AI-powered weather recommendations

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/current-weather` | POST | Get current weather data |
| `/api/forecast` | POST | Get 10-day forecast |
| `/api/alerts` | POST | Get weather alerts |
| `/api/dashboard-analytics` | POST | Get dashboard analytics |
| `/api/search-cities` | POST | Search for cities |
| `/api/validate-keys` | GET | Validate API keys |
| `/api/save-weather` | POST | Save weather data |

## 📊 Dashboard Features

### Temperature Analytics
- **Temperature Trend Chart**: Line chart showing 10-day temperature progression
- **Min/Max Temperature Comparison**: Visual analysis of temperature ranges
- **Temperature Statistics**: Average, highest, lowest temperatures with insights

### Weather Conditions Analysis
- **Conditions Distribution**: Pie chart showing weather pattern breakdown
- **Weather Pattern Insights**: Analysis of predominant weather conditions
- **Condition Trends**: Visual representation of changing weather patterns

### Environmental Metrics
- **Humidity & Pressure Chart**: Dual-axis chart showing environmental conditions
- **Wind Speed Analysis**: Bar chart with wind pattern analysis
- **Environmental Trends**: Comprehensive environmental data visualization

### Smart Insights
- **Weather Recommendations**: AI-powered suggestions based on forecast data
- **Pattern Recognition**: Automatic detection of weather trends and patterns
- **Best Weather Days**: Algorithm-based identification of optimal weather conditions
- **Risk Assessment**: Analysis of potential weather-related risks

## 📁 File Structure

```
weather-engine-dashboard/
├── app.py                        # Main Flask application
├── working_weather_service.py    # Weather API service
├── requirements.txt              # Python dependencies
├── config.ini                    # Configuration file
├── README.md                     # Project documentation
├── templates/                    # Flask templates
│   ├── index.html               # Main application template
│   ├── 404.html                 # 404 error page
│   └── 500.html                 # 500 error page
├── static/                      # Static files
│   ├── css/
│   │   └── style.css           # Custom CSS styling
│   └── js/
│       └── weather.js          # JavaScript with Chart.js
└── data/                       # Weather data exports (auto-created)
    └── [exported_data_files]
```

### Core Files Description

| File | Description |
|------|-------------|
| `app.py` | Main Flask application with dashboard routes and API endpoints |
| `working_weather_service.py` | Weather service with dual API support and data processing |
| `requirements.txt` | Python package dependencies |
| `config.ini` | Configuration file with API keys and settings |
| `templates/index.html` | Main HTML template with dashboard interface |
| `static/css/style.css` | Professional CSS styling and animations |
| `static/js/weather.js` | JavaScript with Chart.js integration and dashboard logic |

## 🔧 Troubleshooting

### Common Issues

**Application won't start**
- Ensure Python 3.7+ is installed
- Check if Flask and requests are installed: `pip install Flask requests`
- Verify all files are in the same directory

**"API Error" messages**
- Check internet connection
- APIs are pre-configured and should work immediately
- Verify API keys in `config.ini`

**Dashboard charts not loading**
- Ensure internet connection for Chart.js CDN
- Check browser console for JavaScript errors
- Verify forecast data is loaded before accessing dashboard

**Charts display issues**
- Clear browser cache and reload
- Use modern browser (Chrome/Firefox/Safari/Edge)
- Check browser console for Chart.js errors


### Port Issues
If port 5000 is already in use:
```bash
# Run on different port
python app.py --port 8000
```

Or modify `config.ini`:
```ini
[FLASK]
port = 8000
```

## 🌐 Links and Resources

### Documentation
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Chart.js Documentation](https://www.chartjs.org/docs/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.0/)

### API Documentation
- [Visual Crossing Weather API](https://www.visualcrossing.com/weather-api)
- [OpenWeatherMap API](https://openweathermap.org/api)

### Dependencies
- [Flask](https://flask.palletsprojects.com/) - Web framework
- [Requests](https://docs.python-requests.org/) - HTTP library
- [Chart.js](https://www.chartjs.org/) - Data visualization
- [Bootstrap](https://getbootstrap.com/) - UI framework

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request



### Features Included:
- ✅ Professional weather forecasting system
- ✅ Interactive analytics dashboard
- ✅ 10-day forecasting with visualization
- ✅ Real-time weather alerts
- ✅ Chart.js powered data visualization
- ✅ AI-powered weather insights
- ✅ Modern responsive web interface
- ✅ Dual API architecture
- ✅ Pre-configured and ready to use

### Recent Updates:
- Enhanced dashboard with Chart.js integration
- Improved error handling and user feedback
- Added weather insights and analytics
- Responsive design for mobile devices
- Professional UI/UX improvements


---

**🌤️ Weather Engine with Analytics Dashboard - Professional Weather Forecasting & Data Visualization**

*Advanced weather monitoring with interactive charts, analytics, and AI-powered insights.*
