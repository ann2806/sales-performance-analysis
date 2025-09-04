# Sales Performance Analysis

A comprehensive Django-based web application for analyzing sales data, identifying trends, patterns, and key performance indicators (KPIs), and providing actionable insights to optimize sales strategies.

## Features

- **Interactive Dashboard**: Overview of sales performance with key metrics and visualizations
- **Product Analysis**: Detailed analysis of product performance, including top sellers and category breakdown
- **Customer Demographics**: Analysis of customer segments and purchasing patterns
- **Time-Based Analysis**: Sales trends over time with forecasting capabilities
- **Statistical Insights**: Advanced statistical analysis including correlation, ANOVA, t-tests, and regression
- **Data Visualization**: Interactive charts and graphs using Plotly
- **Synthetic Data Generation**: Built-in functionality to generate realistic sales data for testing

## Technology Stack

- **Backend**: Python, Django
- **Data Processing**: Pandas, NumPy
- **Statistical Analysis**: SciPy, scikit-learn
- **Visualization**: Matplotlib, Seaborn, Plotly
- **Frontend**: HTML, CSS, JavaScript, Bootstrap 5
- **API**: Django REST Framework

## Project Structure

```
sales_analysis/          # Main Django project directory
├── sales_dashboard/     # Django app for sales analysis
│   ├── management/      # Custom management commands
│   │   └── commands/    # Generate synthetic data
│   ├── models.py        # Data models for sales entities
│   ├── views.py         # Views for rendering dashboard pages
│   ├── data_processing.py # Data cleaning and preprocessing
│   ├── analysis.py      # Exploratory data analysis
│   ├── visualizations.py # Chart and graph generation
│   ├── statistical_analysis.py # Advanced statistical methods
│   └── templates/       # HTML templates for the dashboard
└── manage.py           # Django management script
```

## Installation

1. Clone the repository
2. Create a virtual environment: `python -m venv venv`
3. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - Unix/MacOS: `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Run migrations: `python manage.py migrate`
6. Generate synthetic data: `python manage.py generate_data`
7. Start the development server: `python manage.py runserver`
8. Access the dashboard at http://localhost:8000/

## Data Models

- **Customer**: Stores customer information including demographics
- **Product**: Contains product details such as name, category, and price
- **Transaction**: Records sales transactions with timestamp and payment method
- **SaleItem**: Links products to transactions with quantity and price information

## Analysis Components

### Data Processing

The `DataProcessor` class handles data cleaning and preprocessing, including:
- Handling missing values
- Converting data types
- Extracting date components
- Calculating derived metrics
- Removing outliers

### Exploratory Data Analysis

The `SalesAnalyzer` class provides methods for:
- Time trend analysis
- Product performance analysis
- Customer demographic analysis
- Payment method analysis
- Correlation analysis
- Customer segmentation

### Visualization

The `SalesVisualizer` class generates interactive charts and graphs:
- Sales trends over time
- Top products by revenue/quantity
- Category breakdown
- Customer demographics
- Payment method distribution
- Correlation heatmaps
- Customer segments

### Statistical Analysis

The `StatisticalAnalyzer` class implements advanced statistical methods:
- ANOVA testing by product category
- T-tests for payment method comparison
- Chi-square tests for demographic associations
- Correlation analysis
- Regression modeling for sales prediction
- Time series forecasting

## Dashboard Views

- **Dashboard**: Overview of key metrics and visualizations
- **Product Analysis**: Detailed product performance metrics
- **Customer Analysis**: Customer demographic insights
- **Time Analysis**: Time-based trends and forecasting
- **Statistical Insights**: Advanced statistical findings

## API Endpoints

The application provides JSON API endpoints for AJAX requests:
- `/api/data/?data_type=product_performance`: Product performance data
- `/api/data/?data_type=customer_demographics`: Customer demographic data
- `/api/data/?data_type=time_trends&time_period=month`: Time-based trends
- `/api/data/?data_type=key_insights`: Key insights and recommendations

## License

This project is licensed under the MIT License - see the LICENSE file for details.