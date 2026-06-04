Intelligent Stock Prediction & Market Visualization using Django + Python + Machine Learning


(An intelligent stock analysis platform for real-time insights and predictions)

🚀 Project Overview

Stock Prediction Device (SPD) is a Django-based web application that helps investors and learners visualize, analyze, and understand stock market trends.
It integrates live stock data, machine learning predictions, and interactive visualizations — all within a clean and responsive dashboard.

💡 Built by students of Aditya College of Engineering and Technology, Department of CSE (AI & ML), this project demonstrates how AI can empower smart investments.

🎯 Core Features
📊 Real-Time Stock Visualization

Fetches live stock data via Yahoo Finance API (yfinance)

Displays stock metrics like Open, Close, High, Low, Volume, and Adjusted Close

🧠 Machine Learning Based Trend Prediction

Predicts stock performance using Linear Regression models

Automatically updates charts till the latest market year (2025)

🔍 Dynamic Market Insights

Top Gainers: Highest performing stocks

Top Losers: Underperforming stocks

Most Active: Stocks with the highest trading volume

Most Reliable: Stable, consistent stocks recommended for long-term

🧾 Analytical Dashboard

Year-wise visual graphs for High, Low, and Close prices

Interactive Bokeh charts for stock trends

Bootstrap 5 styled UI for professional experience

🔐 Login / Signup System

Frontend authentication using local storage

Personalized home dashboard

🛠️ Tech Stack
Layer	Technologies Used
Frontend	HTML5, CSS3, Bootstrap 5, Font Awesome, JavaScript
Backend	Python (Django Framework)
Data Handling	Pandas, NumPy, Yahoo Finance API
Visualization	Plotly, Bokeh
Machine Learning	scikit-learn
Database	SQLite3 (default Django DB)
Version Control	Git & GitHub
🧩 Project Structure


        Stock_Market_Analysis/
        │
        ├── StockMarket/
        │   ├── views.py
        │   ├── urls.py
        │   ├── settings.py
        │   └── ...
        │
        ├── templates/
        │   ├── home.html
        │   ├── pretool.html
        │   ├── result.html
        │   ├── aboutus.html
        │   ├── topgainer.html
        │   ├── toploser.html
        │   ├── mostactive.html
        │   └── globalmarket.html
        │
        ├── static/
        │   ├── CSS/
        │   ├── images/
        │   └── JS/
        │
        ├── requirements.txt
        ├── README.md
        └── manage.py

        

🧭 How to Run the Project Locally

Clone the Repository

    git clone https://github.com/PavanKumar1124/Stock_Market_Analysis.git
    cd Stock_Market_Analysis


Create a Virtual Environment

    python -m venv venv
    venv\Scripts\activate   # On Windows
    source venv/bin/activate  # On Mac/Linux


Install Dependencies

    pip install -r requirements.txt


Run Django Server

    python manage.py runserver


Open in Browser

    http://127.0.0.1:8000/
